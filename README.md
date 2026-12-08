# 헬스미스

운동 조건에 맞는 루틴을 추천받고, 카메라로 운동을 진행하며 다음 운동에 피드백을 반영하는 서비스입니다.

- [실행 저장소](https://github.com/TungTungBall/tungtungball-dev) · [실행·검사 안내](docs/RUNBOOK.md)
- 배포 URL: 미등록 — 현재 확인 기준은 로컬 실행입니다.
- 데모 계정: Google OAuth 테스트 사용자 등록이 필요한 환경입니다. 공용 비밀번호를 게시하지 않습니다.
- 최종 PPT: 제작 중 — 링크 자리
- 최종 시연 영상: 제작 중 — 링크 자리
![모바일 운동 완료 화면 — 격리 E2E 테스트 데이터](docs/assets/cycle-complete.png)

실제 제품 화면을 격리 E2E에서 캡처했습니다. 테스트 계정·합성 관절·테스트 생성 응답을 사용한 화면입니다.

## 핵심 흐름

Google 로그인 → 8개 제한 부위와 목표 입력·저장 → 루틴 생성·서버 검증 → 사용자 확인 → 정면 카메라 운동 → 선택 설문 → 기록·다음 추천.

팔·다리·코어·어깨·가슴·목을 선택할 수 있고 한 번에 한 운동을 5단계 진행합니다. 추적이 끊기면 판정 불가로 표시하고 저장된 횟수와 단계를 유지합니다. 코드·격리 자동 검사와 실제 Google·Gemini·웹캠 성공 범위는 [검증 기록](docs/performance/verification.md)에서 구분합니다.

## 팀과 발표

강태은·양정우·윤재준·이형민·정현태. 역할 이력은 [roles.md](docs/team/roles.md)에 있습니다. 최종 발표자는 정현태이며 화면 조작·시연 설명·질문 기록 담당은 미정입니다. [발표 준비표](docs/demo/final-readiness.md)에 제출과 리허설 항목을 모았습니다.

<details>
<summary>로컬 개발·검사</summary>

코드는 별도 실행 저장소를 clone합니다. Node 24.20.0·pnpm 11.25.0·JDK 21을 사용합니다. 프론트 폴더에서 pnpm install --frozen-lockfile 후 pnpm dev, 백엔드 폴더에서 ./gradlew bootRun을 실행합니다. 실제 연결에는 별도 환경 설정이 필요합니다. 새 폴더 설치부터 DB·worker·검사·문제 해결까지 [RUNBOOK](docs/RUNBOOK.md)을 따릅니다.

</details>

## 문서 지도

| 내용 | 문서 |
| --- | --- |
| 제품·변경 범위 | [PRD](docs/PRD.md), [제안서 v2 변경](docs/proposal/proposal-v2.md), [백로그](docs/requirements/backlog.md) |
| 기술·계약 | [STACK](docs/STACK.md), [API](docs/API.md), [DATA-MODEL](docs/DATA-MODEL.md), [DESIGN](docs/DESIGN.md), [CODE-STYLE](docs/CODE-STYLE.md) |
| 실행·검증 | [RUNBOOK](docs/RUNBOOK.md), [검증 근거](docs/performance/verification.md), [초기화 이력](docs/SETUP-PLAN.md) |
| 발표·회고 | [준비표](docs/demo/final-readiness.md), [팀 기록](docs/retro/team-retro.md), [이형민 회고](logs/final-이형민.md) |
| 클라이언트 | [첫 미팅](docs/interview/client-meeting-1.md), [후속 피드백](docs/interview/client-meeting-2.md) |
| 협업·AI | [작업 규칙](docs/team/working-agreement.md), [AI 확인 기록](docs/domain/ai-check-log.md), [권한](docs/decisions/permissions.md), [MCP](docs/decisions/mcp-use.md), [일지](logs/daily/) |

## 작업 규칙

main 직접 커밋 대신 이슈·브랜치·PR을 사용하고 최신 커밋에 팀원 승인을 받습니다. 실행하지 않은 검사·개인 회고·팀 합의를 만들어 적지 않습니다. 초기 문서는 당시 기록을 보존하며 현재 구현 차이는 제안서 v2와 검증 기록에서 확인합니다.
