# 8주 CS 심화 기술면접 커리큘럼 (2027 상반기 준비)

- 대상: 컴퓨터공학 전공생 5명, 신입 SW 개발/IT 직군 지원(금융 IT·통신사 SW 포함). 네트워크 미수강자도 참여 가능.
- 범위: 컴퓨터구조 1주, 운영체제 2주, DB 2주, 네트워크 2주, 정보보안 1주. Java/Spring, 코딩테스트용 자료구조·알고리즘, 소프트웨어공학은 별도 개인 학습.
- 운영: Core는 전원, Extra는 5인 1개씩(서로 발표만 듣고 끝내지 않도록 나머지는 질문/리뷰). 주간 모의면접과 PR 리뷰 유지.
- **기존 20주 Wxx 문서들은 이전 버전 참고용이며 현재 주차 기준이 아니다. 아래 CS-Wxx 문서를 주차별 상세 학습 기준으로 사용한다. 이 문서는 공통 목차·운영 기준이며, 상세 내용은 개별 파일에서 관리한다.**

| 주차 | 주제 | 산출물 |
|---|---|---|
| <a id="w01"></a>[W01](CS-W01-architecture.md) | 컴퓨터구조 — CPU·메모리·데이터 표현 | 명령어·메모리 흐름 그림 1개, 성능 또는 정밀도 비교표 1개. |
| <a id="w02"></a>[W02](CS-W02-os-process-concurrency.md) | 운영체제 I — 프로세스·스레드·동시성 | 과제 분석 1쪽, 상태 또는 동기화 흐름도, 조건 변경 전후 근거. |
| <a id="w03"></a>[W03](CS-W03-os-memory-io.md) | 운영체제 II — 가상 메모리·파일·I/O | 주소 변환 또는 I/O 흐름도, 테스트 조건과 결과/가설 기록. |
| <a id="w04"></a>[W04](CS-W04-database-storage-query.md) | 데이터베이스 I — 모델링·저장 구조·쿼리 성능 | ERD 일부(개인정보 없는 형태), 대표 쿼리·인덱스 비교 근거. |
| <a id="w05"></a>[W05](CS-W05-database-transaction-recovery.md) | 데이터베이스 II — 트랜잭션·동시성·복구 | 두 세션 순서도, 예상·실제 결과, 개선 및 장애/재시도 대응 1개. |
| <a id="w06"></a>[W06](CS-W06-network-transport.md) | 네트워크 I — 계층·IP·TCP/UDP | 계층별 전달 그림 1개, TCP 연결/재전송 사례 1개. |
| <a id="w07"></a>[W07](CS-W07-network-web-infra.md) | 네트워크 II — HTTP·웹 통신·서비스 인프라 | 요청 시퀀스 그림 및 병목 후보/검증 방법. |
| <a id="w08"></a>[W08](CS-W08-security.md) | 정보보안 — 암호·인증·웹 보안 및 종합면접 | 위협-대응 비교표 + 8주 공통 취약 질문 목록(종합면접). |

## 네트워크 미수강자 브릿지 (필요한 사람만)

- W04–W05 중 각 20–30분: [한양대 이석복 컴퓨터네트워크 개요](https://www.kocw.net/home/search/kemView.do?kemId=1169634)의 기본 계층·주소·전송 부분, [WeareSoft Network](https://github.com/WeareSoft/tech-interview#2-network)의 OSI/TCP·UDP/DNS 항목 먼저 읽기. W04: IP/MAC/port, 계층/캡슐화; W05: TCP/UDP, DNS, HTTP 요청. 어려운 서브넷 계산·RFC 세부는 W06 Extra로 미룬다.
- W06 Core는 미수강자도 이해할 수 있는 용어부터 진행하고, 모임 때 2:3 혹은 3:2로 섞어 개념도를 설명한다. 이미 배운 인원에게 보충 설명을 부탁하되 전체 Core 기준은 동일하다.
- 브릿지는 DB 주차의 본과제보다 우선하지 않으며, DNS/HTTP 기초를 모르는 사람만 수행한다.

## 학습·면접 기준

- 5명 전원이 Core를 정의/원리/비교/응용 순으로 설명. Extra는 개인 선택 주제 하나씩 검증한다. 기본 복습 40%, 심화 30%, 과제 분석 15%, 면접 15%는 개인 학습 비중 가이드(고정 아님).
- W02–03과 W04–05는 실제 학교 대형 과제 1개씩을 2주에 걸쳐 분석. W06–07 네트워크 과제는 수강 여부에 따라 팀 분석/대체 실습. 과제를 전부 다시 구현하지 않는다.
- 과제 분석: 요구사항 → 설계/코드 → CS 원리 → 한계·실패 조건 → 작은 검증 → 개선 제안 → 면접 답변. 실행 불가 시 추적 결과와 가설을 구분. 원문 강의 자료, 민감정보, 회사 내부 코드, 비공개 팀 과제 코드의 무단 업로드 금지.
- 모임 90분: 지난주 질문 10분, PR/기본 점검 10분, 2–3인 모의면접 35분, 전체 과제 분석/심화 토론 25분, 피드백 10분. 5명 모두 면접관·지원자 역할, 다음 주 오답 재출제. W08은 마지막 모의면접 일부를 누적 문제에 배정.
- 1회차 전에 5명 각자 수강 과목, 강의 노트 및 과제 이름/주요 요구사항/관련 개념(공유 가능한 범위만)을 Weekly Issue에 취합. 정확한 과제명·구현물은 아직 확인되지 않았으므로 예시는 대체 소재이다.

## 출처와 질문 선정 원칙

1. [WeareSoft/tech-interview](https://github.com/WeareSoft/tech-interview): **대표 면접 질문 선정 기준**. Network/Operating System/Database/Security/ETC 목차를 사용. 원문 답을 복제하지 않고 질문 의도를 재구성.
2. [gyoogle/tech-interview-for-developer](https://github.com/gyoogle/tech-interview-for-developer): 기본 개념 체크리스트 및 [Interview List](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md)에서 보완 질문 선별. 두 레포는 교육용 질문집이며 실제 회사·연도별 기출로 표시하지 않는다. 최신 프로토콜/DBMS별 동작 등은 공식문서로 교차 확인.
3. 산업 우선순위 근거: [코스콤 공식 2024 상 채용](https://m.koscom.co.kr/mobile/bbs/B0000001/view.do?menuNo=400011&nttId=29735) 전공시험/코딩/SQL 및 PT, [2024 하 필기 후기](https://community.linkareer.com/pass-review/3927333), [새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/), [토스뱅크 주니어 인터뷰](https://toss.im/tossfeed/article/tossbank-jobs-juniordeveloper), [SKT 2026 SW개발 공고](https://www.saramin.co.kr/zf_user/jobs/view?rec_idx=54832945), [KT 직군별 면접 후기 분석](https://www.jobplanet.co.kr/contents/news-8545). 구체 질문 공개 여부와 신입/직무/전형을 구분하며 2027의 확정 출제나 빈도를 의미하지 않는다.

검토일: 2026-12-23.
