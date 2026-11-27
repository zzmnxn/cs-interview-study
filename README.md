# CS & Java Study

**모의 기술면접** 중심으로 진행하는 20주 스터디입니다. 

특정 직군이 아니라 **소프트웨어 직무 전반**의 CS 기술면접을 대비합니다.

## 한눈에 보기

### 한 주의 흐름

```mermaid
flowchart LR
    A["월<br/>Weekly Issue 열기"] --> B["화~목<br/>개인 학습·노트"]
    B --> C["목<br/>PR 제출"]
    C --> D["금<br/>PR 리뷰"]
    D --> E["토<br/>면접 질문 등록"]
    E --> F["일<br/>모의면접 90분"]
    F --> G["24시간 내<br/>수정 후 병합"]
    F -. "설명 못 한 질문" .-> H["Question Issue"]
    H -. "다음 모임에서 재출제" .-> F
```

### 20주 로드맵

```mermaid
flowchart LR
    M0["M00 · W01~04<br/>Java·Spring 기초"] --> M1["M01 · W05~08<br/>자료구조·DB"]
    M1 --> M2["M02 · W09~12<br/>DB·OS·네트워크"]
    M2 --> T{{"중간 모의면접"}}
    T --> M3["M03 · W13~16<br/>시스템 내부 원리"]
    M3 --> M4["M04 · W17~20<br/>네트워크·보안·분산·종합면접"]
```

### 무엇을 어디에 남기나

```mermaid
flowchart LR
    C["curriculum/<br/>이번 주 범위·질문"] --> N["notes/내 ID/<br/>학습 기록"]
    N --> P["Pull Request<br/>제출·리뷰"]
    I["Weekly Issue<br/>일정·질문"] -. "Refs #번호" .- P
    I --> Q["Question Issue<br/>미해결·복습"]
    MS["Milestone<br/>진도"] --- I
```

## 전체 일정

### M00 · Java Spring Basics

| 주차                                        | 주제                   | 산출물                          |
| ----------------------------------------- | -------------------- | ---------------------------- |
| [W01](curriculum/W01-java-oop.md)         | Java 언어와 객체지향        | 인터페이스 기반 결제 수단 교체 예제         |
| [W02](curriculum/W02-java-foundations.md) | Java 표준 라이브러리·JVM 기초 | HashMap 동등성·충돌 사례와 예외 처리 테스트 |
| [W03](curriculum/W03-spring-core.md)      | Spring Core·MVC 기초   | 간단한 REST API와 의존성 주입         |
| [W04](curriculum/W04-spring-web-data.md)  | Spring Web·데이터 접근 기초 | W03 API에 간단한 DB 저장·조회 추가     |

### M01 · Data Structures & DB

| 주차                                         | 주제     | 산출물        |
| ------------------------------------------ | ------ | ---------- |
| [W05](curriculum/W05-data-structures-1.md) | 자료구조 ① | 연산 복잡도 비교표 |
| [W06](curriculum/W06-data-structures-2.md) | 자료구조 ② | 자료구조 선택 사례 |
| [W07](curriculum/W07-database-1.md)        | DB ①   | ERD·SQL 예제 |
| [W08](curriculum/W08-database-2.md)        | DB ②   | 실행 계획 비교   |

자료구조는 문제 풀이가 아니라 **동작 원리와 선택 근거를 면접에서 설명하는 것**이 목표입니다.

### M02 · DB OS Network

| 주차                                          | 주제        | 산출물         |
| ------------------------------------------- | --------- | ----------- |
| [W09](curriculum/W09-database-3.md)         | DB ③ 트랜잭션 | 트랜잭션 흐름도    |
| [W10](curriculum/W10-operating-system-1.md) | OS ①      | 프로세스 구조도    |
| [W11](curriculum/W11-network-1.md)          | 네트워크 ①    | 통신 순서도      |
| [W12](curriculum/W12-network-2.md)          | 네트워크 ②    | HTTP 인증 흐름도 |

W12 이후 중간 종합 모의면접을 진행합니다.

### M03 · System Internals

| 주차                                               | 주제          | 산출물           |
| ------------------------------------------------ | ----------- | ------------- |
| [W13](curriculum/W13-operating-system-2.md)      | OS ② 동시성    | 동시성 사례 분석     |
| [W14](curriculum/W14-computer-architecture-1.md) | 컴퓨터구조·메모리 ① | 메모리 구조도       |
| [W15](curriculum/W15-computer-architecture-2.md) | 컴퓨터구조 ②     | CPU·메모리 동작 흐름 |
| [W16](curriculum/W16-operating-system-3.md)      | OS ③ 파일·I/O | I/O 처리 비교표    |

### M04 · Advanced CS & Interview

| 주차                                           | 주제       | 산출물            |
| -------------------------------------------- | -------- | -------------- |
| [W17](curriculum/W17-network-3.md)           | 네트워크 ③   | 네트워크 병목 분석     |
| [W18](curriculum/W18-security.md)            | 보안 기초    | 위협·대응 비교표      |
| [W19](curriculum/W19-distributed-systems.md) | 분산시스템 기초 | 장애 시나리오        |
| [W20](curriculum/W20-final-interview.md)     | 종합 모의면접  | 종합 면접·개인 약점 목록 |

## 참여 방법

- 참여 전에 [CONTRIBUTING.md](CONTRIBUTING.md)를 읽어 주세요.
- 채용 전형·코딩테스트·면접이 생기면 스터디보다 우선합니다.

## 폴더 구조

| 경로                             | 용도                                   |
| ------------------------------ | ------------------------------------ |
| `curriculum/`                  | 공통 학습 기준 (스터디장 관리)                   |
| `notes/{github-id}/Wxx.md`     | 개인별 학습 기록 ([템플릿](notes/TEMPLATE.md)) |
| `practice/{github-id}/`        | 작은 실습 코드                             |
| [`RESOURCES.md`](RESOURCES.md) | 공통 참고자료                              |

기록과 일정은 GitHub에서만 관리합니다. (Issues: 일정·질문·복습 / PR: 제출·리뷰 / Milestones: 진도)