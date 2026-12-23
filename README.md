# CS 심화 기술면접 스터디

컴퓨터공학 전공생 5명이 8주 동안 CS 기본 지식을 복습하고, 대학 과제·프로젝트를 근거로 동작 원리와 기술 선택을 심화 분석하는 취업 준비 스터디입니다. 금융 IT·통신사 SW를 포함한 신입 소프트웨어 직무 전반의 면접을 대비합니다.

- Java/Spring, 자료구조·알고리즘 코딩테스트 준비, 소프트웨어공학은 개인 학습으로 분리합니다.
- 전원이 필수(Core) 개념을 학습하고, 5명은 심화(Extra) 주제를 하나씩 분담합니다.
- 대표 질문은 [WeareSoft/tech-interview](https://github.com/WeareSoft/tech-interview)와 [gyoogle](https://github.com/gyoogle/tech-interview-for-developer)에서 선별·재구성하며 기업 기출과 혼동하지 않습니다.

## 8주 로드맵

| 주차 | 주제 | 과제/면접 방향 |
|---|---|---|
| [W01](curriculum/CS-W01-architecture.md) | 컴퓨터구조 — CPU·메모리·데이터 표현 | 명령어·메모리 흐름 그림 1개, 성능 또는 정밀도 비교표 1개. |
| [W02](curriculum/CS-W02-os-process-concurrency.md) | 운영체제 I — 프로세스·스레드·동시성 | 과제 분석 1쪽, 상태 또는 동기화 흐름도, 조건 변경 전후 근거. |
| [W03](curriculum/CS-W03-os-memory-io.md) | 운영체제 II — 가상 메모리·파일·I/O | 주소 변환 또는 I/O 흐름도, 테스트 조건과 결과/가설 기록. |
| [W04](curriculum/CS-W04-database-storage-query.md) | 데이터베이스 I — 모델링·저장 구조·쿼리 성능 | ERD 일부(개인정보 없는 형태), 대표 쿼리·인덱스 비교 근거. |
| [W05](curriculum/CS-W05-database-transaction-recovery.md) | 데이터베이스 II — 트랜잭션·동시성·복구 | 두 세션 순서도, 예상·실제 결과, 개선 및 장애/재시도 대응 1개. |
| [W06](curriculum/CS-W06-network-transport.md) | 네트워크 I — 계층·IP·TCP/UDP | 계층별 전달 그림 1개, TCP 연결/재전송 사례 1개. |
| [W07](curriculum/CS-W07-network-web-infra.md) | 네트워크 II — HTTP·웹 통신·서비스 인프라 | 요청 시퀀스 그림 및 병목 후보/검증 방법. |
| [W08](curriculum/CS-W08-security.md) | 정보보안 — 암호·인증·웹 보안 및 종합면접 | 위협-대응 비교표 + 8주 공통 취약 질문 목록(종합면접). |

**[전체 커리큘럼·네트워크 미수강자 브릿지·출처](curriculum/CS-8-WEEKS.md)**

OS/DB 대형 학교 과제는 각각 2주 연속 분석합니다. 네트워크는 미수강자를 고려해 W06–07로 배치하고 W04–05 중 선택적 기본 개념 브릿지를 제공합니다. 마지막 W08은 정보보안과 누적 종합 모의면접입니다.

## 주간 운영

```mermaid
flowchart LR
  A[Weekly Issue] --> B[공통 Core 복습 + 개인 Extra]
  B --> C[과제 분석 시나리오·노트 PR]
  C --> D[PR 리뷰 및 질문]
  D --> E[90분 모의면접·토론]
  E --> F[오류 수정·병합]
  E -.-> G[Question Issue / 재출제]
```

- 각 주차별 Markdown 문서에서 필수·심화 범위와 대표 질문·자료를 확인합니다.
- 기존 [CONTRIBUTING.md](CONTRIBUTING.md)의 주간 진행, PR 리뷰, Question Issue, 90분 모의면접 규칙을 유지합니다. 5명 기준 역할과 과제 분석 방법은 새 [커리큘럼 개요](curriculum/CS-8-WEEKS.md)를 따릅니다.
- 채용 전형·코딩테스트·면접이 생기면 스터디보다 우선합니다.

## 폴더 구조

| 경로 | 용도 |
|---|---|
| `curriculum/CS-Wxx-*.md` | 현행 8주 주차별 학습 기준 |
| [curriculum/CS-8-WEEKS.md](curriculum/CS-8-WEEKS.md) | 개요, 브릿지, 선정 기준·출처 |
| `curriculum/Wxx-*.md` | 기존 20주 커리큘럼(이전 버전 참고용, 현행 범위 아님) |
| `notes/{github-id}/Wxx.md` | 개인별 학습 기록 ([템플릿](notes/TEMPLATE.md)) |
| `practice/{github-id}/` | 허용된 소규모 검증/실습 |
| [RESOURCES.md](RESOURCES.md) | 기존 공통 참고 자료(현행 주차별 링크는 새 문서 우선) |

일정 및 질문은 Issues, 제출·리뷰는 PR, 진도는 Milestones로 관리합니다. 학교 과제는 공개 가능한 요약·자신의 코드만 사용하며 비공개 코드나 개인정보를 올리지 않습니다.
