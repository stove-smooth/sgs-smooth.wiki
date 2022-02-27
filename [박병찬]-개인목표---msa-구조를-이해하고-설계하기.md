# msa 구조를 이해하고 설계하기
## MSA 구조에 대한 책을 통해 전체적인 구조를 이해한다.
- ddd가 왜 필요한지 이해한다.
- 객체를 기반으로 어떻게 도메인 모델을 구축하는지 이해한다.
- 엔티티와 벨류에 대해서 이해한다.
- dip 패턴이 무엇인지 파악한다.
- 애그리거트가 무엇인지, 어떻게 구분하는지 파악한다
- Bounded context가 무엇인지, 각 컨텍스트의 통합 관계를 이해한다.
- [x] 책을 통해 사전 배경지식을 이해한다 : DDD START

> 책이 절판돼서 도서관까지 가서 빌렸다...!
<img src="https://user-images.githubusercontent.com/66015002/155540301-a753e4a8-4991-4d2d-b120-acab2a55874a.jpg"  width="500" height="500"/>

### 읽고 정리 한 내용들

[1. 도메인 모델 시작](https://velog.io/@qkrqudcks7/ddd-start-1.-%EB%8F%84%EB%A9%94%EC%9D%B8-%EB%AA%A8%EB%8D%B8-%EC%8B%9C%EC%9E%91)

[2. 아키텍처 개요](https://velog.io/@qkrqudcks7/ddd-start-2.-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EA%B0%9C%EC%9A%94)

[3. 애그리거트](https://velog.io/@qkrqudcks7/ddd-start-3.-%EC%95%A0%EA%B7%B8%EB%A6%AC%EA%B1%B0%ED%8A%B8)

[4. 리포지터리와 모델구현](https://velog.io/@qkrqudcks7/ddd-start-4.-%EB%A6%AC%ED%8F%AC%EC%A7%80%ED%84%B0%EB%A6%AC%EC%99%80-%EB%AA%A8%EB%8D%B8%EA%B5%AC%ED%98%84)

[5. 리포지터리의 조회기능](https://velog.io/@qkrqudcks7/ddd-start-5.-%EB%A6%AC%ED%8F%AC%EC%A7%80%ED%84%B0%EB%A6%AC%EC%9D%98-%EC%A1%B0%ED%9A%8C-%EA%B8%B0%EB%8A%A5)

[6. 응용 서비스와 표현 영역](https://velog.io/@qkrqudcks7/ddd-start-6.-%EC%9D%91%EC%9A%A9-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%99%80-%ED%91%9C%ED%98%84-%EC%98%81%EC%97%AD)

[7. 도메인 서비스](https://velog.io/@qkrqudcks7/ddd-start-7.-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%9C%EB%B9%84%EC%8A%A4)

[8. 애그리거트 트랜잭션 관리](https://velog.io/@qkrqudcks7/ddd-start-8.-%EC%95%A0%EA%B7%B8%EB%A6%AC%EA%B1%B0%ED%8A%B8-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EA%B4%80%EB%A6%AC)

[9. 도메인 모델과 BOUNDED CONTEXT](https://velog.io/@qkrqudcks7/ddd-start-9.-%EB%8F%84%EB%A9%94%EC%9D%B8-%EB%AA%A8%EB%8D%B8%EA%B3%BC-BOUNDED-CONTEXT)

[10. 이벤트](https://velog.io/@qkrqudcks7/ddd-start-10.-%EC%9D%B4%EB%B2%A4%ED%8A%B8)

[11. CQRS](https://velog.io/@qkrqudcks7/ddd-start-11.-CQRS)


## MSA에 대한 강의를 듣고 실제로 코드를 쳐보며 적용한다.
- MSA가 어떻게 동작하는지 이해한다 → MSA를 이해하고 적용한다.
- 강의와 책을 통해 MSA에 대한 이해와 구현 방법을 공부하고 적용한다.
- spring cloud란 무엇인지 파악한다
- api gateway가 무엇인지 파악한다.
- 분산된 서비스끼리 어떻게 통신 하는지 파악한다.
- message broker가 무엇인지 파악한다.
    - [x] 강의 (완강) : Spring Cloud로 개발하는 마이크로서비스 애플리케이션(MSA)

![image](https://user-images.githubusercontent.com/66015002/155541554-21c3aaa8-cc8a-4b9a-9ae7-a9d4e7fcb96e.png)


## 아키텍처 설계 과정
https://github.com/stove-smooth/sgs-smooth/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98#%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98

## 결과물
![all](https://user-images.githubusercontent.com/66015002/154006339-06a3c1a7-c840-445c-a616-eb1345468f2e.png)