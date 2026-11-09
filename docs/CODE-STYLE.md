# 코딩 스타일 (초안)

> **저장 위치:** `docs/CODE-STYLE.md`

- 상태: **초안** (테크 리드 작성). 아래 규칙의 쟁점은 2026-11-02 팀 논의로 정했다(맨 아래 '결정 기록'). 합의는 이 문서 PR의 Approve로 확정한다. 7·8번은 테스트 담당이 PR에서 확인한다.
- 합의일: 미정 (PR 병합일)
- 적용 대상: 실행 저장소 [tungtungball-dev](https://github.com/TungTungBall/tungtungball-dev)의 `healthmith-frontend/`, `healthmith-backend/` 코드. 경로는 실행 저장소 루트 기준이고, 확인 명령은 bash(macOS 터미널)에서 실행 저장소 루트를 기준으로 한다.
- 근거: `STACK.md`, `CLAUDE.md`, `.claude/rules/`, 실행 저장소 `b030df9`의 설정 파일(`eslint.config.mjs`, `tsconfig.json`, `.github/workflows/frontend.yml`, `build.gradle`)과 기존 코드
- 이 문서에서 다시 정하지 않는 것: 브랜치·커밋·PR 형식은 [팀 작업 규칙](team/working-agreement.md), 비밀 값과 `NEXT_PUBLIC_` 금지는 `CLAUDE.md`와 `.claude/rules/shared.md`, WebFlux 비블로킹·LLM 경계는 `.claude/rules/server.md`, 오류 응답 형식(`code`, `message`, `field_errors`)은 `API.md` 공통 규칙을 따른다.
- 확인 명령은 아래 '확인 명령' 절에 모았다. 변경 파일 비교는 GitHub PR의 Files changed로 확인해도 된다.

## 규칙

| # | 규칙 | 지키는지 확인하는 방법 |
| --- | --- | --- |
| 1 | **이름.** 프론트(TS): 파일·폴더는 `kebab-case`(`backend-connection/`, `health.ts`), 컴포넌트·타입은 `PascalCase`, 함수·변수는 `camelCase`, 훅은 `useXxx`. 모듈 최상위의 바뀌지 않는 문자열·숫자 상수만 `UPPER_SNAKE_CASE`(`MAX_INTENSITY = 10`)로 쓰고, 객체·함수·매핑표는 `camelCase`로 쓴다. Next.js 예약 export(`metadata`, `dynamic` 등)는 예외다. 백엔드(Java): 패키지는 `tungtungball.healthmithbackend.<레이어>` 소문자, 클래스는 `PascalCase` + 레이어 접미사(`XxxController`, `XxxService`, `XxxClient`, `XxxRequest`·`XxxResponse`, `XxxConfig`, `XxxProperties`), 메서드·변수는 `camelCase`, `static final` 상수는 `UPPER_SNAKE_CASE`. 상태값을 나타내는 문자열·enum 값은 `DATA-MODEL.md`의 상태값과 같게 쓴다. API·DB의 JSON 키와 컬럼 이름은 `API.md`·`DATA-MODEL.md` 그대로 `snake_case`다. 백엔드는 `application.properties`의 Jackson 전역 `SNAKE_CASE` 설정(테크 리드)으로 바꾸므로 record 필드는 `camelCase`로 쓰고 필드마다 `@JsonProperty`를 붙이지 않는다. 프론트는 API 요청·응답 타입의 키만 `snake_case`로 쓴다. | 아래 '확인 명령' C1의 결과가 비어 있다. 나머지는 PR 리뷰에서 확인 |
| 2 | **포맷·린트.** 리뷰를 요청(Draft 해제)하기 전에, 바꾼 쪽의 검사 명령이 통과해야 한다. 프론트: `pnpm lint`, `pnpm typecheck`, `pnpm test:unit` (설정: `healthmith-frontend/eslint.config.mjs`, `tsconfig.json`의 `strict`). 백엔드: `./gradlew test`. 자동 포매터를 도입하기 전까지 서식은 기존 코드를 따른다: TS는 2칸 들여쓰기·큰따옴표·세미콜론, Java는 4칸 들여쓰기·여는 중괄호는 같은 줄. **한시 예외:** `Us01SurveySubmissionTest`(구현 전에 먼저 쓴 US-01 테스트)는 실행 저장소 #16 저장 API가 머지되기 전까지 실패(404)해도 된다. 나머지 테스트는 모두 통과해야 한다. #16 머지 뒤 이 문장을 지운다. | `healthmith-frontend/`에서 `pnpm lint && pnpm typecheck && pnpm test:unit`, `healthmith-backend/`에서 `./gradlew test`를 실행하고 실제 결과를 PR '확인 결과'에 적는다. 프론트는 CI `Frontend checks`가 같은 검사를 한다. 서식은 명령으로 잡히지 않으므로 PR 리뷰에서 확인 |
| 3 | **폴더와 레이어.** 프론트: 화면은 `src/app/<경로>/`, 그 화면에서만 쓰는 코드는 같은 폴더에 둔다. 두 화면 이상에서 쓰면 컴포넌트는 `src/components/`, 함수는 `src/lib/`로 옮긴다. `src/components/ui/`에는 shadcn CLI로 추가한 컴포넌트만 둔다. 새 shadcn 컴포넌트는 개발자2가 이슈나 PR 댓글로 요청하고 테크 리드가 `chore` PR로 추가한다(`components.json`·`package.json`이 함께 바뀌기 때문). 백엔드: `controller/`(요청·응답 변환) → `service/`(업무 규칙) → `client/`(Supabase·Gemini WebClient 호출), 요청·응답은 `dto/`, 설정은 `config/`. `controller/`는 `client/`를 직접 호출하지 않는다. | C3의 결과가 비어 있다. 파일 위치는 C4로 보고, 재사용 여부·shadcn 여부는 PR 리뷰에서 확인 |
| 4 | **담당 영역 밖 파일을 고치지 않는다.** 아래 '담당 폴더' 표의 영역 담당만 그 폴더를 고친다. 표에 없는 경로는 공유 영역이며 테크 리드만 고친다. 다른 사람은 PR 댓글이나 이슈로 파일·이유·영향을 요청한다. 테스트 폴더는 테스트 담당만 고치며, 구현 PR(`feat`·`fix`)에 테스트 파일을 넣지 않는다. 문서 공유 파일 `docs/API.md`, `docs/DATA-MODEL.md`는 각 문서 맨 위 '사용 방법'에 적힌 담당만 고친다. | C4의 변경 파일이 작성자의 담당 폴더 안에 있다. 벗어나면 리뷰어가 Approve하지 않는다 |
| 5 | **경계 데이터는 타입으로 정한다.** 프론트: `any`, `@ts-ignore`, `@ts-expect-error`를 쓰지 않는다. 모양을 모르는 값(서버 응답 등)은 `unknown`으로 받아 `typeof`·`in` 검사로 좁힌 뒤 쓰고, `as 타입` 단언으로 넘기지 않는다(`backend-connection/health.ts` 방식). 백엔드: 새 API의 요청·응답은 `dto/`의 `record`로 정의하고 `Map`을 반환하지 않는다. 요청 DTO에는 Bean Validation 애너테이션을, 컨트롤러 파라미터에는 `@Valid`를 붙인다. 기존 `HealthController`의 `Map` 응답은 예외다. | C5의 결과가 비어 있다. `unknown` 좁히기, `record`·`@Valid`는 PR 리뷰에서 확인 |
| 6 | **환경변수는 한 곳에서 읽는다.** 프론트(`healthmith-frontend/src/`): `process.env`는 `src/config/env.ts`에서만 읽고 다른 파일은 거기서 가져다 쓴다. 백엔드: `@Value`·`System.getenv`·`Environment`를 쓰지 않고 `config/`의 `@ConfigurationProperties` 클래스(`XxxProperties`)로 읽는다. 변수 이름은 프론트 `.env.example`, 백엔드 `application.properties`의 `${이름}` 자리표시자에 비밀 값 없이 남긴다. 기존 `backend-connection/page.tsx`의 직접 읽기는 테크 리드 공통 기반 PR에서 옮긴다. | C6의 결과가 비어 있다(공통 기반 PR 전까지는 `page.tsx` 한 줄만 나온다). 변수 이름 기록은 PR 리뷰에서 확인 |
| 7 | **테스트 이름과 위치** (테스트 담당 확인 필요). 기능 테스트는 스토리 번호와 `backlog.md` 인수 조건 앞 괄호의 경로 라벨을 이름에 쓴다. 번호를 새로 만들지 않는다. Vitest·Playwright: `describe("US-01 사전조사 입력")` 안에 `it("(실패·거절) 강도 0이면 오류를 표시한다")`. JUnit: `@DisplayName("US-01 (실패·거절) 강도 0이면 400을 반환한다")`. US가 없는 테스트(공용 함수 단위 테스트)는 `describe`에 대상 함수·파일 이름을 쓰고(`describe("cn")`), 기능과 무관한 기반 검사는 이름에 `smoke`를 넣는다. 위치: 프론트 `tests/unit/*.test.ts(x)`, `tests/e2e/*.spec.ts`, 백엔드 `src/test/java/` 아래 대상과 같은 패키지의 `XxxTest`. `smoke` 테스트는 루트 패키지에 둘 수 있다. | C7로 새 테스트 이름을 모두 보고, 각각 `US-xx`+라벨, 대상 이름, `smoke` 중 하나인지 PR 리뷰에서 확인 |
| 8 | **테스트 기대값은 인수 조건이 바뀔 때만 바꾼다** (테스트 담당 확인 필요). 구현에 맞추려고 기대값을 고치거나, 테스트를 지우거나, 건너뛰기(`skip`·`only`·`fixme`·`xit`·`@Disabled`)로 끄지 않는다. 바꿔야 하면 PR 본문에 근거가 된 `backlog.md` 변경을 링크한다. | 모든 PR에서 C8의 첫 명령 결과가 있으면 리뷰어가 기대값 변경 여부와 근거 링크를 확인한다. C8의 두 번째 명령 결과가 비어 있다 |


## 확인 명령

실행 저장소 루트에서 실행한다. 정규식은 macOS 기본 `grep`에서도 같게 동작하도록 `\b` 대신 POSIX 문자 클래스를 쓴다. C4·C7·C8은 먼저 `git fetch origin`을 실행한다.

```bash
# C1 — 1번 이름: 대문자·밑줄이 들어간 프론트 경로, 필드마다 붙인 @JsonProperty
git ls-files healthmith-frontend/src healthmith-frontend/tests | grep -vE '\.md$' | grep -E 'healthmith-frontend/.*[A-Z_]'
grep -rn "@JsonProperty" healthmith-backend/src/main/java

# C3 — 3번 레이어: controller가 client를 직접 가져오는 곳
grep -rnE "import (static )?tungtungball\.healthmithbackend\.client" healthmith-backend/src/main/java/tungtungball/healthmithbackend/controller

# C4 — 4번 담당 영역: 이 브랜치에서 바꾼 파일
git diff --name-only origin/main...HEAD

# C5 — 5번 타입: any·ts 주석, HealthController 밖의 Map 사용
grep -rnE "(^|[^[:alnum:]_])any([^[:alnum:]_]|$)|@ts-(ignore|expect-error)" healthmith-frontend/src healthmith-frontend/tests
grep -rln "Map<" healthmith-backend/src/main/java/tungtungball/healthmithbackend/controller | grep -v HealthController

# C6 — 6번 환경변수: env.ts 밖의 process.env, 백엔드의 직접 읽기
grep -rn "process\.env" healthmith-frontend/src | grep -v "src/config/env.ts"
grep -rnE "@Value|System\.getenv|Environment" healthmith-backend/src/main/java

# C7 — 7번 테스트 이름: 이 브랜치에서 새로 추가한 테스트 이름 줄
git diff origin/main...HEAD -- healthmith-frontend/tests healthmith-backend/src/test | grep -E '^\+(.*[^[:alnum:]_])?x?(describe|it|test)(\.[[:alpha:]]+)*\(|^\+.*@DisplayName'

# C8 — 8번 기대값: 바뀐 테스트 파일, 건너뛰기로 끈 테스트
git diff --name-only origin/main...HEAD -- healthmith-frontend/tests healthmith-backend/src/test
grep -rnE "\.(skip|only|fixme)(If)?[(.]|(^|[^[:alnum:]_.])x(it|describe|test)\(|@Disabled" healthmith-frontend/tests healthmith-backend/src/test
```

- 2026-11-02 실행 저장소 `wip/env-config`(= `chore/10-env-config`)에 위반 예시 파일을 임시로 넣어 C1·C3·C5·C6·C7·C8이 모두 잡는 것을 확인했다(GNU grep, Linux). 오탐 예시(`many`, `anyone`, `box.xit`, `textit`)는 잡지 않았다. macOS `grep`에서의 실행은 각자 확인한다.

## 담당 폴더

역할 이름은 README 역할 표를 따른다. 표에 없는 경로는 모두 공유 영역이다.

| 영역 | 폴더 | 수정할 수 있는 사람 | 역할 규칙 파일 |
| --- | --- | --- | --- |
| 공유 (공통 코드, 설정, 의존성 파일) | 루트 `.github/workflows/`, `.gitignore`, `README.md`, `CLAUDE.md`, `.claude/rules/` · `healthmith-frontend/` 루트의 설정·의존성 파일(`package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `.npmrc`, `.node-version`, `*.config.*`, `tsconfig.json`, `components.json`, `.env.example`), `public/`, `src/config/` · `healthmith-backend/`의 `build.gradle`, `settings.gradle`, `gradle/`, `gradlew*`, `src/main/java/tungtungball/healthmithbackend/config/`, `src/main/resources/application*.properties` · 루트 `supabase/`(`migrations/`의 테이블·RLS SQL, `seed.sql`의 가상 시드) · 그 밖에 표에 없는 모든 경로 | 테크 리드 (요청은 PR 댓글이나 이슈로) | `.claude/rules/shared.md` |
| 서버 | `healthmith-backend/src/main/java/tungtungball/healthmithbackend/` (`config/` 제외), `src/main/resources/` (`application*.properties` 제외) | 개발자1 | `.claude/rules/server.md` |
| 화면 | `healthmith-frontend/src/app/`, `src/components/`, `src/lib/` (`src/components/ui/`의 새 컴포넌트 추가는 3번에 따라 테크 리드) | 개발자2 | `.claude/rules/frontend.md` |
| 테스트 | `healthmith-frontend/tests/`, `healthmith-backend/src/test/java/` | 테스트 담당 | `.claude/rules/testing.md` |

## 팀이 결정할 것 (규칙 아님)

- **자동 포매터 도입**: 프론트 Prettier(`pnpm format:check`), 백엔드 Spotless(`./gradlew spotlessCheck`). 도입하면 2번의 서식 문장을 이 명령으로 바꾼다. 설치는 테크 리드가 `chore` 이슈로 공식 문서를 보고 직접 한다.
- **백엔드 CI**: 지금 CI는 프론트만 검사한다. 백엔드 `./gradlew test`를 CI에 넣을지 정한다.

## 결정 기록 (2026-11-02 팀 논의·합류)

CODE-STYLE 점검에서 나온 질문을 팀이 정한 결과다.

| # | 질문 | 결정 | 반영한 곳 |
| --- | --- | --- | --- |
| 1 | 구현 PR에 그 기능의 테스트를 넣어도 되나 | 테스트는 테스트 담당만 쓴다. 구현 PR에 테스트 파일을 넣지 않는다 | 4번, `working-agreement.md` 브랜치 이름 절 |
| 2 | 백엔드 `config/`와 `application*.properties`는 누가 맡나 | 테크 리드(공유 영역) | 담당 폴더 표, `.claude/rules/server.md` |
| 3 | shadcn 컴포넌트는 누가 추가하나 | 개발자2가 요청하고 테크 리드가 `chore` PR로 추가 | 3번, 담당 폴더 표 |
| 4 | 루트 패키지의 `HealthSmokeTest` | `smoke` 테스트는 루트 패키지에 둘 수 있다 | 7번 |
| 5 | 역할 이름과 표에 없는 경로 | README의 '테크 리드'로 통일하고 역할 규칙 파일을 대응시킨다. 표에 없는 경로는 모두 공유 영역 | 4번, 담당 폴더 표 |
| 6 | 인수 조건 번호 | 번호를 만들지 않고 `backlog.md`의 경로 라벨을 쓴다. US 없는 테스트는 대상 이름 | 7번 |
| 7 | 모듈 상수의 범위 | 바뀌지 않는 문자열·숫자만 `UPPER_SNAKE_CASE`. Next.js 예약 export는 예외 | 1번 |
| 8 | (합류) API·DB의 `snake_case` JSON 키와 1번 `camelCase`의 충돌 | JSON 키는 문서 그대로 `snake_case`. 백엔드는 Jackson 전역 설정, 프론트는 API 타입 키만 `snake_case` | 1번 |
| 9 | (합류) 테이블·RLS SQL과 시드 위치 | 실행 저장소 루트 `supabase/migrations/`, `supabase/seed.sql` (Supabase CLI 기본 구조). 공유 영역 | 담당 폴더 표 |
| 10 | (PR #34 리뷰) 표 안에 쓴 명령은 파이프를 이스케이프해야 해서 원문에서 정규식·파이프가 깨짐 | 명령을 표 밖 코드 블록(C1~C8)으로 옮기고, 위반 예시로 잡히는지 시험 | 규칙 표, 확인 명령 절 |
| 11 | (실행 저장소 #21 머지) 구현 전 테스트가 main에 있어 `./gradlew test`가 실패함 | `Us01SurveySubmissionTest`만 #16 머지 전까지 한시 예외(실패 404 허용). #16 머지 뒤 예외 삭제 | 2번 |
