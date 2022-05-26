CH 8

# 1.  JDBC 프로그래밍의 단점을 보완하는 스프링

JDBC API를 이용하면 DB연동을 위한 connection을 구하고, query 수행한 뒤 result set, query 수행, connection을 닫는 등 불필요한 로직들이 끼어들게 된다.
구조적 반복을 줄이기 위해서는 템플릿 메서드 패턴을 함께 사용한다.

## 전략패턴이란?

상황에 따라 인자(전략)를 바꾸어서 대응할 수 있도록 설계한 패턴

```java
public interface MovableStrategy{

public void move();

}

public class roadStrategy implements MovableStrategy{

 public void move(){
System.out.println("직진")
}
public class railroadStrategy implements MovableStrategy{
   public void move(){
   System.out.println("선로를 따라 직진")
}
}

public class Moving{
 public MovableStrategy movableStrategy;

 public move(){
 movableStrategy.move();
 }
 public setMovableStrategy(MovableStrategy movableStrategy){
 this.movableStrategy = movableStrategy
 } 
}

public Bus extends Moving{}
public Train extends Moving{}

Moving bus = new Bus();
Moving train = new Train();

train.setMovableStrategy(new RailRoadStrategy());
train.move();
train.setMovableStrategy(new RoadStrategy());
train.move();
```
이렇게 한 클래스의 움직임(전략)을 수정할 수 있다.

이렇게 템플릿 메서드 패턴과 전략 패턴을 함께 사용해서 
중복되는 로직은 남기고 어떤 query에 대한 어떤 result를 어떻게 받아올지(전략)만 바꾸면 여러번 재사용이 가능한 JDBC Template 코드가 존재한다. 

트랜잭션을 적용하고 싶은 메서드에 @Transactional 애노테이션을 붙이기만 하면, 커밋과 롤백 처리를 자동으로 해준다.

# 2. 프로젝트 준비

커넥션 풀은 커넥션 생성을 미리 해둠으로써 매 연결별로 커넥션을 다시 맺지 않고 재사용할 수 있도록 하는 것.

# 3. DataSource 생성

JDBC API는 DriverManager 외에 DataSource를 이용해서 DB 연결을 구한다.
```java
@autowired
DataSource dataSource;

Connection conn= null;
try{
conn=dataSource.getConnection();
}
```
DB 연동기능을 구현한 빈 객체에 DataSource를 주입받아 사용.
우리 서비스의 경우 DB 여러개를 사용해서 각각에 대한 DataSource가 필요하다.



spring의 DataSource를 한번 wrapping한 tomcat.jdbc의 DataSource는 커넥션 생성 개수 등을 지정할 수 있다.
```java
conn = dataSource.getConnection();
하고
conn.close(); 
```
이런식으로 풀에 반환시킬 수 있다.


책에서는 tomcat의 DataSource를 소개하지만, 사실 프로젝트에서 잘 사용되지는 않는듯 하다.
각 DB별로 맞는 datasource가 있는 것 같다.

datasource 풀에 들어있는 커넥션이 무조건 영원히 지속되는 것은 아니다. DB에서 커넥션을 끊을 수도 있다.
그래서 10초 주기로 커넥션이 유효한지를 검사하고 최소 유휴 시간을 정하는 등, 커넥션이 끊어지는 것과 관련한 로직을 포함시켜야 한다.

# 4. JdbcTemplate을 이용한 쿼리 실행

 ## 4.1 JdbcTemplate 생성하기

먼저 JdbcTemplate 객체를 생성해야 한다. 
```java

private JdbcTemplate jdbcTemplate = new JdbcTemplate(dataSource);
```
이렇게 dataSource를 인자로 받는데, 이 dataSource는 connection정보를 담고 있어야 한다. 
DataSource의 생성자에 설정을 담아놓을 수 있다. 이후 Bean으로 등록한다.
단, @Bean(destroyMethod = "close") 이런식으로 둠으로써, 사용이 끝났을때 (destory될 때) close메서드가 불릴 수 있도록 해야 한다.

## 4.2 JdbcTemplate을 이용한 조회 쿼리 실행

 JdbcTemplate 클래스는 주로 
```java
List<T> query(string sql, RowMapper<T> rowMapper)
```
이 형태인데, query() 메서드는 sql을 실행하고, RowMapper을 이용해서 ResultSet의 결과를 자바 객체로 변환한다. 
만약 동적으로 값을 제공하고 싶다면,

ex.)
```java
select * from member where email = ? 
```
sql 다음에 인자로 args를 넘길수도 있다.

RowMapper 클래스는 SQL 실행 결과인 ResultSet에서 한 행의 데이터를 읽어와 자바 객체로 변환하는 매퍼 기능을 구현한다.
RowMapper 인터페이스를 구현한 클래스를 작성해도 되지만 주로 한번만 사용되는 객체를 만드는 <임의 클래스>나 람다식으로 RowMapper 객체를 생성해서 전달한다.

```java
List<Member> results = jdbcTemplate.query(

"select * from MEMBER where EMAIL = ?", 

new RowMapper<Member>(){
@Override
public Member mapRow(ResultSet rs, int rowNum) throws SQLException{
  Member member = new Member(
   rs.getString("EMAIL"),
   rs.getString("PW"),
  );
  return member;
}
}

, email);

}}

이렇게하는게 임시객체. ?는 인자가 순서대로 들어간다. 
람다로 하면,
```java
query( "sql문", (ResultSet rs, int rowNum) -> { Member member = new Member()  ... return member;
```
이런식으로 된다.
아니면 아예 RowMapper를 구현한 클래스를 하나 만들어서 ( result set이 같다면) 여러군데서 사용해도 된다.
근데 만약 select 문에서 아무 결과도 리턴이 되지 않았다면, 
즉 결과가 없다면, query()를 실행시킨 결과값이 (return 값이) results.isEmpty() 가 true가 나와서, 끝난다. 
이는 쿼리 실행 결과가 존재하지 않으면 길이가 0인 List를 반환하기 때문이다. 

## 4.3 결과가 1행인 경우 사용할 수 있는 queryForObject() 메서드

```SQL
"select count(*) from MEMBER;" 
```
이런 쿼리는 결과가 무조건 하나인데, List 형태로 받기보단, Integer로 받으면 좋을 것이다
queryForObject()를 이용하면
```java
Integer count = jdbcTemplate.queryForObject( "select count(*) from MEMBER", Integer.class) 
```
와 같이 integer로 받을 수 있다. query에 물음표 넣으면 클래스 지정한 뒤에 인자를 추가로 넣는다.

근데 실행 결과에 attribute (==feature, ==column)가 두개 이상이면 위에처럼 RowMapper<Member> 이런식으로 resultSet을 매핑시켜주는 객체를 넘겨서 하나의 Member를 받아올 수 있다.
단, 쿼리 실행 결과가 반드시 하나의 행이여야 한다. 행이 여러개라면 query() 메서드를 사용해야 한다.

## 4.4 JdbcTemplate을 이용한 변경 쿼리 실행

INSERT ,UPDATE , DELETE 쿼리는 update() 메서드를 사용.
int update(String sql,Object ...args)
return값은 쿼리 실행 결과로 변경된 행의 개수. 

## 4.5 PreparedStatementCreator를 이용한 쿼리 실행

 지금까지 ?로 세팅해서 인자들을 sql string뒤에 넘겨주는 방식을 사용했다.
근데, 하나의 객체를 넘겨서 인자를 세팅해줄 수도 있다. 

```java
public interface PreparedStatementCreator{
    PreparedStatement createPreparedStatement(Connection con) throws SQLException;
}
```
Connection 타입의 파라미터는 PreparedStatement 객체를 만들어내는 데 쓰인다. 
인덱스 파라미터를 알맞게 설정한 뒤 리턴하면 된다.

```java
jdbcTemplate.update(new PreparedStatementCreator() { 
    @Override
     public PreparedStatement createPreparedStatement(Connection conn){
       
        PreparedStatement pstmt = conn.prepareStatement( "insert into MEMBER (EMAIL, PASSWORD, NAME, REGDATE) values (?, ? , ? ,? )" ) ; 

       pstmt.setString(1, member.getEmail());
       pstmt.setString ...
          ....
       pstmt.setTimestamp(4, Timestamp.valueOf(member.getRegisterDateTime());
       return pstmt;        

      }
}

기존 .query(), .update()의 sql string 파트를 PreparedStatement로 대체할 수 있다.

springframework.jdbc.core 패키지에 포함되어있음

## 4.6 INSERT 쿼리 실행 시 KeyHolder 이용해서 자동 생성 키값 구하기

update()하면 실행된 쿼리가 몇개의 row에 영향을 미쳤는지만 리턴되니까, auto_increment PK를 찾기 위해서는
다시 select문으로 조회가 필요 했다.
그런데 KeyHolder를 사용하면 insert() 메서드에 삽입하는 멤버 객체의 ID 값을 구할 수 있다. 

```java
springframework.jdbc.support.KeyHolder 

KeyHolder keyHolder = new GeneratedKeyHolder();
jdbcTemplate.update( new PreparedStatementreator(){
conn.preparedStatement( "sql문" , new String[] {"ID"}); 
}, keyHolder);
Number keyValue = keyHolder.getKey();
member.setId(keyValue.longValue());
```
sql string 뒤에 String 배열인 {"ID"}를 주었는데, 이 파라미터는 자동 생성되는 키 칼럼 목록을 지정할 때 사용한다 .ID가 autoincrement라서 이 배열을 준 것. 

update() 메서드는 자동 생성된 키 값을 keyHolder에 보관하고, getKey() 메서드는 java.lang.Number을 리턴한다. 
그래서 .intValue() 나 .longValue() 처럼 Number의 메서드를 이용해서 타입을 변환할 수 있다. 

# 5.1 DB 연동 과정에서 발생 가능한 Exception

 SQL string에는 keyword와 공백문자를 올바르게 달아야 한다.

# 6. 스프링의 익셉션 변환 처리

 SQL string을 잘못 썼다면, BadSqlGrammarException이 발생한다. 이는 사실 MySQLSyntaxErrorException이다. 
JDBC driver에 의해서 이 exception이 발생하는데, JdbcTemplate이 이 것을 BadSqlGrammarException으로 변환한 꼴이 된다.
이는 어떤 데이터베이스던 동일하게 익셉션을 처리할 수 있도록 하기 위함이다.
어차피 실패하면 어떤 DB던 비슷한 로직을 거치게 될 테니까, 동일한 코드로 익셉션을 처리하게 하기 위함이다.

이를테면 DataAccessException의 경우는 각 DB별로 SQL문을 잘못 처리한 경우들을 모두 래핑한 익셉션인 셈이고,
DuplicateKeyException  이라고 하면 같은 Key값을 가진 행을 insert하려고 한 것이다. 만약 DB 별로 다른 exception이라면 catch문이 5개는 있었어야 했을 것이다.

* JDBC를 직접 사용하면 try~catch를 이용해서 익셉션을 처리하거나 throws에 반드시 SQLException을 지정해야 하는데? ???
- 잠깐! 둘이 무슨 차이냐 싶었는데, 

```java
try{
//exception발생할수 있는 코드}
catch (Exception이름 e){
}

public void divide(int a , int b) throws 무슨Exception{
//exception발생할 수 있는 코드
}
```
이런식으로 구성이 되서, throws는 이 메서드를 호출하는 위치에서 try catch처리를 해주어야 되는 것이란 차이가 있다고 한다.

* 아무튼 jdbcTemplate을 사용하면 RuntimeException이 발생해 필요한 경우에만 익셉션을 처리해 주면 된다.
* 
<img width="811" alt="image" src="https://user-images.githubusercontent.com/47310668/170495158-c672aabe-5839-4bcc-8744-599310876414.png">
https://www.nextree.co.kr/p3239/

뭔소린가 했는데, RuntimeException은 unchecked Exception.
알아서 예외처리가 이뤄지고 트랜잭션은 롤백도 이뤄지는 exception이다.

# 7. 트랜잭션 처리

 인증 이메일을 보낸 다음에야 EMAIL 정보를 저장하게 하는 서비스들은 어떻게 작동할까?
EMAIL_AUTH와 같은 속성을 두어서 인증이 완료 되었는지 확인하겠지.
그럼 처음 이메일을 저장할 때

```java
jdbcTemplate.update("update MEMBER set EMAIL= ?" ,email);
jdbcTemplate.update("insert into EMAIL_AUTH values (?, 'T')", email);
```
이런식으로 하게 될 것.
근데 RuntimeException으로 처리가 되니까 2번째 query인 insert가 실패했을 경우가 생긴다. 
근데 첫번째 쿼리는 완료된 채로 롤백도 안되고 남아 있다. 이런 경우 transaction을 이용해서 묶어야 한다. 
여러개의 쿼리를 하나의 작업으로 묶는 역할이다. 
쿼리 실행 결과를 취소하고 DB를 기존 상태로 되돌리는 것이 rollback. 모두 성공했을 때 반영시키는 것이 commit.
JDBC는 connection의 setAutoCommit(false)를 이용해 트랜잭션을 시작하고, commit()이나 rollback()으로 반영이나 취소를 결정.
하지만 복잡.
```java
Connection conn  = null;
try{
 conn = DriverManager.getConnection(jdbcUrl, user,pw); 
 conn.setAutoCommit(false);
 //query 여러개
 conn.commit();//모든 query 정상실행  case
 }catch (SQLExceptin ex) {
      try{ conn.rollback(); } catch (SQLException e){}
 } finally {
      conn.close()
}
```

대신, 
## 7.1 @Transactional을 이용한 트랜잭션 처리

스프링의 @Transactional annotation으로 트랜잭션 범위를 쉽게 지정 가능.
이 메서드는 하나의 트랜잭션으로 보겠다 하면서 붙일 수 있다. ( 이 안에서 실행되는 쿼리들이 하나의 트랜잭션으로 묶인다)

단, annotation이 제대로 동작하려면 스프링 설정에 두가지를 추가해야 한다.
- Platform Transaction Manager 빈 설정
-  @Transactional annotation 활성화 설정

```java
@EnableTransactionManagement
public class AppCtx{
    @Bean
    public PlatformTransactionManager transactionManager(){
          DataSourceTransacitonManager tm = new DataSourceTransactionManager();
   tm.setDataSource(dataSource());
      return tm;
      )
```

이 platform Transaction Manager은 스프링이 제공하는 트랜잭션 매니저 인터페이스. 
DataSource를 주입시키면 (DataSource는 DB별로 생성되는거)
@Transactional annotation 메서드를 트랜잭션 범위에서 실행하는 기능을 활성화

transaction 실행에 대한 로그를 남기려면 slf4j (가장 많이 쓰이는 로깅 라이브러리)
SLF4J는 다양한 Logging Framework(java.util.logging, logback, log4j)의 추상화를 제공합니다. 

Logback을 이용해서 로그를 남기려면 resources 폴더에 (static 파일로) 설정 xml을 넣어두어야 한다.
그러면 
```xml
<logger name="org.springframework.jdbc" level="DEBUG" />
```
이렇게 한줄을 설정파일에 추가해 둔 것만으로도 jdbc 패키지 안에 사용되는 메서드들의 로그들이 남게 된다.

## 7.2 @Transactional과 프록시

트랜잭션도 공통기능이다. 생각해보면 connection 맺는 것이 before, close할 때가 after이라고 생각해봐라.
그래서 트랜잭션 annotation을 처리하기 위해서 내부적으로 AOP를 사용한다. 
@Transactional 애노테이션을 적용하기 위해 @EnableTransaction Management 태그를 사용하면 스프링은 @Transactional annotation이 적용된 빈 객체를 찾아 프록시 객체를 생성한다.

그럼 일종의 래핑된 클래스가 만들어지는 셈. 무엇을 할 때마다 Transaction의 시작, 종료로 감싸진다.
getBean에서 트랜잭션 처리를 위해 만들어진 이 프록시 객체가 리턴된다.

## 7.3 @Transactional 적용 메서드의 롤 백 처리

커밋을 수행하는 주체가 프록시 객체였듯이, 롤백을 처리하는 주체도 프록시 객체이다.
RuntimeException이 발생하면 트랜잭션을 롤백한다.
그래서 롤백이 되야하는 경우의 exception은 RuntimeException을 상속받게 설계해야 한다.
근데 SQLException은 RuntimeException을 상속하고 있지 않아 롤백하지 않는다.
이 경우, @Transactional(rollbackFor = SQLException.class)와 같이 적용해야한다.

noRollbackFor 이건 롤백 안시키고 커밋할 Exception 지정

## 7.4 @Transactional의 주요 속성

@Transactional annotation은 여러가지 속성이 있다.
isolation level을 지정할 수도 있고, 한 transaction에 대한 timeout을 설정할 수도 있다.

Propagation 속성은 메서드가 사용할 트랜잭션을 어떻게 형성할지에 관한 속성이다.
isolation level은 어느 정도까지 transaction의 오류를 허용할 것인가 (phantom read, dirty write ...)

## 7.5 @EnableTransactionManagement annotation의 주요 속성
proxyTargetClass : 예전 AOP배울 때처럼, 상속받은 인터페이스를 이용할 것인지(false값을 줄 때), 아니면 실제 그 클래스에 대해 프록시를 사용할 것인지(true값을 주면)
order: AOP 적용순서 적용

## 7.6 트랜잭션 전파
Propagation 타입에서 Required 설명이 이랬다.
* 메서드를 수행하는 데 트랜잭션이 필요하다는 것을 의미한다. 현재 진행 중인 트랜잭션이 존재하면 해당  트랜잭션을 사용하고 존재하지 않으면 새 트랜잭션을 생성한다.

아 이거는 transaction안에서 transaction을 사용하게 될 때 처리 방식을 정의하는 것이다.
만약 some()이라는 @transactional 메서드 안에서 @transactional 메서드를 실행시키게 되었을 때 어떤 트랜잭션에 이어서 쓰게 될지를 결정할 수 있는 것이다.
이 둘의 트랜잭션은 묶여서 처리가 되는 것이 기본값인 것.

이 떄문에 transactional이 아닌데, 다른 transactional 메서드에 의해 불려서 transaction 범위에서 쿼리가 실행될 수도 있는 것.
---------------------------
ch 9. 스프링 MVC 시작하기
--------------------------
# 1. 프로젝트 생성
pom.xml이나 build.gradle에서 패키징을 war로 하는 것이 일반적으로 서블릿/jsp를 이용한 웹 어플리케이션의 특징

# 2.tomcat 설정
spring boot와 spring mvc의 가장 큰 차이는 내장 tomcat이 있느냐 없느냐.
mvc는 일일이 tomcat을 설정해주어야 한다. 

# 3. 스프링 MVC를 위한 설정

## 3.1 스프링 MVC 설정

먼저 보통 WebMvcConfigurer를 implement한 mvcConfig를 세팅하는데, 여기서 interceptor, viewResolver, resource handler, resource location 등의 설정을 진행한다. 
```java
 @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/built/**")
                .addResourceLocations(resourceLocation);
        registry.addResourceHandler("/resources/**")
                .addResourceLocations("classpath:/static/");
    }
```
이를테면 resources로 오는 요청은 static에서 찾고 하는식.

viewResolver의 주요역할은 controller에서 return을 'hello'라고만 해도 hello.jsp처럼 확장자를 붙여서 특정 경로에서 찾도록 하는 것.

## 3.2 web.xml 파일에 DispatcherServlet 설정

dispatcher servlet은 사용자의 요청을 받아 controller에게 처리를 위임하고, view를 받아 다시 리턴해주는 역할을 수행한다.
이것을 web.xml 파일에 servlet을 등록함으로써 그것을 가능하게 한다.
ApplicationContext 설정파일도 xml로 적용을 한다.
<url-pattern> / </url-pattern>

/ 밑으로 들어오는 것들을 DispatcherServlet이 처리하게 한다. 식으로 설정할 수 있는데,
URL 별로 다른 dispatcherServlet이 적용될 수 있도록 설정할 수 있는 것.

# 4. 코드 구현
## 4.1 컨트롤러 구현

```java
@GetMapping("/hello")
public String hello(Model model, @RequestParam(value="name", required= false) String name) {
 model.addAttribute("greeting","안녕하세요");
return "hello"
}
```
RequestParam은 /hello?name="정연호"
이런식의 url을 파라미터로 받아내려고 하는 것.
GetMapping은 서블릿 컨텍스트 경로를 기준으로 한다. 
host:port/sp5-chap09/hello?
패키지가 chap09라서 이렇게 받는 다는 것인지, 웹 어플리케이션의 경로를 (서블릿 컨텍스트의 경로를) 기준으로 한다는데 무엇인가..?
https://dololak.tistory.com/591
컨텍스트 경로에 따라 servlet을 제작해서 ( 처음 mvc 프로젝트 생성할때 지정할 수 있나보다. 어떤 컨텍스트 아래에 있을지) 제공한다는 듯.

model.addAttribute는 추가해두면 jsp파일이나 template 파일에서 (뷰 코드들에서) 데이터에 접근할 수 있게 된다.

webMVC에서는 controller를 @Configuration 클래스에서 @bean으로 따로 등록해준다.
```java
@Bean
public HelloController helloController() {
return new HelloController();
}
```

## 4.2 JSP 구현
model에 "greeting" 으로 추가한 것을 jsp 파일에서는 ${greeting}으로 접근 가능. 이를 가능케하는 것은 webMvcConfig에서 설정한 viewResolver. 
엄밀하게는 스프링 MVC 프레임워크가 모델을 HttpServletRequest라는 객체에 넣어주기 때문.
