## Day 6
> 모임날짜: 2020-02-06(토)  
> 참여자: `강인한, 김근욱, 최승연, 한승엽`  
> 주제:  클린 코드 8. 경계 / Bakery Domain CRUD 구현 

# Contents  
1. 클린 코드 8장 - 경계 
    - 외부 코드 사용하기
    - 학습 테스트
    - 아직 존재하지 않는 코드 사용
    - 깨끗한 경계
    - 질문
2. Bakery Domain CRUD 구현  
    - SecurityConfig
    - BakeryController
    - BakeryService
3. 보너스
    - Valid

## 1. 클린 코드 8장 - 경계 
> 시스템에 들어가는 소프트웨어를 직접 다 개발하는 경우는 드물다
- 구매한 패키지, 오픈 소스, 다른 팀에서 개발한 컴포넌트 등을 이용하는데, 이러한 외부 코드를 우리 코드에 깔끔하게 통합해야만 함
- 이 장에서는 소프트웨어 경계를 깔끔하게 처리하는 기법과 기교를 살펴본다.
- 이 장에서 말하는 '경계'란 ?
    : 직접 개발한 코드와 외부 코드를 통합하기 위해 작성하는 코드 부분

### 외부 코드 사용하기
- 인터페이스 제공자 : 적용성을 최대한 넓히려 애씀
- 사용자 : 자신의 요구에 집중하는 인터페이스를 바람
    → 이 차이로 인해 시스템 경계에서 문제가 생길 소지가 많음
- 경계 인터페이스를 Wrapper 클래스로 감싸기
- ex) Map 클래스
    - 다양한 기능을 제공 (우리 코드에 필요없는 기능까지도)
    - 그만큼 사용하는 데에 제약이 없어서 위험함
        → Map객체를 포함하는 wrapper class를 만들고, 필요한 기능만 정의하며 외부로 Map instance를 노출시키지 않는다.

### 학습 테스트
ex) 타사 라이브러리를 처음 가져와서, 사용법이 분명치 않은 상황
```
1. 하루나 이틀(혹은 더더더) 문서를 읽으며 사용법을 결정
2. 코드를 작성해 라이브러리가 예상대로 동작하는지 확인
3. 디버깅(의 반복)
```
⇒ 이 문제를 `학습 테스트` 로 해결
- 외부 코드를 호출하는 대신 먼저 **간단한 테스트 케이스**를 작성해 외부 코드를 익힘
- *학습 테스트* 는 프로그램에서 사용하려는 방식대로 외부 API를 호출(API를 사용하려는 목적에 초점을 맞춤)
- 학습 테스트는 공짜 이상이다
    - 외부 코드가 새 버전이 나옴 → 학습 테스트 돌려서 이상 있는지 확인하면 됨
    - 필요 이상으로 낡은 버전을 사용하려는 유혹에서 빠져나올 수 있음

### 아직 존재하지 않는 코드 사용
- 아직 존재하지 않는(지금 알지 못하는) 코드 영역을 개발할 때 편리
- 필요한 인터페이스를 정의/구현함으로써 전적으로 통제 가능
    → 필요한 내용을 수행할 가짜 클래스를 만들어두면(요구사항 명세서 같음), 나중에 그 분야 전문가가 그대로 만들어주면 됨.
- 테스트 편리

### 깨끗한 경계
- 경계에 위치하는 코드는 깔끔하게 분리해야 함
- 기대치를 정의하는 테스트 케이스를 작성해야 함
- 새로운 클래스(wrapper)로 경계를 감싸거나 Adapter 패턴을 사용해 우리가 원하는 인터페이스로 변환
- 깨끗한 경계를 작성하면
    - 우리 코드에서 외부 패키지를 세세하게 알아야 할 필요 없음
    - 가독성, 일관성 높아지고 외부 패키지가 변했을 때 변경할 코드 감소

### 질문
- 어떤 기준으로 우리 코드 / 외부 코드(경계를 깔끔하게 처리해야 할)를 나눌까?  

## 2. Bakery Domain CRUD 구현 
* SecurityConfig
    * 기본적으로 bakery 관련 메서드는 일반 유저(customer)가 호출하지 못하도록 설정
```
                .antMatchers("/bakery/**").hasRole("SELLER")
                .anyRequest().hasAnyRole("USER","SELLER")
```
* BakeryController
    * api 명명 - RESTful 하게 만들어 볼 것 -> 다음 시간까지 관련 내용 공부해오기  
    * DTO는 계층 간 데이터를 전송하기 위해 사용. 그렇다면 Controller에서 Service 계층으로 createBakeryDTO와 authentication.name을 따로 전달하는 것이 바람직한가?
        -> createBakeryDTO에 name을 넣는 것은 위험할 수 있음. 따라서 두 정보를 포함하는 새로운 DTO를 만들어 전달하는 방식을 사용
코드  
```
@AllArgsConstructor
@RestController
@RequestMapping(value = "/bakery")
@Log4j2
public class BakeryController {

    private final BakeryService bakeryService;
    @PostMapping
    public ResponseEntity<String> createBakery(@RequestBody CreateBakeryDTO createBakeryDTO,
                                               Authentication authentication){
        bakeryService.createBakery(createBakeryDTO, authentication.getName());
        return ResponseEntity.ok("");
    }

    @GetMapping(value = "/{id}")
    public ResponseEntity<Bakery> getBakery(@PathVariable Long id){
        return ResponseEntity.ok().body(bakeryService.getBakery(id));
    }

    @DeleteMapping(value = "/{id}")
    public ResponseEntity<Bakery> deleteBakery(@PathVariable Long id){
        return ResponseEntity.ok().body(bakeryService.getBakery(id));
    }
}
```
* BakeryService
    * BakeryNotFoundException 정의해서 존재하지 않는 id에 대한 요청을 처리
    * 현재 유저에게 속해 있는 베이커리에만 delete, update 등의 요청을 보낼 수 있게끔 변경 필요
        -> bakeryRepository.findByIdAndOwnersId 와 같은 형식으로 찾을 수 있을까?
```
@AllArgsConstructor
@Service
public class BakeryServiceImpl implements BakeryService {

    private UserRepository userRepository;
    private BakeryRepository bakeryRepository;

    @Override
    public void createBakery(CreateBakeryDTO createBakeryDTO, String username) {
        Member owner = userRepository.findByName(username).orElseThrow(UserNotFoundException::new);
        bakeryRepository.save(createBakeryDTO.toEntity(owner));
    }

    @Override
    public Bakery getBakery(Long id) {
        return bakeryRepository.findById(id).orElseThrow(()-> new BakeryNotFoundException("bakery id",id.toString()));
    }

    @Override
    public void deleteBakery(Long id) {
        bakeryRepository.deleteById(id);
    }
}
```
---
## 보너스
### Valid
* Valid annotation을 이용한 예외 입력 처리
## dependency

```java
implementation("org.springframework.boot:spring-boot-starter-validation")
```
## 사용 예시

### DTO

- 조건을 주고 싶은 필드마다 조건 명시

```java
@Getter
public class SignupDTO {
    @NotBlank
    @Size(min=3,max=20,message="3~20자 사이로 작성해야 합니다.")
    String name;
    @NotBlank
    String phone;
    @Pattern(
            regexp = "^(?=.*?[A-Za-z])(?=.*?[0-9])(?=.*?[#?!@$%^&*-]).{8,20}$",
            message = "비밀번호는 영어, 숫자, 특수문자를 모두 포함해 8~20자 사이에서 작성해 주세요."
    )
    String password;

    public Member toEntity(PasswordEncoder encoder){
        return Member.builder()
                .password(encoder.encode(password))
                .phone(phone)
                .name(name)
                .build();
    }
}
```
### Controller

```java
// requestbody로 받는 인자에 @Valid 어노테이션 추가
@PostMapping(value = "/signup/customer")
public ResponseEntity<String> signupCustomer(@RequestBody @Valid SignupDTO signupDTO){
    authService.checkDuplicated(signupDTO);
    authService.createUser(signupDTO, "ROLE_USER");
    return ResponseEntity.ok("");
}
```

### 결과  
<img width="702" alt="Screen Shot 2021-02-15 at 12 25 18 AM" src="https://user-images.githubusercontent.com/46068444/107880924-25961d00-6f25-11eb-856e-aafa7be9725b.png">
