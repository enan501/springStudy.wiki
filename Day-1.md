## Day 1
> 모임날짜: 2020-08-08(토)  
> 참여자: `강인한, 김근욱, 최승연`  

## Contents  
1. 환경 설정  
  1.1 막혔던 곳  
  1.2 의문점 해결  
2. 스프링  
  2.1 스프링의 주요 특징  
  2.2 스프링의 동작  
3. 의존성 주입  
  3.1 의존성 주입의 개념  
  3.2 단일 생성자의 묵시적 자동 주입  
4. 어노테이션 정리  
***
### 1. 환경 설정  
[참고 서적](https://book.naver.com/bookdb/book_detail.nhn?bid=13993776)은 이클립스와 maven을 기준으로 설명하나, 여러 추천에 의해 IntelliJ와 gradle을 사용해 환경을 설정하기로 했다.  
#### 막혔던 부분  
> log나 annotation 부분에서 cannot find symbol 에러가 날 때 -> 아래 내용을 build.gradle에 추가해주기  
> ```
> annotationProcessor 'org.projectlombok:lombok:1.18.12'
> testAnnotationProcessor 'org.projectlombok:lombok:1.18.12'
> ```
### 2. 스프링  
#### 2.1 스프링의 주요 특징  
1. POJO(Plain Old Java Object) 기반  
>    POJO : 별도의 라이브러리에 종속적이지 않고, 일반적인 Java 코드를 이용해 구성된 객체  
  * POJO가 지켜지지 않은 예시  
(특정 환경(여기서는 리스너)에 결합도가 높음. MessageListener를 이미 상속받았기 때문에 다른 객체에 대한 상속이 제한되고, 다른 리스너로 교체하기도 번거로움)  
```
public class ExampleListener implements MessageListener {

  public void onMessage(Message message) {
    if (message instanceof TextMessage) {
      try {
        System.out.println(((TextMessage) message).getText());
      }
      catch (JMSException ex) {
        throw new RuntimeException(ex);
      }
    }
    else {
      throw new IllegalArgumentException("Message must be of type TextMessage");
    }
  }
```
  * POJO 지향적인 예시 (특정 환경과 결합도가 낮음. 다른 리스너로 교체하고 싶은 경우 코드는 재사용되고 어노테이션만 갈아끼우면 됨) 
```
@Component
public class ExampleListener {

  @JmsListener(destination = "myDestination")
  public void processOrder(String message) {
    System.out.println(message);
  }
}
```
>    이해를 돕기 위해 POJO 방식이 아닐 때를 생각해 보면,  
>     1) 특정 기술에 의존적이게 되어 확장성이 매우 떨어지고,  
>     2) 독립적으로 테스트 하기도 힘들고,  
>     3) 코드의 재사용성도 낮아 어떤 API를 교체한다고 했을 때 많은 곳을 수정해야 하며,  
>     4) 가독성도 떨어진다.  
>    그렇기 때문에 POJO 방식을 따르면 생산성에서도 유리하고 테스트가 쉽다.
2. 의존성 주입을 통한 객체간 관계 구성  
>   [3.1](https://github.com/enan501/springStudy/wiki/Day-1/_edit#3-%EC%9D%98%EC%A1%B4%EC%84%B1-%EC%A3%BC%EC%9E%85)에서 자세히 설명
3. AOP(Aspect Oriented Programming) 지원  
>  (횡단 관심사 : 비즈니스 로직은 아니지만 반드시 처리가 필요한 부분 (대부분의 시스템이 공통으로 가지고 있는 보안이나 로그, 트랜잭션 등의 부분))  
>  AOP란 횡단 관심사를 모듈로 분리하는 프로그래밍 패러다임  
>  개발자가 핵심 비즈니스 로직에만 집중할 수 있게 해주고, 코드 수정 최소화, 유지보수 수월  
4. 편리한 MVC 구조  
5. WAS에 종속적이지 않은 개발 환경  

#### 2.2 스프링의 동작  
과정
1. 스프링 프레임워크 시작 - 스프링이 사용하는 메모리 영역 ( = 컨텍스트) 만듦 ( = Application Context 라는 이름의 객체)
2. 자신이 생성하고 관리해야 하는 객체들에 대한 설정이 필요한데, 이 설정들이 적힌 파일이 root-context.xml
3. Context:component-scan 태그의 내용을 통해 패키지를 스캔
4. 해당 패키지에 들어있는 클래스 중 @Component 붙어있는 클래스들의 인스턴스 생성
5. Restaurant 객체는 Chef 객체가 필요하다는 어노테이션 @Autowired 이 있으므로, 스프링은 Chef객체의 레퍼런스를 Restaurat 객체에 주입  
#### 3. 의존성 주입  
3.1 의존성 주입을 통한 객체간 관계 구성  
>   (의존성 : 하나의 객체 A가 다른 객체 B가 없으면 동작 불가능 (A가 B에 의존적이다))  
>   의존성 주입은 스프링이 ‘A는 B가 필요하다’ 라는 것을 미리 알고 B객체에 대한 레퍼런스를 A에게 주입해준다는 것!  
>   위 예시에서 A와 B 같이 스프링이 관리하는 객체들을 'Bean' 이라고 부르고, 스프링에서 이 Bean들을 관리하는 객체를 Application Context 라고 한다.  
>   Application Context는 Bean들을 생성하고 관계를 맺는 역할을 한다.