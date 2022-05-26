# 1. 의존 주입

## 1. 의존이 무엇일까?
의존이란 나와 관계없는 클래스의 로직이 내 클래스 안에 들어있는 것.
한 클래스 안에서 다른 클래스를 생성하는 것은 의존관계에 있는 객체를 생성하는 것.
한 클래스 안에서 다른 클래스의 메서드를 사용하는 것이 의존하는 것이다. 
( 내가 다른 클래스를 변경하려면 그것을 이용하는 클래스에도 변경이 영향이 간다.) 

## 2. 의존 주입
의존 주입이라는 것은 의존관계에 있는 객체를 받아서 사용할 수 있다는 것. 어디서? 외부에서.

일반적으로 의존 주입이라고 하는 것은 spring의 IoC(inversion of Control) 컨테이너를 통해서 이뤄진다. ( 앞 장에서는 ApplicationContext의 getBean()를 통해 의존 주입을 했었다.) 

```java
	public void setTermsBO(TermsBO termsBO) {
		this.termsBO = termsBO;
	}

	public void setCategoriesBO(CategoriesBO categoriesBO) {
		this.categoriesBO = categoriesBO;
	}

	public void setPagerInfoProvider(Provider<PagerInfo> pagerInfoProvider) {
		this.pagerInfoProvider = pagerInfoProvider;
	}

//         MemberRegisterService svc = new MemberRegisterService();  // 이건 의존 주입이 아님.
```
이런 것이 의존 주입이긴 하지만, autowired의 등장으로 사라져야 할 의존 주입 방식. (우리 부서 코드 레거시, 마지막은 책 예제)

# 2. DI를 통한 의존 처리
DI : Dependency Injection 
의존하는 객체를 직접 주입하는 위 방식들 대신, 의존 객체를 전달받는 방식.

# 3. DI와 의존 객체 변경의 유연함

만약
```java
 private MyCar mycar = new Sonata(); 
```
이렇게 차 한대를 뽑았는데, 만약 다른 차를 뽑게되면?
```java
private MyCar mycar = new Avante();
```
이런식으로 직접 내 코드를 수정해야 하는 일이 생긴다. 
만약 연호와 연수가 각각 MyCar 객체를 들고있어야 한다면?

```java
public class 연호{
 private MyCar mycar = new Sonata();
}
public class 연수{
 private MyCar mycar = new Sonata();
}
```
이런 코드를 일일이 찾아가서 new Avante()로 바꿔주는 일이 필요할 것이다.
그럼 대신 
- 생성자 연호(Mycar mycar) 
- 생성자 연수(Mycar mycar) 을 두고,

```java
private Car car = new Sonata();
연호(car);
연수(car);
```
이런식으로 두었다면, 
```java
private Car car = new Avante();
```
이렇게만 바꾸면 연호랑 연수는 자연스레 Avante를 mycar로 가질 수 있게 된다.
즉, 이렇게 변경의 유연함을 가질 수 있는 것이 DI의 장점이다.

- 싱글톤 패턴으로 그들이 모두 같은 인스턴스를 사용할 수 있다는 것은 DI의 또 다른 장점.
- 게다가 (new [클래스이름]) 인스턴스를 on-time에 만들 필요 없이 미리 생성해서 IoC Container가 갖고있게 할 수 있다 (Autowired로 field에 묶어두었을 때) == 속도가 빠르다.
- 싱글톤 패턴이 싫다면 prototype이라는 옵션을 bean에게 주어서 매 실행마다 새 인스턴스를 만들어 가지게 할 수 있다.
- >[Bean scope] (https://gmlwjd9405.github.io/2018/11/10/spring-beans.html)
<img width="1084" alt="image" src="https://user-images.githubusercontent.com/47310668/170494303-24003e0a-c89c-4a36-81dd-412d9f29c557.png">


## 팁
```java
Member member = memberDao.selectByEmail(req.getEmail());
if(member !=null) {
 throw new Exception;
}
memberDao.insert(member);
```
이런 코드가 있을때 member 이 null인 것을 확인할 필요 없이 그냥 try catch로 하고 냅두면, 어차피 member가 null이면 밑의 로직은
쓸모가 없으니까 코드를 간소화할 수 있다. (책리님이 추천하시는 코딩 방법)


# 5. 객체 조립기

```java
private Car car = new Sonata();
연호(car);
연수(car);
``` 
이 코드를 설명할 때, new Sonata()하는 코드는 원래 우리 눈에 드러나는 코드이면 안된다.
메인 메서드에서 이렇게 new Sonata()해서 주입하는 것이 나쁜 방법은 아니지만, 
객체를 생성하고, 의존 객체를 주입해주는 클래스를 따로 작성하는 것이 좋다.

이 객체가 Assembler. 모든 객체를 만들어서 해당 객체를 리턴해주는 메서드들을 갖고있는 클래스이다.

새로 bean (의존되어야 하는 클래스)을 등록하게 된다면, 이 Assembler에 변수를 추가하고, 여기서 new로 인스턴스를 생성해두면 될 것이다.


# 6. 스프링의 DI 설정
실제로 우리가 Assembler 클래스를 만들지는 않고, Spring이 알아서 한다.
@Configuration annotation으로 스프링 설정을 할 수 있다. 
configuration으로 등록을 해두면, @SpringBootApplication을 달았을 때 별도로 spring.setConfiguration(이 클래스 이름) 이런식으로 호출해주는 것이 없어도 자동으로 이 @Configuration을 적용시킬 수 있다. - 이것이 바로 ComponentScan. SpringBootApplication 하위에 존재한다.

이 @Configuration 밑에 있는 Bean들은 @Configuration이 등록된 순간부터 사용할 수 있다.

## 6.2 DI 방식  1 : 생성자 방식
```java
private Car car =new Sonata();
연호(car);
```
이 방식은 생성자를 통해 의존 객체를 주입 받는 것이다.

## 6.3 DI 방식 2 : setter 방식

Bean을 써야하는 클래스에서 setMethod를 제공해서 자신의 참조변수에 Bean을 담을 수 있게 한다.
```java
public class 연호{
  private Mycar mycar;
  
 public void setMycar(Mycar mycar){
   this.mycar=mycar
}
-----------
//다른 메서드에서
Car car = new Sonata();
연호instance.setMycar(car);
```

[생성자 주입을 @Autowired보다 권장하는 이유] (https://madplay.github.io/post/why-constructor-injection-is-better-than-field-injection)
- 순환 참조 방지
- 생성자 주입을 하면 객체가 생성되는 시점에 필요한 bean이 IoC 컨테이너에 생성된다

# 7 @Configuration 설정 클래스의 @Bean 설정과 싱글톤

```java
@Configuration
public class AppContextConfiguration{
@Bean
public MemberDao memberDao() {
   return new MemberDao();
}

@Bean
public MemberRegisterService memberRegSvc(){
   return new MemberRegisterService(MemberDao());
}
}
```

이렇게 하면 아래 MemberRegisterService에서는 이미 Bean으로 선언된 MemberDao를 가져다 사용할 수 있다.
싱글콘 패턴 때문에 이 밑에 불리는 모든 MemberDao()는 결국 같은 인스턴스를 사용한다.

# 8.1 @Configuration annotation, 빈, @Autowired annotation
여러개의 Configuration 파일이 존재할 수 있다.
컴포넌트 스캔이 없다면, 
```java
ctx = new AnnotationConfigApplicationContext(AppConfiguration1.class, AppConfiguration2.class) ; 
```
이런식으로 실행을 해야할 것이다.

# 8.2 @Import annotation
import도 두 개 이상의 설정 파일을 활용할 수 있다. 

다른 설정파일위에다가

```java
@Configuration
@Import(AppConf2.class)
public class AppConf1{

}
```
이런식으로 두면, 이 하나의 클래스에 두개의 설정파일이 묶인셈이다.
@Import ( { AppConf1.class, AppConf2.class} ) 이런식으로도 사용가능하다. 

# 9 . getBean()메서드

```java
ctx.getBean("빈 이름", 클래스이름.class);
```
이런식이었다.
만약 실제 빈 타입이랑 getBean()메서드에 지정한 타입이 다르면, 작동안해.
만약 클래스이름.class에 해당하는 bean이 하나뿐이면 그 빈을 준다.
