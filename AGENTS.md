# AI 에이전트 규칙

8주 CS 기술면접 스터디의 학습 주차는 W01–W08입니다. 범위와 과제 분석 기준은 [커리큘럼](curriculum/CS-8-WEEKS.md)을 따릅니다.

이 레포에서 작업하는 모든 AI 에이전트는 아래 규칙을 **반드시** 지킵니다. 세부 절차의 기준은 [CONTRIBUTING.md](CONTRIBUTING.md)이며, 작업 전에 읽습니다. 요청이 규칙과 충돌하면 작업하기 전에 알리고 확인받습니다.

## 파일

- 학습 노트는 `notes/{github-id}/Wxx.md`에 [notes/TEMPLATE.md](notes/TEMPLATE.md) 형식으로 작성합니다. 항목을 임의로 늘리지 않습니다.
- 실습 코드는 `practice/{github-id}/`에 둡니다.
- 현재 사용자의 `{github-id}` 폴더만 수정합니다. ID를 모르면 추측하지 말고 묻습니다.
- `curriculum/`, `README.md`, `CONTRIBUTING.md`, 템플릿, 이 파일은 스터디장이 요청한 경우에만 수정합니다.
- 작업 전 `git status`를 확인하고, 사용자가 직접 고친 내용을 덮어쓰지 않습니다.

## 학습 지원

- 문서는 한국어로, 면접에서 빠르게 찾아볼 수 있게 짧게 씁니다.
- "내 답변"과 "이해도"는 학습자의 것입니다. 요청 없이 대신 채우지 않습니다.
- 확인하지 않은 설명에는 `미검증`을 표시합니다. 참고 자료와 링크를 지어내지 않습니다.
- DBMS·언어·버전에 따라 다른 내용은 대상을 밝힙니다.
- 필수(Core)와 개인 심화(Extra)는 해당 주차의 `curriculum/CS-Wxx-*.md`를 따릅니다. 학생의 과제 내용과 실험 결과를 추측하여 채우지 말고, 관찰 결과와 가설을 구분합니다. 대표 질문은 WeareSoft와 gyoogle에서 선별하며, 기업 기출과 연습용 꼬리 질문을 구분합니다.

## Git·GitHub

- 커밋, push, PR·Issue 생성과 병합은 사용자가 요청할 때만 합니다.
- `main`에 학습 내용을 직접 커밋하지 않습니다.
- 학습 브랜치: `study/w{주차}-{github-id}-{topic}` (한 사람당 주차별 브랜치 1개, PR 1개)
- 공통 변경 브랜치: `chore/...`, `docs/...`, `fix/...`
- 커밋: `type(scope): 변경 내용 (Wxx)`
  - type: `docs`, `feat`, `test`, `fix`, `refactor`, `chore`
  - scope: `architecture`, `os`, `db`, `network`, `security`
  - 주차와 무관한 공통 변경은 scope와 `(Wxx)`를 생략할 수 있습니다.
- PR 제목: `[Wxx][GitHub ID] 학습 주제`, 본문은 [PR 템플릿](.github/pull_request_template.md)
- Weekly Issue는 `Refs #번호`로 연결합니다. `Fixes`·`Closes`는 쓰지 않습니다.
- 해결되지 않은 개념 오류가 있으면 `needs-factcheck`로 표시합니다.

## 금지

- 비공개 정보, 비밀번호·토큰, 회사 내부 코드·무단 공유 학교 과제 원문을 파일·커밋·PR·Issue에 넣지 않습니다.
