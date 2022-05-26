# 0. pre-Chapter

@Autowired나, @Resource , @javax.inject.Inject annotaion은 모두 자동주입을 하는 기능이다.

# 1. 프로젝트 준비
# 2. @Autowired annotation으로 자동주입
요지는, @Autowired를 붙여놓으면, Spring IoC에 bean으로 등록한 객체들에 대해서는 자동 주입이 가능하다. 
set method를 없앨 수 있다.

```diff
+ @Autowired
- private MemberDao memberDao
- public void setMemberDao(MemberDao memberDao){
- this.memberDao = memberDao
-----------------
//in AppCtx.configuration. 기존에는 set method를 호출해주었다.
@Bean
public ChangePasswordService changePwdSvc() {
		ChangePasswordService pwdSvc = new ChangePasswordService();
-		pwdSvc.setMemberDao(memberDao());
		return pwdSvc;
	}
```

```diff
+      @Autowired
	public void setMemberDao(MemberDao memberDao) {
		this.memDao = memberDao;
	}
+	@Autowired
	public void setPrinter(MemberPrinter printer) {
		this.printer = printer;
	}
--------------------//Appctx.java
@Bean
	public MemberInfoPrinter infoPrinter() {
		MemberInfoPrinter infoPrinter = new MemberInfoPrinter();
-		infoPrinter.setMemberDao(memberDao());
-		infoPrinter.setPrinter(memberPrinter());
		return infoPrinter;
	}
```
마찬가지로, Autowired를 붙임으로서 set 메서드가 없어지는것.

하지만 이렇게 할 수 있는것은,
```java
@Bean
	public MemberDao memberDao() {
		return new MemberDao();
	}
```
이런식으로 bean으로 미리 같은 이름으로 선언이 되어 있기 때문이다.
타입이 달라도 오류가 난다. 
boot로 넘어가면, @Bean을 붙여두면, 굳이 Appctx에서 return new MemberDao(); 하는 Bean을 등록하는 방식이 아니라
클래스 선언부에
@Bean
public class MemberDao 이런식으로만 해놔도 IoC container에서 자체적으로 new memberDao를 생성한다. 
사실 bean으로 선언했을 때 이걸 새로운 객체로 가져와서 사용한다는 것은 당연하니까? ( 안쓸거면 왜 bean으로 등록했담? )

만약 인터페이스를 구현한 bean이 단 하나라면, 해당 인터페이스에 @Autowired를 거는 것으로도 해당 빈을 가져올 수 있다고 한다.
ㅋㅋ 근데 인터페이스를 구현한 클래스가 하나만 있을 때만 오류가 생기지 않아서 위험할 것.

# 3. Qualifier을 이용한 의존 객체 선택

만약 Autowired의 범위에 포함되는 객체가 (주입될 수 있는 객체가) 2개 이상이라면, Qualifier로 어떤 객체를 주입시켜야 할 지 알 수 있다.
또는 뭐, 클래스명 대신에 Quialifier에 붙인 이름을 사용할 수 도 있다.

```java
@Bean
@Qualifier("정연호")
public Hero Hero1(){
    return new Hero();
}
@Bean
@Qualifier("최연수")
public Hero Hero2(){
    return new Hero();
}
@Autowired
@Qualifier("정연호")
public void superHeroLanding(Hero hero){
      hero.~~
} 
```
이런식으로, 연호형을 hero로 가져다 쓸 수 있다. 원래는 Bean으로 등록된 Hero 클래스들을 찾아 다녔을 것.

## 3.1 빈 이름과 기본 한정자

1.그럼 만약에 Qualifier로 등록해놓으면 Qualifier이름만 쓸 수 있는 것일까?
```java
	@Bean
	@Qualifier("memberPrinter")
	public MemberDao memberDao() {
		return new MemberDao();
	}
```
이런식으로 해놨다면? memberDao에 @Autowired안될까? 된다. 흠, 아무래도 memberDao 타입이 유일해서 된 것일수도

---------추가내용
@Autowired 자동 주입시 다음과 같은 순서로 이루어 진다.
[link](https://velog.io/@won-developer/%EC%8A%A4%ED%94%84%EB%A7%81-%EB%B9%88-%EC%9D%B4%EB%A6%84%EC%9D%B4-%EC%A4%91%EB%B3%B5-%EB%90%A0-%EB%95%8C-%ED%95%B4%EA%B2%B0%EC%B1%85)
1. 동일한 데이터 타입을 가지는 빈을 찾아낸다.
2. 빈이 2개 이상일 경우 필드명 또는 Parameter 이름으로 빈 이름을 찾아낸다.

@Qualifier은 다음과 같은 순서로 이루어 진다.

주입시 @Qualifier가 있다면 @Qualifier로 생성된 같은 빈 별칭을 찾는다.
만약 별칭으로 찾지 못할 경우 별칭이름으로 빈을 추가로 찾는다.

 

1) 타입이 같은 빈 객체를 검색한다. 객체가 한개면 그 빈 객체를 사용한다. 

 

2) 타입이 같은 빈 객체가 두개 이상이면, @Primary나 @Qualifier와 같은 값을 갖는 빈 객체를 찾고 존재하면 그 객체를 사용한다.

 

3) 타입이 같은 빈 객체가 두개 이상 있고, @Qualifier나 @Primary가 없다면 이름이 같은 빈 객체를 찾는다. 존재하면 그 객체를 사용한다.


------------

# 4. 상위/하위 타입 관계와 자동 주입

```java

@Bean
  public class MemberPrinter {
}
@Bean
public class MemberChildPrinter extends MemberPrinter {
}

```
이렇게 두개가 등록되어 있으면, 
```java
@Autowired
MemberPrinter memberprinter;
```
여기서 오류가 난다. 이럴 때 Qualifier가 필요한 것.
아니면 아예 Autowired 대상을
```diff
@Autowired
-MemberPrinter memberprinter;
+MemberChildPrinter memberChildprinter;
```
이렇게 바꿔버리자.

# 5. @Autowired annotation의 필수 여부

```java
public class Person{

@Autowired
GirlFriend girlFriend;

}
```
사람에게 girlfriend가 필수가 아닌데도, Autowired는 compile error를 일으킨다.

```diff
public class Person{
+@Autowired(required=False)
-@Autowired
GirlFriend girlFriend;

}
```
이런식으로 하면 매칭되는 빈이 없어도 자동주입을 수행하지 않는다.
다만 , 이제는 자바8의 Optional을 사용해서 인자가 굳이 필요하지 않음을 알릴 수도 있다.
```java
public class Person{

@Autowired
public void goForDate(Optional<GirlFriend> girlFriend){
        if(girlFriend.isPresent()){
            System.out.println("하하 호호");
         }
        else{
             System.out.println("몽땅 망해라~");
        }
}
```
이런 경우, Optional이라면 일치하는 빈이 존재하면 해당 빈을 값으로 갖는 Optional을 인자로 전달.
Optional 사용하는 코드는 값 존재 여부에 따라 의존 객체를 사용.

```diff
public class Person{

@Autowired
+public void goForDate(@Nullable GirlFriend girlFriend){
+        if(girlFriend != null){
            System.out.println("하하 호호");
         }
        else{
             System.out.println("몽땅 망해라~");
        }
}
```
Nullable annotation을 쓰면 해당 빈이 없으면 null을 인자로 전달한다.
Nullable은 spring의 annotation. 

@Autowired 의 required=false로 할때랑 다른건, Nullable을 쓰면 자동 주입할 빈이 존재하지 않아도 메서드 호출. 

(@Autowired를 붙여놓은 애들은 자바 프로그램이 시작될 때 한번씩 실행되는데, required==false라면 해당 메서드는 실행되지 않는다)
```java
	@Autowired
	public void setMemberDao(MemberDao memberDao) {
		this.memDao = memberDao; System.out.println("안녕프로그램");
	}
	@Autowired
	public void setPrinter(MemberPrinter printer) {
		this.printer = printer;
	}
	@Autowired
	public void goForDate(MemberDao memberDao){
		System.out.println("goForDate도 실행된다구");
	}
```


## 5.1 생성자 초기화와 필수 여부 지정 방식 동작 이해

생성자에서 초기화를 하게 해놓고서, Autowired(required=false) 이것도 붙여 놓으면 어떤 것으로 초기화가 될까?
1.  만약 Autowired에서 매칭되는 bean이 없다면
    -  기본 생성자에서 set 된 객체가 남아있는 것을 확인할 수 있다.
    -  또 원래 required==false면 null이 전달될 텐데, 덮어쓰기가 안된 것을 보면, null을 전달 안한 것.
    -  해당 클래스 안의 Autowired가 생성자 이후에 불릴 수 밖에 없음

생성자로 초기화 해놓고 @Autowired 걸어놓고, 인자에 @Nullable 애노테이션 사용하면? null을 전달하게 된다.
그래서 null값으로 덮어 씌워진다. Optional으로 매칭되는 빈이 없으면 값이 없는 Optional 할당. (if girlFriend.isPresent())에서 걸리겠지.

# 6. 자동 주입과 명시적 의존 주입 간의 관계

```java
@Configuration
public class AppCtx{
    @Bean
    public Person girlfriend(){
          return new GirlFriend();
    }
@Bean
@Qualifier("girl")
    public Person girlfriend2(){
          return new GirlFriend();
    }
    @Bean
    public MemberPrinter listPrinter(){
          Person person = new 정연호();
          person.setGirlFriend(girlfriend())
          return person;
      } 
}

/////정연호 클래스

public class 정연호{
      @Autowired
      @Qualifier("girl")
      public void setGf( GirlFriend girlfriend){
          this.girlfriend = girlfriend;
      }
}
```
이런식으로 했다면,  listPrinter 메서드에서도  정연호의 girlfriend가 set되고,
정연호 클래스 안의 Autowired가 불리면서 set될건데?
이렇게 configuration안에 들어있더라도, Autowired annotation 붙어 있으면 자동주입을 통해 일치하는 빈을 주입한다.
차라리 자동주입만 사용하는 것이 나으니 그렇게 하도록.
-------------------------------------------------------------------------

# CH 5 컴포넌트 스캔

스프링이 직접 클래스를 검색해서 빈으로 등록해주는 기능.
설정 클래스에서 bean으로 등록하지 않아도, 원하는 클래스를 bean으로 등록할 수 있다.

@Component:

스프링에 빈을 등록하기 위해 사용되는 어노테이션. @Bean은 함수 위에 사용되는거, @Component는 클래스 위에 사용되는거.
@Controller: Spring MVC에서 사용하기 위함. @RequestMapping과 함께 사용 가능
@Service: service layer
@Repository: persistence layer 
@Configuration: 얘도 component아래있어.
@Aspect
이 controller, service, repository 어노테이션은 모두 @Component를 상속받고 있어서, 결국 스프링에 빈을 등록하기 위해 사용되는 어노테이션

# 1. @Component 로 스캔 대상 지정
@Component("123") 이러면 123이라는  이름으로 빈을 등록한 것.
```java
@Component 
public class ChangePasswordService{
}
```
이런식으로 인자를 안주었다면, changePasswordService가 그대로 (첫글자만 소문자가 되고) bean이름이 된다.
#2. @Component 스캔설정
```java
		ctx = new AnnotationConfigApplicationContext(AppCtx.class);
```
AppCtx설정 클래스에다가 @ComponentScan(basePackages={"spring"}) 이렇게 두면, 
spring패키지와 그 하위 패키지에 속한 클래스를 대상으로 스캔을 진행한다. 해당 클래스 중에서 @Component 붙은 클래스의 객체 생성해서 빈으로 등록해 놓는다.

#4. 스캔 대상에서 제외하거나 포함시키기

excludeFilters 속성으로 특정 대상을 자동 등록대상에서 제외가능.

@ComponentScan(basePackages={"spring"} , excludeFilters=@Filter(type = FilterType.REGEX, pattern = "spring\\..*Dao"))
이런식으로 정규식을 세워서 spring.으로 시작하고, Dao로 끝나는 것을 제외시킨다.

- 자바에서 \를 표현하려면 \\처럼 사용해야 합니다.
- \뒤에 특수문자가 오면 그 특수문자를 의미합니다.

\\. 이 .을 가리킨다.

patterns를 써서 [ ] 배열을 둘 수도 있다.

아니면, 특정 클래스를 지칭할 수도 있다.

@ComponentScan(basePackages={"spring"} , excludeFilters=@Filter(type = FilterType.ANNOTATION, classes = {NoProduct.class, ManualBean.class})) 

이러면 @NoProduct , @ManualBean 붙인 클래스들은 컴포넌트 스캔 대상에서 제외된다.

# 5. 컴포넌트 스캔에 따른 충돌 처리

컴포넌트 스캔으로 자동으로 빈 등록할 때는 충돌에 주의. 빈 이름 충돌과 수동 등록에 따른 충돌이 발생 가능하다.

## 5.1 빈 이름 충돌

package가 다르면 같은 이름의 클래스를 작성할 수있다.

myapp.정연호.MyClass.class
myapp.최연수.MyClass.class
근데, 만약 myapp에서 컴파일하는데 둘다 Myclass로 빈이 등록되어 있다면?
오류가 난다. 

## 5.2 수동 등록한 빈과 충돌
@Component
public class MemberDao 
이건 memberDao라는 bean으로 등록.
```java
@Bean
public MemberDao memberDao(){

}
```
이렇게 해두면? 수동 등록된 AppCtx 의 bean만 등록이 된다.
```diff
@Bean
-public MemberDao memberDao(){
+public MemberDao memberDao2(){

}
```
memberDao와 , memberDao2 bean이 생겼는데, Qualifier를 통해 선택해서 쓰게 해야 한다. (타입이 겹친다)

```
@Autowired
MemberDao memberDao
```
이렇게 했을 때, memberDao, memberDao2 둘중에 뭐가 들어가야할지 모른다.