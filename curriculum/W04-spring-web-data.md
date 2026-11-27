# W04 · Spring Web·데이터 접근 기초

- 분야: `area:spring`

## 필수 개념 (Core)

- [ ] HTTP 메서드·상태코드
- [ ] REST API
- [ ] DTO·유효성 검증
- [ ] 예외 처리
- [ ] JDBC와 ORM 개요
- [ ] JPA·Spring Data JPA의 역할
- [ ] Entity·Repository
- [ ] 트랜잭션의 기본 개념

## 기본 면접 질문

1. DTO와 Entity를 구분하는 이유는?
   - 꼬리: Entity를 그대로 응답하면 어떤 문제가 생기나요?
   - 꼬리: 입력값 검증은 어디에서 하나요?
2. JDBC, JPA, Spring Data JPA는 각각 무엇인가요?
   - 꼬리: ORM을 쓰는 이유와 단점은?
   - 꼬리: Spring Data JPA의 Repository는 무엇을 대신해 주나요?
3. 데이터 저장 작업에 트랜잭션이 필요한 이유는?
   - 꼬리: 중간에 예외가 발생하면 데이터는 어떻게 되어야 하나요?
   - 꼬리: 상황에 따라 어떤 HTTP 상태코드를 반환하나요?

## 산출물

- 실습: W03 API에 간단한 DB 저장·조회 추가

## 확장 (Extra)

- 기본 통합 테스트

> JPA는 기술의 역할과 기본 사용 흐름까지만 다룹니다. 영속성 컨텍스트 심화, N+1, 고급 트랜잭션, AOP 프록시, JVM 튜닝은 공동 커리큘럼 범위 밖입니다.

## 완료 기준

[학습 깊이 4단계](../CONTRIBUTING.md#학습-깊이-기준)를 만족하고 산출물을 남기면 완료입니다.
