# 8주 CS 심화 기술면접 커리큘럼 (2027 상반기 준비)

- 대상: 컴퓨터공학 전공생 5명, 신입 SW 개발/IT 직군 지원(금융 IT·통신사 SW 포함). 네트워크 미수강자도 참여 가능.
- 범위: 컴퓨터구조 1주, 운영체제 2주, DB 2주, 네트워크 2주, 정보보안 1주. Java/Spring, 코딩테스트용 자료구조·알고리즘, 소프트웨어공학은 별도 개인 학습.
- 운영: Core는 전원, Extra는 5인 1개씩(서로 발표만 듣고 끝내지 않도록 나머지는 질문/리뷰). 주간 모의면접과 PR 리뷰 유지.
- **기존 20주 Wxx 문서들은 이전 버전 참고용이며 현재 주차 기준이 아니다. 이 문서의 W01~W08만 사용한다.**

| 주차 | 주제 | 산출물 |
|---|---|---|
| [W01](#w01) | 컴퓨터구조 — CPU·메모리·데이터 표현 | 명령어·메모리 흐름 그림 1개, 성능 또는 정밀도 비교표 1개. |
| [W02](#w02) | 운영체제 I — 프로세스·스레드·동시성 | 과제 분석 1쪽, 상태 또는 동기화 흐름도, 조건 변경 전후 근거. |
| [W03](#w03) | 운영체제 II — 가상 메모리·파일·I/O | 주소 변환 또는 I/O 흐름도, 테스트 조건과 결과/가설 기록. |
| [W04](#w04) | 데이터베이스 I — 모델링·저장 구조·쿼리 성능 | ERD 일부(개인정보 없는 형태), 대표 쿼리·인덱스 비교 근거. |
| [W05](#w05) | 데이터베이스 II — 트랜잭션·동시성·복구 | 두 세션 순서도, 예상·실제 결과, 개선 및 장애/재시도 대응 1개. |
| [W06](#w06) | 네트워크 I — 계층·IP·TCP/UDP | 계층별 전달 그림 1개, TCP 연결/재전송 사례 1개. |
| [W07](#w07) | 네트워크 II — HTTP·웹 통신·서비스 인프라 | 요청 시퀀스 그림 및 병목 후보/검증 방법. |
| [W08](#w08) | 정보보안 — 암호·인증·웹 보안 및 종합면접 | 위협-대응 비교표 + 8주 공통 취약 질문 목록(종합면접). |

## 네트워크 미수강자 브릿지 (필요한 사람만)

- W04~W05 중 각 20~30분: [한양대 이석복 컴퓨터네트워크 개요](https://www.kocw.net/home/search/kemView.do?kemId=1169634)의 기본 계층·주소·전송 부분, [WeareSoft Network](https://github.com/WeareSoft/tech-interview#2-network)의 OSI/TCP·UDP/DNS 항목 먼저 읽기. W04: IP/MAC/port, 계층/캡슐화; W05: TCP/UDP, DNS, HTTP 요청. 어려운 서브넷 계산·RFC 세부는 W06 Extra로 미룬다.
- W06 Core는 미수강자도 이해할 수 있는 용어부터 진행하고, 모임 때 2:3 혹은 3:2로 섞어 개념도를 설명한다. 이미 배운 인원에게 보충 설명을 부탁하되 전체 Core 기준은 동일하다.
- 브릿지는 DB 주차의 본과제보다 우선하지 않으며, DNS/HTTP 기초를 모르는 사람만 수행한다.

## 학습·면접 기준

- 5명 전원이 Core를 정의/원리/비교/응용 순으로 설명. Extra는 개인 선택 주제 하나씩 검증한다. 기본 복습 40%, 심화 30%, 과제 분석 15%, 면접 15%는 개인 학습 비중 가이드(고정 아님).
- W02~03과 W04~05는 실제 학교 대형 과제 1개씩을 2주에 걸쳐 분석. W06~07 네트워크 과제는 수강 여부에 따라 팀 분석/대체 실습. 과제를 전부 다시 구현하지 않는다.
- 과제 분석: 요구사항 → 설계/코드 → CS 원리 → 한계·실패 조건 → 작은 검증 → 개선 제안 → 면접 답변. 실행 불가 시 추적 결과와 가설을 구분. 원문 강의 자료, 민감정보, 회사 내부 코드, 비공개 팀 과제 코드의 무단 업로드 금지.
- 모임 90분: 지난주 질문 10분, PR/기본 점검 10분, 2~3인 모의면접 35분, 전체 과제 분석/심화 토론 25분, 피드백 10분. 5명 모두 면접관·지원자 역할, 다음 주 오답 재출제. W08은 마지막 모의면접 일부를 누적 문제에 배정.
- 1회차 전에 5명 각자 수강 과목, 강의 노트 및 과제 이름/주요 요구사항/관련 개념(공유 가능한 범위만)을 Weekly Issue에 취합. 정확한 과제명·구현물은 아직 확인되지 않았으므로 예시는 대체 소재이다.

## 출처와 질문 선정 원칙

1. [WeareSoft/tech-interview](https://github.com/WeareSoft/tech-interview): **대표 면접 질문 선정 기준**. Network/Operating System/Database/Security/ETC 목차를 사용. 원문 답을 복제하지 않고 질문 의도를 재구성.
2. [gyoogle/tech-interview-for-developer](https://github.com/gyoogle/tech-interview-for-developer): 기본 개념 체크리스트 및 [Interview List](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md)에서 보완 질문 선별. 두 레포는 교육용 질문집이며 실제 회사·연도별 기출로 표시하지 않는다. 최신 프로토콜/DBMS별 동작 등은 공식문서로 교차 확인.
3. 산업 우선순위 근거: [코스콤 공식 2024 상 채용](https://m.koscom.co.kr/mobile/bbs/B0000001/view.do?menuNo=400011&nttId=29735) 전공시험/코딩/SQL 및 PT, [2024 하 필기 후기](https://community.linkareer.com/pass-review/3927333), [새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/), [토스뱅크 주니어 인터뷰](https://toss.im/tossfeed/article/tossbank-jobs-juniordeveloper), [SKT 2026 SW개발 공고](https://www.saramin.co.kr/zf_user/jobs/view?rec_idx=54832945), [KT 직군별 면접 후기 분석](https://www.jobplanet.co.kr/contents/news-8545). 구체 질문 공개 여부와 신입/직무/전형을 구분하며 2027의 확정 출제나 빈도를 의미하지 않는다.

검토일: 2026-12-23.


---

<a id="w01"></a>

## W01. 컴퓨터구조 — CPU·메모리·데이터 표현

코드가 하드웨어에서 처리되는 흐름을 설명하고 성능과 정확성의 제약을 판단한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| 컴퓨터 구성 | CPU·ALU·제어장치·레지스터·메모리·버스의 역할 |
| 명령어 | fetch/decode/execute, PC, 명령어·데이터 표현 |
| 메모리 계층 | 레지스터·L1/L2/L3·RAM·보조기억장치, 지연시간과 용량 |
| 캐시 | hit/miss, 시간·공간 지역성, cache line |
| 숫자 표현 | 2진수·2의 보수·정수 범위, 고정소수점·부동소수점과 오차 |
| 하드웨어 제어 | 인터럽트, 폴링, DMA의 목적 |
| CPU 병렬성 | 코어·스레드·32/64비트의 의미 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- ISA/RISC/CISC와 파이프라이닝 해저드
- 캐시 직접/완전/집합 연관 사상, write-through/write-back
- 캐시 일관성 및 false sharing
- IEEE 754 반올림·오버플로, 금융 금액 표현의 정확성(정수 단위/decimal)
- SIMD·SMT의 성능 제약

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. CPU/명령어·파이프라인
2. 캐시 지역성과 접근 성능
3. 메모리 계층 및 캐시 정책
4. 수의 표현과 금액 정밀도
5. 인터럽트·DMA·멀티코어

### 학교 과제 분석

컴퓨터구조 과제나 코드가 있으면 하나를 가져와 메모리 접근 순서 또는 명령어 실행 흐름을 분석한다. 자료가 없으면 동일한 2차원 배열 연산의 행 우선/열 우선 접근을 비교(언어·배열 배치·측정 환경 기록). 금융 금액 표현은 단순 예시로 비교한다.

**산출물:** 명령어·메모리 흐름 그림 1개, 성능 또는 정밀도 비교표 1개. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **CPU 캐시가 왜 필요한지, 지역성이 어떻게 성능으로 연결되는지 설명하세요.**
   - 원본 항목: WeareSoft OS – 캐시의 지역성, gyoogle Architecture – 캐시
   - 꼬리 질문(연습): 배열 접근 순서만 변경했는데 성능이 달라질 수 있는 이유는?
2. **32비트와 64비트 CPU를 구별하는 기준은 무엇인가요?**
   - 원본 항목: WeareSoft ETC – CPU 비트수
   - 꼬리 질문(연습): 주소 공간·레지스터 폭과 실제 성능은 항상 비례하는가?
3. **메모리 계층의 순서와 계층별 역할을 말해보세요.**
   - 원본 항목: gyoogle Interview – 운영체제: 메모리 계층
   - 꼬리 질문(연습): 캐시를 무한히 크게 만들 수 없는 이유는?

#### 추가 질문 후보

- 수의 표현에 따른 오차 발생 원리는? (gyoogle Architecture – 고정/부동소수점)
- CPU는 명령을 어떤 순서로 처리하는가? (gyoogle Architecture – CPU 동작)

### 참고 자료

- [gyoogle Computer Science – Architecture](https://github.com/gyoogle/tech-interview-for-developer#computer-science)
- [WeareSoft – Operating System / ETC](https://github.com/WeareSoft/tech-interview)
- [한빛미디어 컴퓨터 공학 기초 강의: 컴퓨터 구조의 큰 그림](https://www.youtube.com/watch?v=Oga3_Rl1kxQ)

### 취업 전형 참고 (질문집과 구분)

[인천대 취업성공 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)의 카카오 면접 사례에 인터럽트 관련 질문이 언급된다. 캐시·CPU 비트수 등 세부 기업 기출로 단정하지 않는다.


---

<a id="w02"></a>

## W02. 운영체제 I — 프로세스·스레드·동시성

운영체제가 실행 단위와 CPU를 관리하는 방법, 공유 자원 문제가 발생·해결되는 과정을 설명한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| OS와 커널 | 사용자/커널 모드, 시스템 콜, 인터럽트, 프로세스 상태와 PCB |
| 프로세스/스레드 | 자원 공유 범위, 멀티프로세스·멀티스레드, 동시/병렬 실행 |
| 스케줄링 | 선점/비선점, FCFS·SJF·RR·우선순위, 응답/대기/반환 시간 |
| Context Switching | 문맥 저장·복원과 비용 |
| 동기화 | Race Condition, 임계 영역, thread-safe, Mutex/Semaphore |
| 교착상태 | 4조건, 예방·회피·탐지 및 복구, starvation과 구분 |
| IPC | 파이프·메시지 큐·공유 메모리의 차이 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- fork/exec/wait, 프로세스 생명주기
- 사용자 수준/커널 수준 스레드 및 스케줄링
- 원자 연산, CAS, spinlock, 메모리 가시성
- 스케줄링 시뮬레이션에서 조건 변경(quantum/도착 시간)
- 락 경합, 데드락 순서 제어, Producer-Consumer

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 프로세스/스레드/시스템 콜
2. 스케줄링·문맥 교환
3. Race Condition·원자성
4. Mutex/Semaphore/교착상태
5. IPC와 병렬 실행

### 학교 과제 분석

운영체제 대형 과제의 실제 요구사항·보고서·코드 구조를 확인한다. 실행/스케줄링/동기화에 해당하는 모듈 1개를 선택하고 실제 동작을 추적한다. 기존 테스트 중 한 조건을 변경하여 결과를 비교(실행 불가하면 소스 추적과 가설 명시). 과제 종류가 다르면 스레드 또는 스케줄러 예제로 대체한다. W03에서 같은 과제의 자원 관리 부분을 이어 분석할 수 있다.

**산출물:** 과제 분석 1쪽, 상태 또는 동기화 흐름도, 조건 변경 전후 근거. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **프로세스와 스레드는 어떤 자원을 공유하거나 독립적으로 사용하는가?**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 왜 멀티스레드를 선택하는가? Context Switching 비용은?
2. **Mutex와 Semaphore의 차이와 활용 상황을 설명하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 공유 변수 증가에서 Race Condition이 발생하는 이유는?
3. **교착상태가 성립하기 위한 조건과 해결 방법을 설명하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 락 획득 순서를 통일하면 어떤 조건을 제거할 수 있는가?

#### 추가 질문 후보

- 스케줄러와 Context Switching의 역할 (WeareSoft OS)
- 사용자/커널 수준 스레드 비교 (WeareSoft OS)
- 동기/비동기와 thread-safe (WeareSoft OS)
- 시스템 콜과 일반 함수 호출의 차이 (gyoogle Interview – OS)

### 참고 자료

- [WeareSoft – Operating System](https://github.com/WeareSoft/tech-interview#3-operating-system)
- [gyoogle – Interview OS](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#운영체제)
- [반효경 운영체제 KOCW](https://www.kocw.or.kr/home/m/search/kemView.do?kemId=1226304) – Process, CPU Scheduling, Synchronization
- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) – Virtualization/Concurrency

### 취업 전형 참고 (질문집과 구분)

[코스콤 2024 하반기 IT 필기 후기](https://community.linkareer.com/pass-review/3927333)는 OS 전공 범위를 언급한다(면접 기출 아님). [카카오 면접 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)는 운영체제 모드·인터럽트 관련 질문을 회고한다.


---

<a id="w03"></a>

## W03. 운영체제 II — 가상 메모리·파일·I/O

주소 변환부터 페이지 폴트, 파일 접근과 I/O 처리까지 자원 관리 과정을 설명한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| 주소 공간 | 코드/데이터/힙/스택, 가상·물리 주소, MMU |
| 메모리 관리 | 연속 할당, First/Best/Next Fit, 내부/외부 단편화 |
| 페이징 | 페이지·프레임·Page Table, 세그먼테이션 비교 |
| 가상 메모리 | TLB, Demand Paging, Page Fault, Swapping |
| 교체 정책 | FIFO/LRU/OPT, 과도한 페이지 폴트와 Thrashing |
| 파일/저장장치 | 파일 디스크립터, 디렉토리, inode의 역할, HDD/SSD 차이 |
| I/O | Blocking/Non-blocking, 동기/비동기를 별개 축으로 이해 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- 다단계 페이지 테이블, Copy-on-Write, page fault 처리 단계
- Working Set, Clock 교체와 Belady anomaly
- 파일 시스템 캐시, journaling, fsync 개념
- select/poll/epoll과 이벤트 기반 I/O
- 메모리 부족·I/O 대기로 인한 서버 병목 관측

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 가상 주소와 TLB
2. 페이지 교체·Thrashing
3. 메모리 할당과 단편화
4. 파일 시스템·디스크
5. Blocking/Non-blocking·I/O 다중화

### 학교 과제 분석

W02 운영체제 과제 중 메모리/파일/I/O 모듈을 선택한다. 페이지 참조열·프레임 수·입출력 조건 등의 하나를 바꿔 기존 알고리즘을 검증한다. 해당 모듈이 없다면 페이지 교체 시뮬레이션이나 파일 I/O 측정으로 대체한다. 실제 과제명을 확인하기 전 특정 OS 프로젝트를 했다고 가정하지 않는다.

**산출물:** 주소 변환 또는 I/O 흐름도, 테스트 조건과 결과/가설 기록. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **가상 메모리와 페이징을 설명하고 세그먼테이션과 비교하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): TLB miss와 page fault는 무엇이 다른가?
2. **메모리 내부/외부 단편화가 각각 언제 발생하며 어떻게 완화하는가?**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 페이지 크기를 변경하면 어떤 trade-off가 생기는가?
3. **동기/비동기와 Blocking/Non-blocking은 어떻게 구별하는가?**
   - 원본 항목: WeareSoft OS/ETC, gyoogle Network – I/O
   - 꼬리 질문(연습): 많은 연결을 처리하는 서버에서는 왜 I/O 다중화가 유용한가?

#### 추가 질문 후보

- Swapping 개념과 가상 메모리 (WeareSoft OS)
- FIFO/LRU/OPT의 교체 과정과 페이지 폴트 (gyoogle Interview – OS)
- 메모리 할당 전략 비교 (gyoogle Interview – OS)

### 참고 자료

- [WeareSoft – OS/ETC](https://github.com/WeareSoft/tech-interview)
- [gyoogle – Interview OS](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#운영체제)
- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) – Address Spaces, Paging, Swapping, File Systems, I/O
- [반효경 운영체제 KOCW](https://www.kocw.or.kr/home/m/search/kemView.do?kemId=1226304)

### 취업 전형 참고 (질문집과 구분)

[인천대 취업성공 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)에는 카카오 페이지 폴트, 삼성전자 페이징·스래싱·디스크 관련 면접 질문이 회고된다(해당 지원자의 사례이며 금융·통신사 기출로 일반화 금지).


---

<a id="w04"></a>

## W04. 데이터베이스 I — 모델링·저장 구조·쿼리 성능

논리적 데이터 설계부터 DBMS의 물리적 저장·검색 구조와 쿼리 선택 근거를 이해한다.

### 필수 개념 (Core · 전원)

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

### 심화 개념 (Extra · 선택)

- 복합 인덱스 순서·선택도·커버링 인덱스, DBMS별 실행계획
- Nested Loop/Hash/Merge Join
- clustered/nonclustered index(DBMS 구분), 저장 엔진
- 파티셔닝과 샤딩의 차이, DB Connection Pool
- Cache Aside, 캐시 불일치와 읽기/쓰기 trade-off

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 관계 모델·정규화
2. JOIN·Optimizer
3. 인덱스·B+Tree
4. 저장 구조·Buffer Pool
5. RDB/NoSQL·파티셔닝·캐시

### 학교 과제 분석

학교 DB 대형 과제의 ERD·SQL·보고서를 가져와 주요 엔티티 관계와 제약조건을 검토한다. 논리 설계의 장단점과 실제 자주 쓰이는 조회 1개를 선정하고 인덱스 전후 EXPLAIN(실제 사용 DBMS·버전 명시) 또는 실행계획 가설을 비교한다. W05에서는 동일 과제의 동시 요청·정합성으로 확장.

**산출물:** ERD 일부(개인정보 없는 형태), 대표 쿼리·인덱스 비교 근거. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **정규화가 필요한 이유와 반정규화를 선택하는 경우는 무엇인가요?**
   - 원본 항목: WeareSoft DB, gyoogle Interview – DB
   - 꼬리 질문(연습): 중복 데이터가 생길 때 이상 현상은 어떻게 나타나는가?
2. **인덱스는 조회를 어떻게 빠르게 하며 항상 유용한가요?**
   - 원본 항목: WeareSoft DB, gyoogle Interview – DB
   - 꼬리 질문(연습): B+Tree와 해시 인덱스의 범위 검색을 비교한다면?
3. **Optimizer가 하는 일과 JOIN 계획이 달라지는 이유를 설명하세요.**
   - 원본 항목: WeareSoft DB – Optimizer/Join
   - 꼬리 질문(연습): 복합 인덱스 컬럼 순서·선택도가 계획에 어떤 영향을 주는가?

#### 추가 질문 후보

- DBMS와 RDBMS·NoSQL 비교 (양쪽 레포 DB)
- 파티셔닝과 샤딩 비교 (WeareSoft DB)
- DB Connection Pool의 목적 (WeareSoft DB)

### 참고 자료

- [WeareSoft – Database](https://github.com/WeareSoft/tech-interview#4-database)
- [gyoogle – Interview DB](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#데이터베이스)
- [CMU 15-445/645](https://15445.courses.cs.cmu.edu/fall2025/syllabus.html) – Storage, Indexes, Query Execution, Optimization
- [MySQL 8.4 매뉴얼](https://dev.mysql.com/doc/refman/8.4/en/) – Indexes/EXPLAIN(실제 DBMS·버전 맞춰 사용)

### 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 실무면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)는 인덱스 구현 구조, B/B+Tree, 큰 테이블 검색 효율에 대한 질의를 기술한다. WeareSoft의 인덱스 질문 우선순위를 높인 근거로 사용한다.


---

<a id="w05"></a>

## W05. 데이터베이스 II — 트랜잭션·동시성·복구

동시 요청과 실패 상황에서도 거래의 정합성을 유지할 방법을 설명한다.

### 필수 개념 (Core · 전원)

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

### 심화 개념 (Extra · 선택)

- DBMS별 격리 수준·MVCC 구현 차이(MySQL InnoDB와 PostgreSQL 구별)
- Next-key/Gap lock(해당 DBMS 명시), Write Skew
- 락 대기와 deadlock 진단
- 멱등성 키·고유 제약을 이용한 중복 요청 처리
- RPO/RTO, 장애 상황에서 복제 지연과 복구

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. ACID 및 경계
2. Isolation Level·이상현상
3. Lock·Deadlock·동시성 제어
4. MVCC·Snapshot
5. WAL·복제·중복방지

### 학교 과제 분석

W04 DB 과제에 동시에 수정될 수 있는 데이터를 선정한다(수강신청/예약/재고 등은 대체 예시). 2개의 트랜잭션 실행 순서를 표로 그려 결과를 예측하고 가능하면 로컬 테스트 DB의 두 세션으로 격리 수준·잠금 차이를 확인한다. 원래 프로젝트에 트랜잭션이 없으면 어떤 경계를 추가할지 설명한다.

**산출물:** 두 세션 순서도, 예상·실제 결과, 개선 및 장애/재시도 대응 1개. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **트랜잭션의 의미와 ACID 네 속성을 예로 설명하세요.**
   - 원본 항목: WeareSoft DB – Transaction
   - 꼬리 질문(연습): Commit 완료 후 서비스가 중단되면 데이터에 무슨 일이 생기는가?
2. **격리 수준을 구분하고 각 이상 현상이 나타나는 조건을 설명하세요.**
   - 원본 항목: WeareSoft DB – Isolation Level
   - 꼬리 질문(연습): 격리 수준을 무조건 높이면 좋은가? DBMS 구현별 차이는?
3. **Commit과 Rollback이 수행하는 역할은 무엇인가요?**
   - 원본 항목: gyoogle Interview – DB
   - 꼬리 질문(연습): 두 거래가 동일한 행을 동시에 수정할 때 어떻게 정합성을 유지할까?

#### 추가 질문 후보

- Replication의 목적과 동기/비동기 선택 (WeareSoft DB)
- DB 데이터 무결성의 의미 (gyoogle Interview – DB)

### 참고 자료

- [WeareSoft – Database](https://github.com/WeareSoft/tech-interview#4-database)
- [gyoogle – Interview DB](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#데이터베이스)
- [CMU 15-445/645](https://15445.courses.cs.cmu.edu/fall2025/syllabus.html) – Transactions, Concurrency Control, Recovery
- [MySQL 8.4 InnoDB Transaction Isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)

### 취업 전형 참고 (질문집과 구분)

[토스뱅크 주니어 서버 개발자 인터뷰(2023)](https://toss.im/tossfeed/article/tossbank-jobs-juniordeveloper)는 면접에서 DB 질문이 많았다는 경험을 전한다(세부 문항은 미공개). [카카오 면접 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)에는 트랜잭션 질문이 언급된다.


---

<a id="w06"></a>

## W06. 네트워크 I — 계층·IP·TCP/UDP

두 호스트 사이에서 데이터가 어떻게 전달되고 신뢰성 있는 연결이 유지되는지 설명한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| 네트워크 기본 | LAN/WAN, client/server, 지연·대역폭·처리량 |
| 계층 | OSI 7계층, TCP/IP, 캡슐화/역캡슐화, frame/packet/segment/datagram |
| 주소/전달 | MAC·IP·port, ARP, DHCP, 라우터·스위치, gateway |
| IP | IPv4/IPv6, 서브넷·CIDR 개념, NAT |
| 전송 | TCP와 UDP의 차이, 헤더와 신뢰성·순서 보장 |
| 연결 | 3-way/4-way handshake, 연결 상태·TIME_WAIT 개념 |
| 전송 제어 | ACK/재전송, 흐름 제어·혼잡 제어, 소켓 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- TCP sequence/ack, 초기 sequence 번호와 종료 순서
- Sliding Window, RTT/RTO, Slow Start/AIMD
- CIDR 계산과 라우팅 테이블, longest prefix match
- 패킷 유실·순서 역전·재전송 분석
- 다중 소켓 연결·네트워크 병목 관측

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 계층과 캡슐화
2. IP·서브넷·라우팅
3. TCP/UDP와 헤더
4. 연결 수립·종료·재전송
5. 흐름/혼잡 제어·소켓

### 학교 과제 분석

수강자는 기존 네트워크 과제(소켓·패킷 분석·라우팅 등 중 실제 자료)를 공유할 수 있다. 미수강자는 수강자와 2~3인 그룹을 만들어 개념도를 함께 작성하고 로컬 통신 또는 제공된 비식별 패킷 예시를 해석한다. 기존 과제가 없더라도 TCP handshake 단계만 비교하면 완료. 과제 코드 공유는 권한 있는 자료만.

**산출물:** 계층별 전달 그림 1개, TCP 연결/재전송 사례 1개. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **OSI와 TCP/IP 계층의 역할을 실제 전송 경로에 맞춰 설명하세요.**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 프레임·패킷·세그먼트는 어느 계층 단위인가?
2. **TCP와 UDP를 어떻게 비교하고 서비스에서 선택할 것인가?**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): TCP의 신뢰성과 UDP 위에 구현한 전송 기능은 어떠한 차이가 있는가?
3. **TCP 연결을 시작하고 종료하는 과정이 왜 서로 다른가요?**
   - 원본 항목: WeareSoft Network – handshake 꼬리 질문, gyoogle Interview – Network
   - 꼬리 질문(연습): FIN 전후 패킷 유실·재전송 상황을 설명할 수 있는가?

#### 추가 질문 후보

- 라우터와 스위치의 역할 차이 (gyoogle Interview – Network)
- 소켓과 포트, TCP/UDP 헤더 (WeareSoft Network)
- 데이터 전송 단위 비교 (WeareSoft Network)

### 참고 자료

- [WeareSoft – Network](https://github.com/WeareSoft/tech-interview#2-network)
- [gyoogle – Interview Network](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#네트워크)
- [한양대 이석복 컴퓨터네트워크(KOCW)](https://www.kocw.net/home/search/kemView.do?kemId=1169634) – 개요·전송 계층·네트워크 계층
- [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293.html)

### 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 실무면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에서 TCP/UDP와 이용 예시를 다룬 질의가 보고됐다. [SKT 2026 SW개발 채용공고](https://www.saramin.co.kr/zf_user/jobs/view?rec_idx=54832945)는 네트워크 기본 이해를 명시한다(공고이지 기출은 아님).


---

<a id="w07"></a>

## W07. 네트워크 II — HTTP·웹 통신·서비스 인프라

URL 입력부터 응답까지 계층을 연결해 설명하고 웹 서비스의 성능·실패 문제를 분석한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| DNS | 도메인 해석, resolver, TTL·캐시 |
| HTTP | request/response·header·method·status code, 상태 비저장 |
| 메서드 | GET/POST, 안전성·멱등성의 기본 |
| HTTP 발전 | HTTP/1.1, 2, 3 차이의 큰 그림 |
| 웹 통신 | Cookie/Session, CORS, REST의 목적, HTTPS의 역할 |
| 인프라 | Forward/Reverse Proxy, L4/L7 Load Balancer, CDN, HTTP Cache |
| 연결 관리 | Timeout, Retry, Connection Pool, WebSocket 개념 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- HTTP/2 multiplexing과 HOL blocking, HTTP/3 QUIC
- Cache-Control, ETag·조건부 요청, CDN 캐시 결정
- Polling/SSE/WebSocket 비교
- L4/L7의 판단 범위와 부하분산·헬스체크
- 멱등 요청·백오프·지연시간/병목 분석

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. DNS와 URL 요청 전체 경로
2. HTTP 메서드/헤더·HTTP 버전
3. 쿠키/세션/CORS/REST
4. 프록시·LB·CDN 캐싱
5. 실시간 통신·타임아웃·재시도

### 학교 과제 분석

기존 네트워크/웹 과제의 한 요청을 선정해 DNS→연결→HTTP→서버→응답을 설명한다. 브라우저 DevTools(Network)로 로컬/공개 예시 요청의 timing·header·status를 읽거나 흐름 그림을 검증한다. 토큰·쿠키 값 및 개인 데이터는 기록하지 않는다. HTTPS/TLS 세부는 W08에서 이어서 다룬다.

**산출물:** 요청 시퀀스 그림 및 병목 후보/검증 방법. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **주소창에 URL을 입력한 뒤 응답이 표시될 때까지의 흐름을 설명하세요.**
   - 원본 항목: WeareSoft ETC – 브라우저 요청, WeareSoft Network – DNS
   - 꼬리 질문(연습): DNS 캐시와 연결 재사용이 있다면 어떤 단계가 생략될 수 있는가?
2. **GET과 POST는 의미상 어떻게 다르고 HTTP 캐싱·멱등성과 어떤 관계가 있는가?**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 실패 후 POST 재시도 시 중복 처리를 막을 방법은?
3. **쿠키와 세션을 비교하고 서버가 여러 대일 때의 문제를 설명하세요.**
   - 원본 항목: WeareSoft Network
   - 꼬리 질문(연습): Reverse Proxy와 L4/L7 로드밸런서의 역할은?

#### 추가 질문 후보

- HTTP와 HTTPS 통신 차이 (WeareSoft Network; 상세 W08)
- REST/RESTful, CORS (WeareSoft Network)
- WebSocket 개념 (WeareSoft Network)

### 참고 자료

- [WeareSoft – Network/ETC](https://github.com/WeareSoft/tech-interview)
- [gyoogle – Network/Web](https://github.com/gyoogle/tech-interview-for-developer#computer-science)
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

### 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에 HTTP/HTTPS 질의가 보고됨. [KT 면접 후기 분석(2026)](https://www.jobplanet.co.kr/contents/news-8545)는 SW 테스트 풀이 설명과 NW 직무의 네트워크 지식 면접을 구분한다.


---

<a id="w08"></a>

## W08. 정보보안 — 암호·인증·웹 보안 및 종합면접

서비스의 데이터·전송·접근 보안에서 위험과 대응책을 설명하고 CS 지식을 연결한다.

### 필수 개념 (Core · 전원)

| 단원 | 학습 범위 |
|---|---|
| 보안 기본 | 기밀성·무결성·가용성(CIA), 최소 권한, 인증 vs 인가 |
| 암호 | 대칭/비대칭 암호, 해시와 암호화 차이, 전자서명 |
| 비밀번호 | Salt와 전용 password hashing, 단순 암호화·일반 해시의 한계 |
| TLS | HTTPS, 인증서/CA, 공개키 기반 인증과 세션 키 합의, 전송 암호화 |
| 접근 관리 | 세션/토큰, JWT 서명·만료, OAuth 2.0과 OIDC 구분 |
| 웹 보안 | SQL Injection/XSS/CSRF의 발생 조건과 방어 원리 |
| 운영 보안 | 방화벽·VPN, 접근 로그·비식별·민감정보 보호의 기본 |

완료 기준: 정의 → 동작 원리 → 비교/선택 근거 → 대표 질문과 꼬리 질문을 자신의 말로 답변.

### 심화 개념 (Extra · 선택)

- TLS 1.3 handshake, 인증서 검증과 forward secrecy
- HMAC vs 전자서명, 암호화 키 관리·회전
- OAuth 인가 흐름/PKCE, 토큰 수명·폐기 및 서버측 접근 제어
- SQL 파라미터 바인딩, 출력 인코딩, CSP, SameSite·CSRF token 비교
- 감사 로그·가용성·장애 대응과 금융/통신 사례

#### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 대칭/공개키·해시·전자서명
2. TLS·PKI
3. 비밀번호·인증·인가
4. 웹 취약점의 원리와 예방
5. 감사 로그·가용성·종합 시나리오

### 학교 과제 분석

앞 주차 과제 중 하나의 인증·데이터 접근·통신을 대상으로 간단한 위협 모델(보호 자산, 신뢰 경계, 위험, 완화책)을 작성한다. 기존 프로젝트를 공격하거나 외부 시스템을 테스트하지 않고 권한 있는 로컬 코드/문서만 분석한다. 금융 주문·통신 서비스 장애 시나리오는 모의 질문으로만 사용.

**산출물:** 위협-대응 비교표 + 8주 공통 취약 질문 목록(종합면접). 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

### 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

#### 대표 질문 3개

1. **대칭키와 공개키 방식의 장단점 및 비밀번호를 안전하게 저장하는 방법을 설명하세요.**
   - 원본 항목: WeareSoft Security, gyoogle Network – 대칭키/공개키
   - 꼬리 질문(연습): 해시와 암호화의 차이, Salt가 필요한 이유는?
2. **HTTP와 HTTPS 통신의 차이 및 TLS가 제공하는 보호를 설명하세요.**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 서버 인증서 검증과 대칭 세션 키의 역할은?
3. **SQL Injection·XSS·CSRF의 발생 조건을 각각 구분하고 대응을 설명하세요.**
   - 원본 항목: WeareSoft Security, gyoogle Web/DB
   - 꼬리 질문(연습): 파라미터 바인딩·출력 인코딩·CSRF 방어는 서로 대체 가능한가?

#### 추가 질문 후보

- OAuth의 역할과 인증·인가의 차이 (WeareSoft Security/gyoogle Web)
- 인증 토큰·세션의 선택 기준 (WeareSoft Network/gyoogle Web)

### 참고 자료

- [WeareSoft – Security](https://github.com/WeareSoft/tech-interview#10-security)
- [gyoogle – Network/Web](https://github.com/gyoogle/tech-interview-for-developer#computer-science)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) – Password Storage, Authentication, SQL Injection Prevention, XSS Prevention, CSRF Prevention

### 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에 TLS 설명이 언급된다. [이지시큐 2023 상 신입 보안 직무 후기](https://m.saramin.co.kr/interview-review/detail?idx=27042)는 SQL Injection·XSS/CSRF 방어 질의를 보고한다(보안 직무 사례이며 일반 SW 기출로 단정하지 않음).
