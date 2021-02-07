## Day 6
> 모임날짜: 2020-02-06(토)  
> 참여자: `강인한, 김근욱, 최승연, 한승엽`  
> 주제:  Jpa를 사용한 DDD패턴 프로젝트 설계 

# Contents  

# 1. DDD 패턴을 사용한 User부분 설계  
## 용어 정의  
### 1. DDD(Domain Driven Design)    
   도메인 주도 디자인이란 개발을 함에 있어 위에서 설명한 도메인이 중심이 되는 개발 방식
### 2. 도메인    
   예를들어 어떤 웹 서비스를 만들 때 회원을 가입하고, 회원을 탈퇴하는 일련의 작업은 "회원" 과 관련된 일련의 작업들이며 여기서 "회원" 이라는 도메인이 있다고 볼 수 있다.
## DDD의 목적   
### 1. DDD의 핵심적인 목표는 Loose Coupling, High Cohesion 으로 각 도메인이 연결성이 적고 높은 정도로 연관되어 보다 가벼운 설계  
  
참고: https://medium.com/react-native-seoul/%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%A3%BC%EB%8F%84-%EC%84%A4%EA%B3%84-domain-driven-design-in-real-project-1-%EB%8F%84%EB%A9%94%EC%9D%B8-83a5e31c5e45

<br/>
<br/>


### 프로젝트 구조(DDD기반)
<div><img src="https://user-images.githubusercontent.com/48399897/107146379-31189f80-698b-11eb-8ff0-36faa19a0788.JPG" width="40%" height="30%" > </div>  


***
### 컴포넌트별 주요 흐름 설명  
## 1. controller에서 rest api형식으로 user관련 request 처리  
<div><img src="https://user-images.githubusercontent.com/48399897/107146427-80f76680-698b-11eb-871c-e915634b94c3.JPG" width="40%" height="30%" > </div>  
### 1. @requestbody를 사용하여 dto에 매칭되는 변수값을 request시 받는다.  
### 1. @requestbody를 사용하여 dto에 매칭되는 변수값을 request시 받는다.  
### 2. serviceinterface를 사용하여 비즈니스 영역 호출  
<br/>
<br/>
## 2.  serviceinterface에서 상황에 필요한 함수 호출   
<div><img src="https://user-images.githubusercontent.com/48399897/107146429-8a80ce80-698b-11eb-8067-017290ba76c5.JPG" width="40%" height="30%" > </div>  
<br/>
<br/>
## 3.  serviceinterface에서 정의한 함수 구현  
<div><img src="https://user-images.githubusercontent.com/48399897/107146432-8f458280-698b-11eb-9ae9-2309f1735563.JPG" width="40%" height="30%" > </div> 
### 1. save함수는 repository를 통해 db에 insert하는 함수   
### 2. 기존의 mybatis를 통해 쿼리를 작성하는 방식대신 jpa를 사용하여 2번처럼 쿼리를 대신한다.  
<br/>
<br/>
## 4.  repository   
<div><img src="https://user-images.githubusercontent.com/48399897/107146439-9c627180-698b-11eb-9f09-e8e8823dc5c7.JPG" width="40%" height="30%" > </div> 
### 1. jpa에서 사용하는 db접근 인터페이스다.  
<br/>
<br/>
## 5.  entity  
<div><img src="https://user-images.githubusercontent.com/48399897/107146445-a4221600-698b-11eb-88da-5f35ba9efb79.JPG" width="40%" height="30%" > </div> 
### 1. 사용하는 객체  
<br/>
<br/>
## 6.  dto  
<div><img src="https://user-images.githubusercontent.com/48399897/107146360-0fb7b380-698b-11eb-8835-4b2886ca5658.JPG" width="40%" height="30%" > </div> 
### 1. jpa를 사용한 orm시 db에 접근하는 객체  
