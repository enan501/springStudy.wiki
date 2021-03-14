## Day 8
> 모임날짜: 2020-03-07(일)  
> 참여자: `강인한, 김근욱, 최승연, 한승엽`  
> 주제:  1.JPA / 2.RESTFUL API / 3.JWT / 4.Controller Advice   
> 기타: Spring boot -> nest.js 로 (잠시) 전환!

# 1. JPA  
내용 살펴보기: https://www.notion.so/seungyeondev/10-ab67fabc814b4313a3ffee5c7e5d684c

# 2. REST / RESTFUL API 

## REST란
Representational State Transfe라는 용어의 약자이다.
자원을 URI로 표시하고 해당 자원의 상태를 주고 받는 것을 의미한다.  

### REST의 구성요소  
- 자원(Resource): URI  
- 행위(Verb): HTTP METHOD  
- 표현(Representations)  
<br/>


### REST의 특징  
1. Server-Client구조  
    - REST Server: API를 제공하고 비즈니스 로직 처리 및 저장을 책임진다.  
    - Client: 사용자 인증이나 context(세션, 로그인 정보) 등을 직접 관리하고 책임진다.  
    - 서로간 의존성이 줄어든다.  
2. Stateless(무상태)  
    - REST는 Server에서 Client Context를 유지X  
    - 각각의 요청을 별개의 것으로 인식
3. Cacheable  
    - HTTP의 기존 웹 표준을 그대로 사용하기 때문에 HTTP가 가진 캐싱 기능 적용이 가능하다.  
4. Layered System  
    - Client는 REST API 서버만 호출  
    - REST API서버는 필요한 계층을 유연하게 추가할 수 있다. ex) 암호화, 로드밸런싱..
5. Interface 일관성  
    - HTTP표준를 지킨다면 언어나 플랫폼의 제약을 받지 않는다.  

## REST API란  
Rest 기반의 규칙들을 지켜서 설계된 API를 Rest API 혹은 Restful API이라고 한다.  

### REST API 설계 규칙    
1. URI는 정보의 자원을 표현해야 한다.  
    - 주소에 행위보다는 명사가 들어가야 한다.
    - 대문자 보다는 소문자
2. URI에 HTTP METHOD가 들어가서는 안된다.
    - ex) member/delete/id?=1  (X)  
3. 가독성을 높일때는 '_' 보다는 '-' 사용  
4. 파일 확장자는 URI에 표시하지 않는다.  
5. URI의 마지막엔 '/'를 사용하지 않는다.  


# 3. JWT  


# 4. Controller Advice  
