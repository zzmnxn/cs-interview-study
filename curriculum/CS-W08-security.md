# W08. 정보보안 — 암호·인증·웹 보안 및 종합면접

[전체 커리큘럼](CS-8-WEEKS.md)

서비스의 데이터·전송·접근 보안에서 위험과 대응책을 설명하고 CS 지식을 연결한다.

## 필수 개념 (Core · 전원)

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

## 심화 개념 (Extra · 선택)

- TLS 1.3 handshake, 인증서 검증과 forward secrecy
- HMAC vs 전자서명, 암호화 키 관리·회전
- OAuth 인가 흐름/PKCE, 토큰 수명·폐기 및 서버측 접근 제어
- SQL 파라미터 바인딩, 출력 인코딩, CSP, SameSite·CSRF token 비교
- 감사 로그·가용성·장애 대응과 금융/통신 사례

### 5인 개인 심화 주제 (각 1개, 순환 배정)

1. 대칭/공개키·해시·전자서명
2. TLS·PKI
3. 비밀번호·인증·인가
4. 웹 취약점의 원리와 예방
5. 감사 로그·가용성·종합 시나리오

## 학교 과제 분석

앞 주차 과제 중 하나의 인증·데이터 접근·통신을 대상으로 간단한 위협 모델(보호 자산, 신뢰 경계, 위험, 완화책)을 작성한다. 기존 프로젝트를 공격하거나 외부 시스템을 테스트하지 않고 권한 있는 로컬 코드/문서만 분석한다. 금융 주문·통신 서비스 장애 시나리오는 모의 질문으로만 사용.

**산출물:** 위협-대응 비교표 + 8주 공통 취약 질문 목록(종합면접). 기록은 기존 notes 템플릿을 사용하고, 비공개 코드·강의 자료 원문은 업로드하지 않는다.

## 면접 질문

> 질문은 학습용 공개 질문집(WeareSoft, gyoogle)에서 주제를 선별하고 우리 표현으로 재구성했다. 대표 질문의 꼬리 질문은 스터디에서 추가한 연습용이며 특정 기업 기출이 아니다. 면접 후기/채용공고는 우선순위 참고 근거로만 사용한다. 확인일: 2026-12-23.

### 대표 질문 3개

1. **대칭키와 공개키 방식의 장단점 및 비밀번호를 안전하게 저장하는 방법을 설명하세요.**
   - 원본 항목: WeareSoft Security, gyoogle Network – 대칭키/공개키
   - 꼬리 질문(연습): 해시와 암호화의 차이, Salt가 필요한 이유는?
2. **HTTP와 HTTPS 통신의 차이 및 TLS가 제공하는 보호를 설명하세요.**
   - 원본 항목: WeareSoft Network, gyoogle Interview – Network
   - 꼬리 질문(연습): 서버 인증서 검증과 대칭 세션 키의 역할은?
3. **SQL Injection·XSS·CSRF의 발생 조건을 각각 구분하고 대응을 설명하세요.**
   - 원본 항목: WeareSoft Security, gyoogle Web/DB
   - 꼬리 질문(연습): 파라미터 바인딩·출력 인코딩·CSRF 방어는 서로 대체 가능한가?

### 추가 질문 후보

- OAuth의 역할과 인증·인가의 차이 (WeareSoft Security/gyoogle Web)
- 인증 토큰·세션의 선택 기준 (WeareSoft Network/gyoogle Web)

## 참고 자료

- [WeareSoft – Security](https://github.com/WeareSoft/tech-interview#10-security)
- [gyoogle – Network/Web](https://github.com/gyoogle/tech-interview-for-developer#computer-science)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) – Password Storage, Authentication, SQL Injection Prevention, XSS Prevention, CSRF Prevention

## 취업 전형 참고 (질문집과 구분)

[새마을금고중앙회 2026 상 IT 면접 후기](https://inyoung.dev/saemaeulgeumgo-central-it-interview-review/)에 TLS 설명이 언급된다. [이지시큐 2023 상 신입 보안 직무 후기](https://m.saramin.co.kr/interview-review/detail?idx=27042)는 SQL Injection·XSS/CSRF 방어 질의를 보고한다(보안 직무 사례이며 일반 SW 기출로 단정하지 않음).
