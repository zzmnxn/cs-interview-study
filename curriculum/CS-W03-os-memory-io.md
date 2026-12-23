# W03. 운영체제 II — 가상 메모리·파일·I/O

[전체 커리큘럼](CS-8-WEEKS.md)

주소 변환부터 페이지 폴트, 파일 접근과 I/O 처리까지 자원 관리 과정을 설명한다.

## 필수 개념 (Core · 전원)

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

## 심화 개념 (Extra · 선택)

- 다단계 페이지 테이블, Copy-on-Write, page fault 처리 단계
- Working Set, Clock 교체와 Belady anomaly
- 파일 시스템 캐시, journaling, fsync 개념
- select/poll/epoll과 이벤트 기반 I/O
- 메모리 부족·I/O 대기로 인한 서버 병목 관측

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 가상 주소와 TLB
2. 페이지 교체·Thrashing
3. 메모리 할당과 단편화
4. 파일 시스템·디스크
5. Blocking/Non-blocking·I/O 다중화

## 학교 과제 분석

W02 운영체제 과제 중 메모리/파일/I/O 모듈을 선택한다. 페이지 참조열·프레임 수·입출력 조건 등의 하나를 바꿔 기존 알고리즘을 검증한다. 해당 모듈이 없다면 페이지 교체 시뮬레이션이나 파일 I/O 측정으로 대체한다. 실제 과제명을 확인하기 전 특정 OS 프로젝트를 했다고 가정하지 않는다.

**산출물:** 주소 변환 또는 I/O 흐름도, 테스트 조건과 결과/가설 기록. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **가상 메모리와 페이징을 설명하고 세그먼테이션과 비교하세요.**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): TLB miss와 page fault는 무엇이 다른가?
2. **메모리 내부/외부 단편화가 각각 언제 발생하며 어떻게 완화하는가?**
   - 원본 항목: WeareSoft OS, gyoogle Interview – OS
   - 꼬리 질문(연습): 페이지 크기를 변경하면 어떤 trade-off가 생기는가?
3. **동기/비동기와 Blocking/Non-blocking은 어떻게 구별하는가?**
   - 원본 항목: WeareSoft OS/ETC, gyoogle Network – I/O
   - 꼬리 질문(연습): 많은 연결을 처리하는 서버에서는 왜 I/O 다중화가 유용한가?

### 추가 질문 후보

- Swapping 개념과 가상 메모리 (WeareSoft OS)
- FIFO/LRU/OPT의 교체 과정과 페이지 폴트 (gyoogle Interview – OS)
- 메모리 할당 전략 비교 (gyoogle Interview – OS)

## 참고 자료

- [WeareSoft – OS/ETC](https://github.com/WeareSoft/tech-interview)
- [gyoogle – Interview OS](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#운영체제)
- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) – Address Spaces, Paging, Swapping, File Systems, I/O
- [반효경 운영체제 KOCW](https://www.kocw.or.kr/home/m/search/kemView.do?kemId=1226304)

## 취업 전형 참고 (질문집과 구분)

[인천대 취업성공 수기](https://www.inu.ac.kr/sites/inu/roadmap/06/roadmap06_1_260306.pdf#page=12)에는 카카오 페이지 폴트, 삼성전자 페이징·스래싱·디스크 관련 면접 질문이 회고된다(해당 지원자의 사례이며 금융·통신사 기출로 일반화 금지).
