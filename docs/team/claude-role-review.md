# 역할별 모의 검토

- 검토일: 2026-10-27
- 범위: 활동 2의 실행 뼈대·실행 안내, 활동 3의 `/init` 원본·수정안·역할 규칙.
- 기준: 문서 수정안 `e57712f`, 실행 수정안 `f8212be`. 애플리케이션·테스트 코드는 실행 저장소 main `b030df9`와 같다.

서버·화면·테스트·문서의 네 관점에서 사전 검토했다. 아래 의견은 AI가 역할을 나눠 검토한 결과이며, `고침` 항목은 팀 논의에서 반영해도 괜찮다는 결론이 난 뒤 반영했다. 모의 의견 자체를 팀원 개인의 발언·회고나 GitHub 승인으로 기록하지는 않는다.

`유지`는 확인한 내용이 현재 코드·수업 범위와 맞는 경우, `고침`은 확인된 차이를 수정한 경우, `삭제`는 현재 안내에서 빼야 하는 설명, `보류`는 사람의 결정이나 실제 자료가 필요한 경우다. 이 검토에서 새로 앱 테스트를 실행하지 않았으며 기존 실행 결과와 현재 파일을 대조했다.

## 서버 관점

확인한 파일은 [서버 규칙](../../.claude/rules/server.md), [최초 원본](claude-init-original.txt), 실행 저장소의 [HealthController](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/src/main/java/tungtungball/healthmithbackend/controller/HealthController.java)·[SecurityConfig](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/src/main/java/tungtungball/healthmithbackend/config/SecurityConfig.java)·[build.gradle](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/build.gradle)이다.

| 판정 | 확인한 내용·의견 | 처리 |
| --- | --- | --- |
| 유지 | `GET /health`는 인증 없이 HTTP 200과 `status: UP`을 반환한다. 컨트롤러의 Mono 응답과 보안 설정의 GET 경로 허용이 서로 맞는다 | 현재 계약과 실행 명령 유지 |
| 유지 | 현재 HTTP Basic 설정만으로 Supabase JWT가 구현됐다고 볼 수 없다. Gemini·DB·업무 API도 health의 성공 범위에 들어가지 않는다 | 서버 규칙의 구현 범위 구분 유지 |
| 삭제 | 원본의 ‘Gemini를 Next Route Handler에서 호출’은 현재 STACK의 Spring WebFlux 경계와 다르다 | 적용 지침에서는 이미 제거됨. 원본은 수정하지 않고 보존 |
| 보류 | STACK에는 JUnit 5, 실제 의존성 확인 기록에는 6.0.3이 있다. 실행 성공만으로 스택 문서의 버전 표기가 일치한 것은 아니다 | [초기화 계획 7절](../SETUP-PLAN.md#7-계획과-실제의-차이)에 남긴 팀 검토 항목 유지. 의존성·STACK 변경 안 함 |

서버 규칙에 추가로 고칠 문제는 찾지 못했다. 활동 2의 health 범위에서 제품 인증·데이터 기능으로 작업을 넓힐 근거는 없다.

## 화면 관점

확인한 파일은 [화면 규칙](../../.claude/rules/frontend.md), 실행 저장소의 [page.tsx](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/src/app/backend-connection/page.tsx)·[health.ts](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/src/app/backend-connection/health.ts)와 연결 화면 README다.

| 판정 | 확인한 내용·의견 | 처리 |
| --- | --- | --- |
| 유지 | Next 서버에서 health를 요청하고 HTTP 200과 JSON `status: UP`을 함께 검사한다. `no-store`·요청 시점 렌더링·5초 제한이 있어 재확인 결과를 새로 받는다 | 현재 코드와 지침 유지 |
| 유지 | 환경변수가 없으면 로컬 8080을 쓰고, 빈 값·잘못된 주소·HTTP 오류·응답 오류·시간 초과·연결 불가를 성공과 구분한다. 서버 전용 설정을 브라우저로 옮길 이유가 없다 | 현재 설정·메시지 유지. CORS·JWT 성공으로 확대하지 않음 |
| 고침 | `src/app/backend-connection/README.md`는 여전히 main에 health가 없고 실제 Spring 통합을 검증하지 않았다고 안내했다. 현재 코드와 Mac 실행 기록을 먼저 읽을 수 있어야 한다 | 문서 맨 위에 현재 상태·실행 안내·Mac 기록을 연결하고, 이전 내용은 ‘최초 화면 작업 당시 기록’ 아래로 구분 |
| 삭제 | 과거의 미병합·미검증 상태를 현재 상태로 읽게 하는 설명 | 현재 안내에서 제거. 당시 실행 결과 자체는 삭제하거나 성공으로 고치지 않음 |

화면 코드 변경은 필요하지 않았다. 과거 fixture 검증과 후속 실제 Spring 연결 결과를 각각 남겼다.

## 테스트·실행 관점

확인한 파일은 [테스트 규칙](../../.claude/rules/testing.md), 실행 저장소의 [프론트 CI](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/.github/workflows/frontend.yml)·[Playwright 설정](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/playwright.config.ts)·[화면 스모크](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/tests/e2e/smoke.spec.ts)·[백엔드 스모크](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/src/test/java/tungtungball/healthmithbackend/HealthSmokeTest.java)다.

| 판정 | 확인한 내용·의견 | 처리 |
| --- | --- | --- |
| 유지 | 백엔드 스모크는 실제 서버를 임의 포트로 띄우고, 인증 헤더 없이 상태 코드·JSON Content-Type·UP 값을 확인한다 | 기존 테스트 유지. mock 성공으로 설명하지 않음 |
| 유지 | E2E는 준비된 프로덕션 빌드를 3000에 직접 띄우며 기존 서버를 재사용하지 않는다. 데스크톱·모바일은 같은 시작 화면 시나리오를 각각 실행한다 | 빌드·Chromium 준비·포트 안내 유지 |
| 고침 | 기존 E2E 2개의 통과만 읽으면 실제 Spring 연결도 CI에 포함된다고 오해할 수 있다. 테스트 파일은 `/`의 제목·문구·버튼·가로 넘침·런타임 오류만 검사한다 | 프론트 README에 ‘기존 E2E는 시작 화면만 검사’라고 명시. 실제 Spring 결과는 별도 Mac 기록 연결 |
| 보류 | Windows 기록·이 Mac의 실행·Linux CI로 다른 네 사람의 기기 결과를 만들 수 없다. 현재 CI에는 백엔드 검사도 없다 | 개인별 실행 자료와 백엔드 CI 범위를 구분한 기존 상태 유지 |

현재 최소 뼈대를 검토하는 데 새 제품 테스트나 인수 조건 수정은 필요하지 않았다. 실제 Spring 확인은 별도 실행 기록이며 저장소의 기존 E2E 시나리오로 추가됐다고 쓰지 않는다.

## 문서·정리 관점

확인한 문서는 [루트 지침](../../CLAUDE.md)·[문서 규칙](../../.claude/rules/docs.md)·[검토 기록](claude-review.md)·[초기화 계획](../SETUP-PLAN.md)·[README 문서 지도](../../README.md#문서-지도)다.

| 판정 | 확인한 내용·의견 | 처리 |
| --- | --- | --- |
| 유지 | 루트 지침은 74줄이고 역할 규칙 5개는 두 저장소에서 같은 내용이다. 정식 요구사항은 문서 저장소 원문을 연결한다 | 구조와 원문 연결 유지 |
| 유지 | 최초 `/init` 원본과 전원 검토 전에 수정한 순서 차이를 남겼다. 기존 승인 상태·기술 검증·개인의 확인은 별도로 기록했다 | 원본·순서·상태 구분 유지 |
| 고침 | 네 역할로 검토한 결과가 실제 팀원 검토 표와 섞이면 누가 무엇을 했는지 알 수 없다 | 이 문서에 따로 작성하고 검토 기록·문서 지도에서 연결 |
| 삭제 | 모의 의견을 팀원 이름으로 서명하거나 다른 사람의 일지·직접 실행·Approve로 채우는 방식 | 사용하지 않음. 기존 개인별 표와 실제 승인 조건 유지 |

백로그·인수 조건·PRD·MVP·STACK·제출 제안서는 이번 검토에서 수정하지 않았다. 다른 팀원의 개인 일지도 작성하지 않았다.

## 반영 결과와 실제 확인이 필요한 항목

| 관점 | 이번 검토 결과 |
| --- | --- |
| 서버 | 현재 계약·보안·처리 위치 대조. JUnit 표기 차이는 기존 팀 검토 항목으로 유지 |
| 화면 | [연결 화면 README](https://github.com/TungTungBall/tungtungball-dev/blob/edb99b5201940df1b0a0752c4d96f02f0657482f/healthmith-frontend/src/app/backend-connection/README.md)의 현재 상태와 최초 작업 기록 구분 |
| 테스트·실행 | [프론트 README](https://github.com/TungTungBall/tungtungball-dev/blob/edb99b5201940df1b0a0752c4d96f02f0657482f/healthmith-frontend/README.md)에 기존 자동 E2E와 별도 실제 Spring 검증의 범위 명시 |
| 문서·정리 | 모의 검토 문서 추가·연결, 개인 기록과 분리 |

반영 PR은 [문서 #25](https://github.com/TungTungBall/tungtungball/pull/25)와 [실행 #9](https://github.com/TungTungBall/tungtungball-dev/pull/9)다. 실제 팀원은 원본·수정안을 읽고 유지·고침·삭제 의견을 남긴 뒤, 각자의 새 Claude 세션과 기기 실행 기록을 전달하면 된다. GitHub 승인은 최신 커밋을 기준으로 따로 받아야 한다.
