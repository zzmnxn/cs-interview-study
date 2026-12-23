# W05. 데이터베이스 II — 트랜잭션·동시성·복구

[전체 커리큘럼](CS-8-WEEKS.md)

동시 요청과 실패 상황에서도 거래의 정합성을 유지할 방법을 설명한다.

## 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| 트랜잭션 | 트랜잭션 경계·Commit/Rollback·ACID |
| 격리 수준 | Read Uncommitted/Committed, Repeatable Read, Serializable |
| 이상 현상 | Dirty Read, Non-repeatable Read, Phantom Read, Lost Update |
| 동시성 제어 | 공유·배타 Lock, 범위·잠금 대기, Deadlock, 낙관적/비관적 방식 |
| MVCC | 다중 버전, Snapshot과 읽기 일관성의 개념 |
| 복구 | 로그·Undo/Redo·WAL·Checkpoint, 백업과 복구 |
| 복제 | Replication, 동기/비동기 복제, 장애 전환과 정합성 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

## 심화 개념 (Extra · 선택)

- DBMS별 격리 수준·MVCC 구현 차이(MySQL InnoDB와 PostgreSQL 구별)
- Next-key/Gap lock(해당 DBMS 명시), Write Skew
- 락 대기와 deadlock 진단
- 멱등성 키·고유 제약을 이용한 중복 요청 처리
- RPO/RTO, 장애 상황에서 복제 지연과 복구

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. ACID 및 경계
2. Isolation Level·이상현상
3. Lock·Deadlock·동시성 제어
4. MVCC·Snapshot
5. WAL·복제·중복방지

## 학교 과제 분석

W04 DB 과제에 동시에 수정될 수 있는 데이터를 선정한다(수강신청/예약/재고 등은 대체 예시). 2개의 트랜잭션 실행 순서를 표로 그려 결과를 예측하고 가능하면 로컬 테스트 DB의 두 세션으로 격리 수준·잠금 차이를 확인한다. 원래 프로젝트에 트랜잭션이 없으면 어떤 경계를 추가할지 설명한다.

**산출물:** 두 세션 순서도, 예상·실제 결과, 개선 및 장애/재시도 대응 1개. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **트랜잭션의 의미와 ACID 네 속성을 예로 설명하세요.**
   - 원본 항목: WeareSoft DB – Transaction
   - 꼬리 질문(연습): Commit 완료 후 서비스가 중단되면 데이터에 무슨 일이 생기는가?
2. **격리 수준을 구분하고 각 이상 현상이 나타나는 조건을 설명하세요.**
   - 원본 항목: WeareSoft DB – Isolation Level
   - 꼬리 질문(연습): 격리 수준을 무조건 높이면 좋은가? DBMS 구현별 차이는?
3. **Commit과 Rollback이 수행하는 역할은 무엇인가요?**
   - 원본 항목: gyoogle Interview – DB
   - 꼬리 질문(연습): 두 거래가 동일한 행을 동시에 수정할 때 어떻게 정합성을 유지할까?

### 추가 질문 후보

- Replication의 목적과 동기/비동기 선택 (WeareSoft DB)
- DB 데이터 무결성의 의미 (gyoogle Interview – DB)

## 참고 자료

- [WeareSoft – Database](https://github.com/WeareSoft/tech-interview#4-database)
- [gyoogle – Interview DB](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#데이터베이스)
- [CMU 15-445/645](https://15445.courses.cs.cmu.edu/fall2025/syllabus.html) – Transactions, Concurrency Control, Recovery
- [MySQL 8.4 InnoDB Transaction Isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)

## 취업 전형 참고 (질문집과 구분)

[토스뱅크 주니어 서버 개발자 인터뷰(2023)](https://toss.im/tossfeed/article/tossbank-jobs-juniordeveloper)는 면접에서 DB 질문이 많았다는 경험을 전한다(세부 문항은 미공개). [카카오 면접 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)에는 트랜잭션 질문이 언급된다.
