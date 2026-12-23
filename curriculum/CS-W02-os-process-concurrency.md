# W02. 운영체제 I — 프로세스·스레드·동시성

[전체 커리큘럼](CS-8-WEEKS.md)

운영체제가 실행 단위와 CPU를 관리하는 방법, 공유 자원 문제가 발생·해결되는 과정을 설명한다.

## 필수 개념 (Core · 전원)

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

## 심화 개념 (Extra · 선택)

- fork/exec/wait, 프로세스 생명주기
- 사용자 수준/커널 수준 스레드 및 스케줄링
- 원자 연산, CAS, spinlock, 메모리 가시성
- 스케줄링 시뮬레이션에서 조건 변경(quantum/도착 시간)
- 락 경합, 데드락 순서 제어, Producer-Consumer

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 프로세스/스레드/시스템 콜
2. 스케줄링·문맥 교환
3. Race Condition·원자성
4. Mutex/Semaphore/교착상태
5. IPC와 병렬 실행

## 학교 과제 분석

운영체제 대형 과제의 실제 요구사항·보고서·코드 구조를 확인한다. 실행/스케줄링/동기화에 해당하는 모듈 1개를 선택하고 실제 동작을 추적한다. 기존 테스트 중 한 조건을 변경하여 결과를 비교(실행 불가하면 소스 추적과 가설 명시). 과제 종류가 다르면 스레드 또는 스케줄러 예제로 대체한다. W03에서 같은 과제의 자원 관리 부분을 이어 분석할 수 있다.

**산출물:** 과제 분석 1쪽, 상태 또는 동기화 흐름도, 조건 변경 전후 근거. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **프로세스와 스레드는 어떤 자원을 공유하거나 독립적으로 사용하는가?**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 왜 멀티스레드를 선택하는가? Context Switching 비용은?
2. **Mutex와 Semaphore의 차이와 활용 상황을 설명하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 공유 변수 증가에서 Race Condition이 발생하는 이유는?
3. **교착상태가 성립하기 위한 조건과 해결 방법을 설명하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 락 획득 순서를 통일하면 어떤 조건을 제거할 수 있는가?

### 추가 질문 후보

- 스케줄러와 Context Switching의 역할 (WeareSoft OS)
- 사용자/커널 수준 스레드 비교 (WeareSoft OS)
- 동기/비동기와 thread-safe (WeareSoft OS)
- 시스템 콜과 일반 함수 호출의 차이 (gyoogle Interview – OS)

## 참고 자료

- [WeareSoft – Operating System](https://github.com/WeareSoft/tech-interview#3-operating-system)
- [gyoogle – Interview OS](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#운영체제)
- [반효경 운영체제 KOCW](https://www.kocw.or.kr/home/m/search/kemView.do?kemId=1226304) – Process, CPU Scheduling, Synchronization
- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) – Virtualization/Concurrency

## 취업 전형 참고 (질문집과 구분)

[코스콤 2024 하반기 IT 필기 후기](https://community.linkareer.com/pass-review/3927333)는 OS 전공 범위를 언급한다(면접 기출 아님). [카카오 면접 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)는 운영체제 모드·인터럽트 관련 질문을 회고한다.
