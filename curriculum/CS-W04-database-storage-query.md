# W04. 데이터베이스 I — 모델링·저장 구조·쿼리 성능

[전체 커리큘럼](CS-8-WEEKS.md)

논리적 데이터 설계부터 DBMS의 물리적 저장·검색 구조와 쿼리 선택 근거를 이해한다.

## 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| DBMS/모델 | 테이블·스키마·관계, PK/FK/후보키, 무결성과 제약 |
| 정규화 | 함수적 종속성, 이상 현상, 1NF~3NF·BCNF, 반정규화 목적 |
| SQL | JOIN 유형, GROUP BY, subquery, NULL 처리 의미(코테 풀이 제외) |
| 저장 구조 | page·buffer pool·디스크 I/O의 기본 관계 |
| 인덱스 | B-Tree/B+Tree 기본 구조, 탐색·범위 검색, 쓰기 비용 |
| 쿼리 처리 | 파싱·최적화·실행, Full Scan/Index Scan, EXPLAIN |
| DB 선택 | RDBMS/NoSQL의 모델과 사용 조건, Redis 캐시 개념 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

## 심화 개념 (Extra · 선택)

- 복합 인덱스 순서·선택도·커버링 인덱스, DBMS별 실행계획
- Nested Loop/Hash/Merge Join
- clustered/nonclustered index(DBMS 구분), 저장 엔진
- 파티셔닝과 샤딩의 차이, DB Connection Pool
- Cache Aside, 캐시 불일치와 읽기/쓰기 trade-off

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 관계 모델·정규화
2. JOIN·Optimizer
3. 인덱스·B+Tree
4. 저장 구조·Buffer Pool
5. RDB/NoSQL·파티셔닝·캐시

## 학교 과제 분석

학교 DB 대형 과제의 ERD·SQL·보고서를 가져와 주요 엔티티 관계와 제약조건을 검토한다. 논리 설계의 장단점과 실제 자주 쓰이는 조회 1개를 선정하고 인덱스 전후 EXPLAIN(실제 사용 DBMS·버전 명시) 또는 실행계획 가설을 비교한다. W05에서는 동일 과제의 동시 요청·정합성으로 확장.

**산출물:** ERD 일부(개인정보 없는 형태), 대표 쿼리·인덱스 비교 근거. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **정규화가 필요한 이유와 반정규화를 선택하는 경우는 무엇인가요?**
   - 원본 항목: WeareSoft DB, gyoogle Interview – DB
   - 꼬리 질문(연습): 중복 데이터가 생길 때 이상 현상은 어떻게 나타나는가?
2. **인덱스는 조회를 어떻게 빠르게 하며 항상 유용한가요?**
   - 원본 항목: WeareSoft DB, gyoogle Interview – DB
   - 꼬리 질문(연습): B+Tree와 해시 인덱스의 범위 검색을 비교한다면?
3. **Optimizer가 하는 일과 JOIN 계획이 달라지는 이유를 설명하세요.**
   - 원본 항목: WeareSoft DB – Optimizer/Join
   - 꼬리 질문(연습): 복합 인덱스 컬럼 순서·선택도가 계획에 어떤 영향을 주는가?

### 추가 질문 후보

- DBMS와 RDBMS·NoSQL 비교 (양쪽 레포 DB)
- 파티셔닝과 샤딩 비교 (WeareSoft DB)
- DB Connection Pool의 목적 (WeareSoft DB)

## 참고 자료

- [WeareSoft – Database](https://github.com/WeareSoft/tech-interview#4-database)
- [gyoogle – Interview DB](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#데이터베이스)
- [CMU 15-445/645](https://15445.courses.cs.cmu.edu/fall2025/syllabus.html) – Storage, Indexes, Query Execution, Optimization
- [MySQL 8.4 매뉴얼](https://dev.mysql.com/doc/refman/8.4/en/) – Indexes/EXPLAIN(실제 DBMS·버전 맞춰 사용)

## 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 실무면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)는 인덱스 구현 구조, B/B+Tree, 큰 테이블 검색 효율에 대한 질의를 기술한다. WeareSoft의 인덱스 질문 우선순위를 높인 근거로 사용한다.
