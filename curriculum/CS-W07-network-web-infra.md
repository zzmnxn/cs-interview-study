# W07. 네트워크 II — HTTP·웹 통신·서비스 인프라

[전체 커리큘럼](CS-8-WEEKS.md)

URL 입력부터 응답까지 계층을 연결해 설명하고 웹 서비스의 성능·실패 문제를 분석한다.

## 필수 개념 (Core · 전원)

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

## 심화 개념 (Extra · 선택)

- HTTP/2 multiplexing과 HOL blocking, HTTP/3 QUIC
- Cache-Control, ETag·조건부 요청, CDN 캐시 결정
- Polling/SSE/WebSocket 비교
- L4/L7의 판단 범위와 부하분산·헬스체크
- 멱등 요청·백오프·지연시간/병목 분석

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. DNS와 URL 요청 전체 경로
2. HTTP 메서드/헤더·HTTP 버전
3. 쿠키/세션/CORS/REST
4. 프록시·LB·CDN 캐싱
5. 실시간 통신·타임아웃·재시도

## 학교 과제 분석

기존 네트워크/웹 과제의 한 요청을 선정해 DNS→연결→HTTP→서버→응답을 설명한다. 브라우저 DevTools(Network)로 로컬/공개 예시 요청의 timing·header·status를 읽거나 흐름 그림을 검증한다. 토큰·쿠키 값 및 개인 데이터는 기록하지 않는다. HTTPS/TLS 세부는 W08에서 이어서 다룬다.

**산출물:** 요청 시퀀스 그림 및 병목 후보/검증 방법. 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **주소창에 URL을 입력한 뒤 응답이 표시될 때까지의 흐름을 설명하세요.**
   - 원본 항목: WeareSoft ETC – 브라우저 요청, WeareSoft Network – DNS
   - 꼬리 질문(연습): DNS 캐시와 연결 재사용이 있다면 어떤 단계가 생략될 수 있는가?
2. **GET과 POST는 의미상 어떻게 다르고 HTTP 캐싱·멱등성과 어떤 관계가 있는가?**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 실패 후 POST 재시도 시 중복 처리를 막을 방법은?
3. **쿠키와 세션을 비교하고 서버가 여러 대일 때의 문제를 설명하세요.**
   - 원본 항목: WeareSoft Network
   - 꼬리 질문(연습): Reverse Proxy와 L4/L7 로드밸런서의 역할은?

### 추가 질문 후보

- HTTP와 HTTPS 통신 차이 (WeareSoft Network; 상세 W08)
- REST/RESTful, CORS (WeareSoft Network)
- WebSocket 개념 (WeareSoft Network)

## 참고 자료

- [WeareSoft – Network/ETC](https://github.com/WeareSoft/tech-interview)
- [gyoogle – Network/Web](https://github.com/gyoogle/tech-interview-for-developer#computer-science)
- [MDN HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)

## 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에 HTTP/HTTPS 질의가 보고됨. [KT 면접 후기 분석(2026)](https://www.jobplanet.co.kr/contents/news-8545)는 SW 테스트 풀이 설명과 NW 직무의 네트워크 지식 면접을 구분한다.
