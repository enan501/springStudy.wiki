## Day 6
> 모임날짜: 2020-02-06(토)  
> 참여자: `강인한, 김근욱, 최승연, 한승엽`  
> 주제:  Jpa를 사용한 DDD패턴 프로젝트 설계 

## Contents  
### 1. DDD 패턴을 사용한 User부분 설계
***  


***
## 2. DDD 패턴을 사용한 User부분 설계
### 용어 정의
#1. DDD(Domain Driven Design)
   도메인 주도 디자인이란 개발을 함에 있어 위에서 설명한 도메인이 중심이 되는 개발 방식
#2. 도메인
   예를들어 어떤 웹 서비스를 만들 때 회원을 가입하고, 회원을 탈퇴하는 일련의 작업은 "회원" 과 관련된 일련의 작업들이며 여기서 "회원" 이라는 도메인이 있다고 볼 수 있다.
### DDD의 목적
#1. DDD의 핵심적인 목표는 Loose Coupling, High Cohesion 으로 각 도메인이 연결성이 적고 높은 정도로 연관되어 보다 가벼운 설계
참고: https://medium.com/react-native-seoul/%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%A3%BC%EB%8F%84-%EC%84%A4%EA%B3%84-domain-driven-design-in-real-project-1-%EB%8F%84%EB%A9%94%EC%9D%B8-83a5e31c5e45




### 프로젝트 구조(DDD기반)
<div><img src="https://user-images.githubusercontent.com/48347010/103905366-dbf62d80-5141-11eb-9877-2912525c92fc.png" width="80%" height="60%"  alt="프로젝트 구조"> </div>  


***
### 주요 흐름 설명
# 1. controller에서 rest api형식으로 user관련 request 처리
# 2.