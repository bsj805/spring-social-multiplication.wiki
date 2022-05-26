# CH 6

# 1. 컨테이너 초기화와 종료

스프링 컨테이너는 시작과 종료라는 라이프사이클을 갖는다. 
처음 ApplicationContext 생성자로 객체 생성하며 스프링 컨테이너를 초기화하고,각 빈들이 생성, 의존주입들이 진행.
컨테이너 사용은 close()를 하면서 끝나.

# 2 스프링 빈 객체의 라이프사이클

1. 스프링 컨테이너 초기화
2. Autowired 의존 주입 진행
3. bean 객체의 초기화 수행
4. 스프링 컨테이너 종료되면서 빈 객체의 소멸자 호출, 소멸

## 2.1 빈 객체의 초기화와 소멸 : 스프링 인터페이스

 빈 객체의 초기화와 소멸을 위해 [InitializingBean, DisposableBean ] 인터페이스에 생성과 소멸에 대한 메서드를 정의해놨다.
빈 객체로 등록될 때 이 인터페이스를 구현하는 것.
빈 객체에 등록한 뒤, 초기화 과정이 필요하다면 위 인터페이스 상속해서 메서드 오버라이딩 하면 된다.

ex.) DB 커넥션 풀은 초기화때 DB 연결, 소멸할 때 DB연결 해제.
```java
public class Main {

	public static void main(String[] args) throws IOException {
System.out.println("이제 ctx를만든다");
		AbstractApplicationContext ctx = 
				new AnnotationConfigApplicationContext(AppCtx.class);
		System.out.println("이제 Bean을 가져온다");
		Client client = ctx.getBean(Client.class);
		System.out.println("이제 Bean을 채워넣었다");
		client.send();
		System.out.println("이제 Bean을 소멸시킨다");
		ctx.close();
	}

}
--------------------
public class Client implements InitializingBean, DisposableBean {

	private String host;

	public void setHost(String host) {
		this.host = host;
	}

	@Override
	public void afterPropertiesSet() throws Exception {
		System.out.println("Client.afterPropertiesSet() 실행");
	}

	public void send() {
		System.out.println("Client.send() to " + host);
	}

	@Override
	public void destroy() throws Exception {
		System.out.println("Client.destroy() 실행");
	}

}
```
즉, 생성될때 afterPropertiesSet, send()부를때 Client.send() , 소멸될때 Client.destroy()실행 이렇게 되는거.
실행시켜보면,
```bash
이제 ctx를 만든다
Client.afterPropertiesSet() 실행
Client2.connect() 실행
이제 Bean을 가져온다
이제 Bean을 채워넣었다
Client.send() to host
이제 Bean을 소멸시킨다
Client2.close() 실행
Client.destroy() 실행
```
흠, Client의 생성자를 따로 만들어서 System.out.println을 해봤는데 그건또 실행이 안된다.
맞다. 아예 Exception을 던지게 해버렸는데 contstructor는 불리지 않는다.
아예 모든 init을 afterPropertiesSet에서 하게되나보다.

## 2.2 빈 객체의 초기화와 소멸 : 커스텀 메서드
위처럼 인터페이스 상속을 하는 것이 아니라, @Bean(initMethod = "connect", destroyMethod="close") 처럼 메서드 이름을 넣어줌으로서 초기화와 소멸을 시킬 수 있다.
<img width="593" alt="image" src="https://user-images.githubusercontent.com/47310668/170494735-c2153b5c-57ec-4141-9e36-3195d2092e3f.png">


after properties set 이거를 수동으로도 부를 수가 있었는데, 책에서 문제가 되는 것처럼 이야기해서 뭐 자동으로 에러를 내나 싶었는데 그런건 아니다.
단, 이들 initMethod, destroyMethod는 파라미터가 없어야 한다.



# 3. 빈 객체의 생성과 관리 범위
빈은 싱글톤 패턴때문에, 항상 같은 객체를 참조하게 된다. 만약 매 실행마다 객체를 새로 만드는 방식의 빈을 원한다면 
@Bean
@Scope("prototype")으로 선언하면된다.
다만 프로토타입 범위의 빈을 사용하면 컨테이너를 종료해도 빈의 소멸 메서드를 실행하지는 않아서, 직접 처리해줘야 한다.

-----------------------

CH 7 AOP 프로그래밍 (Aspect oriented programming)

# 1. 프로젝트 준비
 스프링 프레임워크의 AOP기능은 spring-aop 모듈이 제공. 
```java
public class RecCalculator implements Calculator{

    @Override
    public long factorial(long num){
        if(num==0)
            return 1;
        else
            return num*factorial(num-1);
    }
}

public class ImpeCalculator implements Calculator{

    @Override
    public long factorial(long num){
        long result=1;
        for(long i =1 ; i<=num;i++){
            result*=i;
        }
        return result;
    }
}

```
# 2. 프록시와 AOP
 이 함수들의 실행시간을 재려면 어떻게 할까? 메서드의 시작과 끝에서 시간을 구해서 차이를 호출한다. 
근데 재귀함수의 경우, 이 함수를 래핑해서 외부의 함수를 하나 만들고,  아래와 같은 방식으로 재는 수밖에 없다.
```java
wrapRecursive(long n){
     시간 시작()
     RecCalculator
     시간 종료()
}
```
그런데, 시간 시작() 시간 종료() 코드가 그럼 계속 중복되는 문제가 발생할 것이다. 
프록시 객체가 출현하는 이유이다.

프록시는 한 곳에서 여러 요청을 모아서 처리하는 방식을 일컫는다. 

그래서 저렇게 wrapFunction 하나를 만들고, 생성자로 Calculator 인터페이스를 구현한 객체를 받게 만들어놓으면 
(의존 주입을 하면) 모두 이 wrapRecursive를 거치게 되면서 시간을 잴 수 있겠지?

그러면, 굳이 Imp, Rec 함수에 각각 시간을 재는 기능을 넣을 필요 없이, 외부의 클래스에 기능을 넣어 wrapping이 가능하다.
이렇게 부가 기능을 제공하는 wrapping 객체를 proxy라고 부른다. 파이썬에서는 decorator, react에서는 middleware, 등등

wrapRecursive 객체를 프록시로 부르고, 다른 Imp, Rec를 프록시의 대상객체로 부른다. 

_사실 프록시는 주로 접근 제어 관점에 초점이 맞춰져 있고, decorator는 기능 추가와 확장에 초점이 맞춰져 있어 시간 재는거 추가하는건 decorator 같은 느낌_

여러 객체에 공통적으로 적용할 수 있는 코드를 묶는다는 느낌이다. 이런 공통 기능 구현을 핵심 기능 구현에서 분리하는 것이 AOP의 핵심

## 2.1 AOP

AOP는 핵심 기능 코드의 수정 없이 공통 기능을 수행할 수 있도록 하는 것이다.
방법으로 생각해볼 수 있는 세가지

1. 컴파일 시점에 코드에 공통 기능을 삽입한다.
2. 클래스 로딩 시점에 바이트 코드에 공통 기능을 삽입한다
3. 런타임에 프록시 객체를 생성해서 공통 기능을 삽입한다.

1,2는 스프링 AOP에서는 지원안함. 3번이 Spring이 지원. 
스프링 AOP는 target만 지정해놓았다면, 프록시 객체를 알아서 생성해서 
<프록시 객체에서 어떤 기능을 수행해야 하는지>만 잘 구현하면 된다.
______

|용어 | 의미|
|---| ---- |
|Advice | 메서드 앞에 할지, 뒤에할지, around로 할지|
|JoinPoint | advice를 적용할 수 있는 지점. 메서드 호출에 지정가능 |
| Pointcut | Joinpoint의 부분 집합으로 실제 Advice가 적용되는 조건. Advice가 적용될 JoinPoint를 선정하는 방법을 이야기한다. 모든 JoinPoint에 Advice를 적용하는 것이 아닌 특정 Join Point에 Advice를 적용하는 것이 일반적. Advice를 사용한 JoinPoint(사용할 위치)를 선정하는 방법이 Pointcut |
|Weaving| Advice를 핵심 로직 코드에 적용하는것 weave 구멍같은게 없도록 꼼꼼히 직물등을 짜는거 생각|
|Aspect | 여러 객체의 공통적으로 적용되는 기능 - 보통 주소 (URL) 검증, 피싱방지 등등

____
 
## 2.2 Advice 종류
Before , After Return, After Throw, After (finally 정도), Around (앞뒤에 실행시키기)

# 3. 스프링 AOP 구현
스프링 AOP로 공통 기능 구현, 적용은 단순하다.

1. Aspect로 사용할 클래스에 @Aspect 애노테이션 붙이기 (공통기능 객체에 붙이는거)
2. @Pointcut 애노테이션으로 어떤 객체 실행시킬지 정하기
3. 공통 기능 구현한 메서드에 @Around 애노테이션 적용 (공통 기능 객체의 메서드에 붙이기)

## 3.1 @Aspect, @Pointcut, @Around 

원래 
```java
@Component
@Aspect
public class PerfAspect {

@Around("execution(* com.saelobi..*.EventService.*(..))")
public Object logPerf(ProceedingJoinPoint pjp) throws Throwable{
long begin = System.currentTimeMillis();
Object retVal = pjp.proceed(); // 메서드 호출 자체를 감쌈
System.out.println(System.currentTimeMillis() - begin);
return retVal;
}
}

```
이런식으로, Around안에다가 PointCut을 명시해도 되지만, 여러 곳에서 사용한다면

```java
@Pointcut("execution(public * chap07..*(..))")
private void publicTarget(){}
```
이런식으로 해놓고 @Around("publicTarget()") 이런식으로 할수도 있다.

지금 명시한건 퍼블릭 메서드중에 return type은 상관없고, chap07패키지의, 또는 하위패키지의 모든객체

execution(* com.saelobi..*.EventService.*(..))가 의미하는 바는 com.saelobi 패키지의 또는 하위 패키지 중 EventService 객체의 모든 메서드에 이 Aspect를 적용하겠다는 의미다.

내부에서 
|이름|설명|
|---|----|
|getSignature().getName()| 실행시킨 메서드 이름이 나온다.  |
|getTarget().getClass().getSimplename| 클래스이름이 나온다 |
|joinpoint.getArgs()| 메서드에 들어간 인자를 얻어올 수 있다. |
이런걸 사용한다.

RecCalculator 로 factorial(5)를 계산했을때 이처럼 나온다.
<img width="555" alt="image" src="https://user-images.githubusercontent.com/47310668/170494683-42f5a605-0bee-483a-b7f7-dc9cfbe7ac60.png">
이제 AppCtx.java에서 Aspect를 적용할 수 있게 @EnableAspectJAutoProxy 를 클래스에 붙여준다.
이게 Aspect 애노테이션이 붙은 빈 객체를 찾아서 빈 객체의 pointcut 설정과 around 설정 적용

spring boot로 넘어가면, Aspect 위에 
@Component
@Aspect
이런식으로 붙여서 사용해서 컴포넌트 스캔당할 수 있게 한다. (일반 스프링mvc와 스프링부트의 가장 큰 차이는 tomcat이 스프링부트에 내장)

## 3.2 ProceedingJoinPoint의 메서드:

보통은 proceed() 메서드만 호출하는데, 
|이름|설명|
|---|----|
|getSignature()| 실행시킨 메서드 정보  |
|getTarget()| 객체정보 |
|getArgs()| 파라미터 목록 |

Singature은 getName: 메서드이름
toLongString() 호출되는 메서드 완전히 표현 (리턴 타입, 파라미터 타입포함)
toShortString() 축약해서 표현한 문장 구함.

# 4. 프록시 생성 방식

```java
		RecCalculator cal = ctx.getBean("calculator", RecCalculator.class);
Exception in thread "main" org.springframework.beans.factory.BeanNotOfRequiredTypeException: Bean named 'calculator' is expected to be of type 'spring.RecCalculator' but was actually of type 'com.sun.proxy.$Proxy17'
```
왜지? 생각해보면, 사실 wrapper class (proxy)에 의해 RecCaculator는 실행되는 상태이기 때문에 그렇다.
$Proxy17이 Calculator cal = ctx.getBean 에서 받아졌던 이유는 Calculator를 구현한 프록시 객체이기 때문에.
즉, Calculator 인터페이스를 상속한다. 따라서 오류가 안났던 것이다.

아마도 RecCaclulator가 상속했던 인터페이스나 클래스를 보고서 이를 따라가는 것. 
위 문제를 해결하려면 RecCalculator를 proxy가 상속받도록 해야한다. 
@EnableAspectJAutoProxy(proxyTargetClass = true) 로 설정을 바꿔주면 된다.

## 4.1 execution 명시자 표현식
스프링 AOP는 public 메서드에만 적용가능. public만 의미가 있다.
리턴 타입패턴은 리턴 타입을 명시한다. 
*은 모든 값, ..은 0개 이상이란 의미 표현. 
```bash
* pkgname..*.*(..) 
```
아무 선언자나, pkgname밑 0개이상 패키지에 대해, 인자가 0개이상인 아무 메서드.

## 4.2 Advice적용 순서
한 pointcut에 여러 advice를 적용할 수도 있다.
예를들면, 피싱 디텍션 -> IP 체크 -> 메인함수
어떤 Aspect가 먼저 실행되기를 바란다면 @Order 를 붙인다.
@Order(1)이 가장 우선순위가 높다. 

##4.3 Around의 pointcut설정과 pointcut재사용
 

```diff
- @Around("execution(* com.saelobi..*.EventService.*(..))")
+ @Pointcut("execution(public * chap07..*(..))")
+ private void publicTarget(){}
```
이런식으로 바꾸는거. 다른 Aspect에서도 publicTarget()이 public 메서드라면 pointcut을 공유할 수 있다.
@Around("aspect(패키지이름).aspectClass(클래스이름).publicTarget() 이런식으로 호출
pointcut만 정의하는 클래스를 두는것도 좋다.


koroutine: 코틀린에서 사용