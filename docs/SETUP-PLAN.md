# 프로젝트 초기화 계획과 실행 확인

- 갱신일: 2026-10-27
- 상태: 기존 계획 승인·검증 완료(사용자 확인)를 유지한다. 이번 보완은 실제 코드·공식 자료·실행 기록의 연결이며 전원 검토나 개인별 Mac 실행을 새로 확인했다는 뜻이 아니다.
- 설계 근거: [STACK](STACK.md), [PRD](PRD.md), [MVP 범위](decisions/mvp-scope.md).
- 코드 근거: [실행 저장소 b030df9](https://github.com/TungTungBall/tungtungball-dev/tree/b030df968de12c07a26585cf517a638ceca06401). 이후 파일이 바뀌면 선언·실행 기록도 함께 확인한다.

범위는 실행되는 최소 구조다. 이미 만든 프로젝트에 생성기를 다시 실행하거나 PRD의 실제 기능을 추가하지 않는다. 설치·최초 초기화는 학생이 공식 문서를 보고 직접 하는 수업 절차를 따른다. 기록에 없는 학생의 직접 실행을 만들어 적지 않는다. 비밀 값은 공유하지 않는다.

이 문서는 문서 저장소에 두고 코드는 별도 실행 저장소에서 관리한다. 후속 전체 진행 요청에 따라 5·6절에도 본인 기기의 실제 실행 결과와 팀원별 자료 미제공 상태를 취합했다. 다른 팀원의 구체적인 결과는 실제 자료를 받은 뒤 갱신한다.

## 1. 사용할 기술과 버전

- 프론트 선언과 잠금 파일: [package.json](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/package.json), [pnpm-lock.yaml](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/pnpm-lock.yaml). 직접 의존성의 specifier와 lockfile importer를 대조했다.
- 백엔드: [build.gradle](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/build.gradle), [wrapper 설정](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/gradle/wrapper/gradle-wrapper.properties), `./gradlew dependencies --configuration testRuntimeClasspath --no-daemon --console=plain`의 실제 결과를 대조했다.
- 아래 조회일은 모두 2026-10-27이다. 확인 방식은 파일·공식 자료 조회이며 학생 개인별 직접 확인의 이름·날짜를 대신하지 않는다. 최신 버전과 프로젝트가 선택한 버전은 구분하며 자동으로 업데이트하지 않는다.
- npm 최신 안정판은 공식 registry의 각 패키지 `latest` 태그 기준이다. 예: [Next.js](https://registry.npmjs.org/next/latest), [pnpm](https://registry.npmjs.org/pnpm/latest), [TypeScript](https://registry.npmjs.org/typescript/latest).

| 기술 | 프로젝트 버전·선언 | 조회한 안정 버전 | 호환성·현재 근거 | 공식 문서·확인한 절 |
| --- | --- | --- | --- | --- |
| Node.js | engines `24.x`, `.node-version` `24.20.0`. 기존 Windows 기록도 24.20.0 | 24계열 LTS `24.22.1` | `@types/node` 24.19.2는 런타임 버전이 아니다. 이번 Mac 검사도 고정된 Node 24.20.0으로 수행했다 | [배포 목록](https://nodejs.org/dist/index.json), [Next 설치 — System requirements](https://nextjs.org/docs/app/getting-started/installation#system-requirements) |
| pnpm | `11.25.0` | `12.15.0` | packageManager·engines가 고정한다. 이번 Mac 검사도 고정된 11.25.0으로 수행했다 | [설치 — Compatibility](https://pnpm.io/installation), [install — frozen-lockfile](https://pnpm.io/cli/install#--frozen-lockfile) |
| Next.js | `16.4.3` | `16.4.3` | App Router. Node 요구값 `>=20.9.0`, eslint-config-next도 16.4.3 | [CLI — dev, build, start, typegen](https://nextjs.org/docs/app/api-reference/cli/next) |
| React / React DOM | `19.3.0` / `19.3.0` | `19.3.1` / `19.3.1` | 선언·lockfile 일치. 최신 패치로 이번에 올리지 않는다 | [기존 프로젝트에 React 추가](https://react.dev/learn/add-react-to-an-existing-project) |
| TypeScript | `5.9.3` | `7.0.2` | 기존 빌드·타입 검사 결과는 선택한 5.9.3 기준 | [tsconfig — noEmit](https://www.typescriptlang.org/tsconfig/noEmit.html) |
| Tailwind CSS | `4.3.3`, `@tailwindcss/turbopack` `4.3.3` | `4.3.3` | 생성기의 Turbopack 구성을 유지한다. 별도 PostCSS 구성을 중복 추가하지 않는다 | [Next.js 설치 가이드](https://tailwindcss.com/docs/installation/framework-guides/nextjs), 기존 [초기화 기록](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/docs/setup-log.md#계획과-실제의-차이제약) |
| ESLint | `9.39.5`, eslint-config-next `16.4.3` | `10.13.0` | 9계열 지원 종료. 기존 기록상 하위 플러그인의 10 미지원으로 유지한 조합이며 갱신은 별도 작업 | [Version Support — Current Release Lines](https://eslint.org/version-support/) |
| Vitest | `5.0.5` | `5.0.5` | Node 요구값 `^22.12.0` 또는 `^24.0.0` 또는 `>=26.0.0`. 현재 Node 24 선택과 맞는다 | [시작 — Writing Tests](https://vitest.dev/guide/), [공식 패키지 메타데이터](https://registry.npmjs.org/vitest/5.0.5) |
| Playwright | `@playwright/test` `1.64.1` | `1.64.1` | 설정·테스트 파일이 있으며 Chromium 데스크톱·모바일 2프로젝트. 모바일은 에뮬레이션 | [브라우저 설치](https://playwright.dev/docs/browsers), [Web server](https://playwright.dev/docs/test-webserver) |
| shadcn/ui | CLI `4.22.1` | `4.22.1` | components.json·button.tsx·기본 테마가 있다. 패키지 등록뿐인 상태가 아니다 | [Next.js — Existing Project](https://ui.shadcn.com/docs/installation/next) |
| UI 보조 패키지 | base-ui 1.9.0, cva 0.7.1, cn 0.5.0, lucide-react 1.61.0, tw-animate-css 1.4.0 | 각 선택 버전과 동일, lucide-react만 1.62.0 | button.tsx가 base-ui·cva·cn을 사용한다. cn은 클래스 합성과 충돌 정리 유틸리티이며 기존 단위 검사 2개가 있다. 각 패키지의 사용 여부를 동일하게 단정하지 않는다 | [실제 버튼 소스](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/src/components/ui/button.tsx), [단위 검사](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/tests/unit/utils.test.ts) |
| JDK | toolchain `21`, 이 Mac 실행 `21.0.11` | Temurin `21.0.13+9` (21계열) | 기존 JDK 21로 실행했고 최신 패치로 임의 변경하지 않았다 | [Spring Boot — System Requirements](https://docs.spring.io/spring-boot/system-requirements.html), [Temurin 21 공식 배포](https://github.com/adoptium/temurin21-binaries/releases/tag/jdk-21.0.13+9) |
| Spring Boot / WebFlux | `4.1.2` / Spring Framework `7.0.10` | 공식 현재 문서 `4.1.2` / `7.0.10` | Boot는 Java 17 이상·Gradle 8.14 이상 또는 9.x 지원. 프로젝트는 JDK 21·Gradle 9.8.2 사용 | [System Requirements](https://docs.spring.io/spring-boot/system-requirements.html), [WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html) |
| Gradle Wrapper | `9.8.2` | `9.8.2` | 저장소 wrapper 사용. 시스템 Gradle 설치가 필요하지 않다 | [Wrapper — Using the Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html#sec:using_wrapper), [공식 현재 버전](https://services.gradle.org/versions/current) |
| JUnit Jupiter / Platform | 실제 해석 `6.0.3` | `6.1.3` | STACK의 JUnit 5 표기와 차이가 있다. Boot 의존성 관리를 따르며 임의 다운그레이드하지 않는다 | [Boot 테스트 — Testing With a Running Server](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html#testing.spring-boot-applications.with-running-server), [Maven 메타데이터](https://repo.maven.apache.org/maven2/org/junit/jupiter/junit-jupiter/maven-metadata.xml) |
| Reactor Test | 실제 해석 `3.8.8` | `3.8.8` (RC 제외) | Boot가 관리한다. 현재 health 스모크가 Reactor Test API로 별도 시나리오를 검증하는 것은 아니다 | [Reactor testing](https://projectreactor.io/docs/core/release/reference/testing.html), [Maven 메타데이터](https://repo.maven.apache.org/maven2/io/projectreactor/reactor-test/maven-metadata.xml) |
| WebTestClient | spring-test `7.0.10` | Framework 현재 `7.0.10` | `HealthSmokeTest`에서 실제 서버에 연결해 사용한다 | [WebTestClient — Bind to Server, JSON Content](https://docs.spring.io/spring-framework/reference/testing/webtestclient.html) |

## 2. 폴더 구조와 담당 영역

```text
tungtungball/                         문서 저장소
├── docs/                             PRD·스택·초기화 계획·팀 기록
├── logs/daily/                       개인 일지
├── CLAUDE.md                         공통 지침 수정안
└── .claude/rules/                    역할별 규칙 수정안

tungtungball-dev/                     별도 실행 저장소
├── .github/workflows/frontend.yml    프론트 CI
├── healthmith-frontend/
│   ├── src/app/                      시작·backend-connection 화면
│   ├── src/components/ui/            기본 버튼
│   ├── src/lib/                      UI 유틸리티
│   ├── tests/unit/                   Vitest 2개
│   ├── tests/e2e/                    기본 화면 스모크, 2기기 설정
│   ├── package.json·pnpm-lock.yaml
│   └── docs/                          기존 Windows 기록·추가 Mac 실행 기록
└── healthmith-backend/
    ├── src/main/java/.../            시작점·HealthController·SecurityConfig
    ├── src/main/resources/           application.properties
    ├── src/test/java/.../            contextLoads·HealthSmokeTest
    ├── build.gradle·gradlew          JDK 21·Gradle wrapper
    └── README.md                     Mac 스모크 실행 기록
```

두 저장소의 로컬 배치 관계는 고정하지 않는다. 위 구조는 각 저장소 루트 기준이며 코드를 문서 저장소로 옮기는 계획이 아니다.

| 역할 | 맡는 영역 (실행 저장소 기준) | 현재 뼈대 |
| --- | --- | --- |
| 공유 기반 | 루트 설정·ignore·공통 README, 각 프로젝트 의존성·lockfile·빌드·테스트 설정 | 기존 설정 유지, 실제 실행 방법 기록 |
| 서버 | `healthmith-backend/src/main/` | WebFlux 시작점, 인증 없는 GET /health |
| 화면 | `healthmith-frontend/src/app/`, `src/components/`, `src/lib/` | 기본 화면, 서버 측 health 연결 확인 |
| 테스트·실행 | `healthmith-frontend/tests/`, `healthmith-backend/src/test/` | 프론트 단위·기본 화면 E2E, 실제 서버 health 스모크 |
| 정리 담당 | 문서 저장소의 문서 지도·초기화 계획 5·6절·PR 취합 | 각자의 실제 기록 취합 |

## 3. 설치와 실행 방법 (Mac)

아래 위치는 모두 실행 저장소 기준이다. 최초 설치·생성 기록, 이미 정의된 재현 명령, 실제 확인 결과를 나눠 읽는다. 버전·환경을 확인한 뒤 학생이 설치하며 생성기를 다시 실행하지 않는다.

| 단계 | 명령·안내 | 실행 위치 | 근거와 실제 기록 |
| --- | --- | --- | --- |
| Node·pnpm 준비 | 고정값 Node 24.20.0·pnpm 11.25.0 준비, 공식 체크섬 대조 후 사용 | — | [Node 설치](https://nodejs.org/en/download), [pnpm 설치](https://pnpm.io/installation). 이 Mac의 준비·실행 결과는 아래 Mac 기록에 연결 |
| 프론트 최초 생성 | create-next-app 16.4.3으로 이미 생성됨. 다시 실행하지 않는다 | 실행 저장소 루트 | [기존 명령·결과](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/docs/setup-log.md#실행한-초기화설치-명령과-결과). 학생 직접 생성 기록은 미제공 |
| 프론트 의존성 복원 | `pnpm install --frozen-lockfile` | `healthmith-frontend/` | [pnpm — frozen-lockfile](https://pnpm.io/cli/install#--frozen-lockfile). Mac 설치 성공. 기존 Windows·Linux CI 결과도 있음 |
| 프론트 개발 | `pnpm dev` | 같은 폴더 | [Next CLI — dev](https://nextjs.org/docs/app/api-reference/cli/next#next-dev-options). Mac·기존 Windows 실행 성공, 포트 3000 |
| 프론트 빌드·운영 | `pnpm build`, 이후 `pnpm start` | 같은 폴더 | [Next CLI — build, start](https://nextjs.org/docs/app/api-reference/cli/next). Mac·기존 Windows·Linux CI 빌드/E2E 서버 시작 성공 |
| 단위 테스트 | `pnpm test:unit` | 같은 폴더 | [Vitest — Writing Tests](https://vitest.dev/guide/). Mac·기존 Windows 각각 2개 통과, Linux CI 성공 |
| Chromium 준비 | `pnpm exec playwright install chromium` | 같은 폴더 | [Playwright — Browsers](https://playwright.dev/docs/browsers). Mac·기존 Windows 설치 성공. CI는 `--with-deps chromium` 사용 |
| E2E | `pnpm build`, 이후 `pnpm test:e2e` | 같은 폴더 | [Web server](https://playwright.dev/docs/test-webserver). Mac·기존 Windows에서 데스크톱·모바일 에뮬레이션 각각 2개 통과. 3000을 다른 서버가 쓰고 있으면 실패하도록 구성됨 |
| 린트·타입 | `pnpm lint`, `pnpm typecheck` | 같은 폴더 | [Next CLI — typegen](https://nextjs.org/docs/app/api-reference/cli/next#next-typegen-options), [ESLint CLI](https://eslint.org/docs/latest/use/command-line-interface). Mac·기존 Windows·Linux CI 성공 |
| JDK·wrapper 준비 | JDK 21, 저장소 `gradlew` 사용 | `healthmith-backend/` | [Boot 요구사항](https://docs.spring.io/spring-boot/system-requirements.html), [Wrapper 사용](https://docs.gradle.org/current/userguide/gradle_wrapper.html#sec:using_wrapper). 이 Mac은 기존 JDK 21.0.11 사용 |
| 백엔드 최초 생성 | 기존 프로젝트 사용. 최초 생성 명령·학생 직접 기록은 미제공 | 실행 저장소 루트 | 현재 build.gradle·wrapper·시작점이 존재함을 확인. 생성 명령은 추정하지 않음 |
| 백엔드 실행 | `./gradlew bootRun --no-daemon --console=plain` | `healthmith-backend/` | [Boot — Running your Application](https://docs.spring.io/spring-boot/gradle-plugin/running.html). 이 Mac에서 서버 시작·health 응답 확인 후 종료 |
| 백엔드 전체 테스트 | `./gradlew test --no-daemon --console=plain` | 같은 폴더 | [Boot 테스트](https://docs.spring.io/spring-boot/reference/testing/spring-boot-applications.html). 이 Mac 2개 통과, 0실패 |
| 백엔드 스모크 | `./gradlew test --tests 'tungtungball.healthmithbackend.HealthSmokeTest' --no-daemon --console=plain` | 같은 폴더 | 실제 서버·보안 필터를 거쳐 HTTP 200·JSON·UP 확인. 이 Mac 1개 통과 |
| 백엔드 의존성 대조 | `./gradlew dependencies --configuration testRuntimeClasspath --no-daemon --console=plain` | 같은 폴더 | [Gradle 의존성 조회](https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html). 실제 JUnit·Reactor·WebTestClient 버전 확인 |
| 포맷 | 전용 포맷 스크립트·백엔드 린트 태스크는 구성되지 않음 | — | `pnpm lint`를 포맷 검사 전체 통과로 적지 않음 |

- 포트: 프론트 **3000**, 백엔드 기본 **8080**. **5000은 쓰지 않는다**. health 스모크는 임의 포트를 사용하므로 실행 중인 개발 서버를 대체하지 않는다.
- 현재 환경변수 이름: `BACKEND_API_URL`(Next.js 서버 전용·선택). 미설정이면 코드의 로컬 백엔드 기본 주소를 사용한다. Gemini·Supabase·JWT·CORS 변수는 현재 뼈대에 없으므로 새 이름을 만들지 않는다.
- 성공 기준: 시작 화면에 `헬스미스`·기본 문구·비활성 `준비 완료` 버튼이 보인다. 백엔드는 인증 없이 GET /health → HTTP 200과 JSON `status: UP`이다. 연결 화면은 이 조건을 만족할 때 `연결 성공`을 표시하도록 구현돼 있다.
- **검증 근거**: [추가 Mac 실행·실제 Spring 연결 기록](https://github.com/TungTungBall/tungtungball-dev/blob/f8212bec91073ac041b559307adef7e818f0fbb6/healthmith-frontend/docs/mac-verification-2026-10-27.md), [프론트 기존 Windows 기록](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-frontend/docs/setup-log.md), [프론트 Linux CI](https://github.com/TungTungBall/tungtungball-dev/actions/runs/40507293295), [백엔드 Mac 기록](https://github.com/TungTungBall/tungtungball-dev/blob/b030df9/healthmith-backend/README.md#실행-확인). 실행 저장소 PR의 최신 커밋 f8212be에서 Linux CI도 성공했다. 기기별 직접 실행·팀원 검토·병합 상태는 각각 별도로 확인한다.
- 이번 추가 실행은 Mac의 프론트 의존성 복원·린트·타입·단위 2개·빌드·Chromium 준비·E2E 2개와 실제 Next 개발 서버·Spring 서버 연결이다. 연결 성공·재확인·시작 화면 복귀·모바일 표시·서버 종료 후 실패 표시를 확인했다. 백엔드 테스트는 같은 코드에 대해 앞서 수행한 2개 통과 기록을 연결한다. 팀원별 별도 기기 실행을 대신하지 않는다.
- 기본 HTTP Basic 보안 설정과 공개 health만 있다. Supabase JWT·RLS, Gemini·DTO 검증, 브라우저 CORS와 원격 호스팅의 실행 성공은 이 결과로 확인되지 않는다.

## 4. 이번에 하는 것과 하지 않는 것

| 이번에 한다·이미 있는 뼈대 | 이번에 하지 않는다 |
| --- | --- |
| 두 저장소의 실제 위치·의존성·명령·실행 결과 연결 | 프로젝트 재생성·코드 저장소를 문서 저장소로 이동 |
| 기본 화면·shadcn 버튼·health 연결 확인 화면의 현재 상태 기록 | 사전조사·게임·카메라·설문 등 실제 제품 기능 추가 |
| 서버 시작점·공개 health·기존 보안 설정 확인 | 인증·DB·Gemini·배포까지 구현됐다고 기록 |
| 기존 Vitest·Playwright와 백엔드 스모크 결과 연결 | 기존 인수 조건 수정·기능별 검사 작성 |
| 공통 Claude 지침과 개인의 실제 판단 기록 | 팀원 5명의 검토·Mac 실행·Approve 대리 작성 |

## 5. 계획 수정 요청 (취합)

| 수정 요청한 내용 | 반영 / 보류 / 반영하지 않음 | 이유 |
| --- | --- | --- |
| 계획 승인 및 검증 완료 상태 반영 | 반영 | 사용자가 승인과 검증이 모두 끝났음을 확인함. 구체적인 값·로그는 제공된 범위만 기록함 |
| 실제 실행 저장소 경로·버전·명령과 검증 근거 연결 | 반영 | 실행 저장소의 선언·잠금 파일·의존성과 실제 기록을 대조함 |
| 문서 지도와 개인별 실행 자료 취합까지 진행 | 반영 | 사용자 전체 진행 요청에 따라 이 기기의 실제 결과와 다른 팀원의 자료 미제공을 구분해 기록함 |

## 6. 실행 확인 (개인별 자료 취합)

- 기존 종합 상태인 **검증 완료(사용자 확인)**는 유지한다. 이번에 구체적인 자료를 추가한 것은 이형민 요청으로 이 Mac에서 실행한 결과다.
- 이형민 행은 사용자 요청에 따른 도구 실행 기록이다. 학생이 직접 수행한 최초 생성·각 팀원의 별도 Mac 실행·검토·승인과 구분한다. 다른 4명의 자료 미제공은 실패나 미실행을 뜻하지 않는다.

| 이름 | macOS 버전·칩 | 설치 | 기본 실행 | 테스트 명령 | 남은 문제 |
| --- | --- | --- | --- | --- | --- |
| 이형민 | macOS 15.1.1·Apple M1 Pro·arm64 | Node 24.20.0·pnpm 11.25.0, frozen-lockfile 복원 성공. 기존 JDK 21.0.11 사용 | Next dev·Spring health·실제 연결 성공, 서버 종료 시 실패 표시 확인 | pnpm lint·typecheck·build 성공, test:unit 2개·test:e2e 2개 통과. 백엔드 gradlew test 2개 기존 기록 연결 | 최초 생성의 학생 직접 기록은 미제공. 이 행은 위임 실행 근거 |
| 강태은 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 실제 환경·명령·결과 전달 필요 |
| 정현태 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 실제 환경·명령·결과 전달 필요 |
| 윤재준 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 실제 환경·명령·결과 전달 필요 |
| 양정우 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 개인 자료 미제공 | 실제 환경·명령·결과 전달 필요 |

개인 결과를 보낼 때는 macOS·칩, node·pnpm·Java 버전, 실행한 설치·개발·테스트 명령과 결과를 함께 적는다. 실패한 경우 오류 메시지도 전달한다. 비밀 값은 보내지 않는다.

## 7. 계획과 실제의 차이

| 계획·이전 기록 | 실제 확인한 내용 | 처리 |
| --- | --- | --- |
| 계획 승인·검증 완료라는 사용자 확인만 기록 | 실행 저장소·파일·기존 Windows 로그·Linux CI·Mac 백엔드 결과를 연결 | 승인 상태를 유지하고 근거를 보완. 후속 요청에 따라 본인 실행 결과와 미제공 상태 취합 |
| 코드의 최종 위치 미정, 문서 저장소 밖 임시 작업 폴더로 표현 | 별도 저장소 tungtungball-dev에 healthmith-frontend·healthmith-backend가 있음 | 2절과 공통 실행 안내에 실제 위치 기록 |
| 백엔드 버전·경로·명령 기록 미제공 | JDK 21·Boot 4.1.2·WebFlux 7.0.10·Gradle 9.8.2, bootRun·test·GET /health 확인 | 1·3절에 선언과 실제 결과 연결 |
| Playwright·shadcn은 패키지 등록만 확인 | 설정·테스트·버튼·테마가 존재하고 프론트 CI도 성공 | 실제 구현된 기본 뼈대를 기록. 제품 기능 완료로 확대하지 않음 |
| STACK의 백엔드 테스트 표기는 JUnit 5 | 실제 testRuntimeClasspath는 Jupiter·Platform 6.0.3 | 기술 문서를 임의로 바꾸거나 의존성을 내리지 않음. 버전 표기 정합성은 팀 검토 항목 |
| 기술 선택에 Gemini·Supabase·JWT·CORS·배포가 포함됨 | 현재 코드는 health와 서버 측 연결 확인까지 | 선택한 기술과 이번 구현 범위를 구분. 제품 연동은 후속 이슈 |
| 프론트 Mac·실제 Spring 연결은 확인 전 | 고정 버전 설치·전체 검사와 실제 연결 성공/서버 중단 표시 확인 | Mac 실행 기록과 6절에 구체적 근거 연결 |
| 초기 지침은 실행·테스트 전체를 미구성으로 안내 | 코드 저장소에 앱·검사·프론트 CI가 있음 | 두 저장소의 실제 명령으로 수정하며 전원 지침 검토는 별도 |
