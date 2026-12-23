# W06. 네트워크 I — 계층·IP·TCP/UDP

[전체 커리큘럼](CS-8-WEEKS.md)

두 호스트 사이에서 데이터가 어떻게 전달되고 신뢰성 있는 연결이 유지되는지 설명한다.

## 필수 개념 (Core · 전원)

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

## 심화 개념 (Extra · 선택)

- TCP sequence/ack, 초기 sequence 번호와 종료 순서
- Sliding Window, RTT/RTO, Slow Start/AIMD
- CIDR 계산과 라우팅 테이블, longest prefix match
- 패킷 유실·순서 역전·재전송 분석
- 다중 소켓 연결·네트워크 병목 관측

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 계층과 캡슐화
2. IP·서브넷·라우팅
3. TCP/UDP와 헤더
4. 연결 수립·종료·재전송
5. 흐름/혼잡 제어·소켓

## 학교 과제 분석

수강자는 기존 네트워크 과제(소켓·패킷 분석·라우팅 등 중 실제 자료)를 공유할 수 있다. 미수강자는 수강자와 2~3인 그룹을 만들어 개념도를 함께 작성하고 로컬 통신 또는 제공된 비식별 패킷 예시를 해석한다. 기존 과제가 없더라도 TCP handshake 단계만 비교하면 완료. 과제 코드 공유는 권한 있는 자료만.

**산출물:** 계층별 전달 그림 1개, TCP 연결/재전송 사례 1개. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **OSI와 TCP/IP 계층의 역할을 실제 전송 경로에 맞춰 설명하세요.**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 프레임·패킷·세그먼트는 어느 계층 단위인가?
2. **TCP와 UDP를 어떻게 비교하고 서비스에서 선택할 것인가?**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): TCP의 신뢰성과 UDP 위에 구현한 전송 기능은 어떠한 차이가 있는가?
3. **TCP 연결을 시작하고 종료하는 과정이 왜 서로 다른가요?**
   - 원본 항목: WeareSoft Network – handshake 꼬리 질문, gyoogle Interview – Network
   - 꼬리 질문(연습): FIN 전후 패킷 유실·재전송 상황을 설명할 수 있는가?

### 추가 질문 후보

- 라우터와 스위치의 역할 차이 (gyoogle Interview – Network)
- 소켓과 포트, TCP/UDP 헤더 (WeareSoft Network)
- 데이터 전송 단위 비교 (WeareSoft Network)

## 참고 자료

- [WeareSoft – Network](https://github.com/WeareSoft/tech-interview#2-network)
- [gyoogle – Interview Network](https://github.com/gyoogle/tech-interview-for-developer/blob/master/Interview/Interview%20List.md#네트워크)
- [한양대 이석복 컴퓨터네트워크(KOCW)](https://www.kocw.net/home/search/kemView.do?kemId=1169634) – 개요·전송 계층·네트워크 계층
- [RFC 9293 – TCP](https://www.rfc-editor.org/rfc/rfc9293.html)

## 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 실무면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에서 TCP/UDP와 이용 예시를 다룬 질의가 보고됐다. [SKT 2026 SW개발 채용공고](https://www.saramin.co.kr/zf_user/jobs/view?rec_idx=54832945)는 네트워크 기본 이해를 명시한다(공고이지 기출은 아님).
