# US-01 구현 계획

- 작성일: 2026-11-02
- 갱신일: 2026-11-03
- 상태: PM이 제시한 6단계 진행 순서를 반영했다. JWT·SQL·JWT smoke는 병합됐고, 기능 테스트의 인증 변경·저장 API·로그인 세션·화면 연결은 후속 작업이다. 역할별 현재 담당자는 [roles.md](../team/roles.md#현재-확인된-역할)를 따른다.
- 범위와 정책: [첫 기능](first-feature.md)의 PM 결정과 1절을 따른다.
- 검토 근거·실제 기존 검사: [모의 검토](us01-role-review.md).
- 기능별 확인 방법: 테스트 담당이 main에 반영한 [테스트 시나리오](us01-test-scenarios.md). 11월 2일 모의 검토와 실제 테스트 담당의 작성·실행 기록을 구분한다.

## PM 진행 범위

2026-11-03 PM이 문서·저장 API·임시 화면·테스트 인증·로그인 세션을 병렬로 준비하고, 테스트 → API → 실제 화면 연결 → 회귀 검사 → 5명 실행 → 문서 마무리 순으로 통합하도록 요청했다. 이슈의 somonox는 관리 계정이다. 실제 역할 배정은 roles.md의 이름·계정을 따르며 이슈 관리 계정만으로 구현자를 판단하지 않는다.

| 실행 작업 | 담당 역할·관리 계정 | 선행 조건 | 지금 진행할 수 있는 범위 |
| --- | --- | --- | --- |
| [실행 #15 — 공유 인증·DB·세션](https://github.com/TungTungBall/tungtungball-dev/issues/15) | 테크 리드 / somonox 관리 | 실제 외부 연동에는 Supabase 프로젝트·서명/issuer·테스트 계정·로컬 비밀 설정 필요 | JWT·SQL·JWT smoke 병합 확인. 다음 작업은 로그인 세션과 실제 Supabase 적용·검사 |
| [실행 #16 — 저장 API](https://github.com/TungTungBall/tungtungball-dev/issues/16) | 개발자1 / somonox 관리 | 실제 JWT·DB 연결은 #15 필요 | [API PR #27](https://github.com/TungTungBall/tungtungball-dev/pull/27) Draft 작성됨. 실제 연결은 #15 결과 확인 후 |
| [실행 #17 — 사전조사 화면](https://github.com/TungTungBall/tungtungball-dev/issues/17) | 개발자2 / somonox 관리 | 실제 세션은 #15, 실제 제출은 #16 필요 | [퍼블리싱 PR #26](https://github.com/TungTungBall/tungtungball-dev/pull/26) 작성됨. 입력·상태 표시와 임시 응답의 위치를 실제 연결과 구분 |
| [실행 #18 — 기능 테스트](https://github.com/TungTungBall/tungtungball-dev/issues/18) | 테스트 담당 / somonox 관리 | 실제 통합은 #15·16·17 필요 | [테스트 PR #28](https://github.com/TungTungBall/tungtungball-dev/pull/28) Draft 작성됨. PR #21의 18개 테스트·mockJwt() 변경을 대조하고 실제 결과 확인 |

이번 진행안은 서버 전용 세션·전달 함수를 거쳐 Spring 업무 API를 호출한다. 사전조사 부위의 현행 허용값은 상체·하체·허리다. `기타`를 제공할지는 개발자1·2가 함께 결정하고 관련 문서를 맞춘다. 결론 전에는 한쪽 화면·서버만 선택지를 늘리지 않는다. 추가 프로젝트 MCP는 연결하지 않는다.

### 현재 PR 작성자와 담당 인계

2026-11-03 PM이 알려준 현재 역할과 GitHub의 PR 작성자는 다음처럼 다르다. 아래는 확인해야 할 인계 항목이며 인계·담당자 변경이 이미 끝났다는 기록은 아니다. 기존 PR의 작성자나 커밋 명의를 바꾸지 않는다.

| 작업 | 현재 역할표의 담당 | 진행 중인 PR 작성자 | 인계 때 확인할 것 |
| --- | --- | --- | --- |
| #16 저장 API·DATA-MODEL | 개발자1 양정우 | API #27 윤재준 · fruitman200912 | 작성한 API·검사·계약 수정 내역, 남은 오류와 실제 후속 작업자 |
| #17 화면 | 개발자2 윤재준 | 화면 #26 양정우 · dmddo3283-yang | 화면·임시 응답 위치, 세션·API 연결 경계, 실제 후속 작업자 |
| #18 기능 테스트 | 테스트 담당 강태은 | 테스트 #28 윤재준 · fruitman200912 | mockJwt 변경 범위·실행한 코드/테스트 조합·결과와 후속 검사 담당 |

입력·응답 검사와 실제 계정 연결은 나눠 진행한다. 테스트 담당은 main에 시나리오 12개와 Windows에서 API 테스트 18개가 404로 실패한 기록을 남겼다. 이 기록은 구현 전 기준이며 현재 JWT 설정에 맞춘 인증 교체와 재실행이 필요하다. 기존 기반 검사·기능 테스트·실제 외부 연결은 [첫 기능 기록](first-feature.md#6-pm의-오늘-결과-취합)에서 각각 확인한다.

## 현재 있는 것과 만들 것

실행 저장소 [c1fa623](https://github.com/TungTungBall/tungtungball-dev/tree/c1fa6239dfd58f061c344b9bcf8d4b61f74e9f63) 기준이다. 아래 새 경로는 모두 실행 저장소 기준이며 제안 경로와 실제 있는 파일을 구분한다.

| 영역 | 현재 있는 것 | 이번에 필요한 것 |
| --- | --- | --- |
| 공통 | env.ts, SupabaseProperties·supabaseWebClient, 엄격한 Jackson·오류 처리·CORS·401, JWT 검증 코드, SQL 2개·가상 시드 | 로그인 사용자 세션, 실제 Supabase 적용·사용자 A/B 저장·권한 검사 |
| 서버 | GET /health | POST /api/survey-submissions의 DTO·검사·저장·응답 |
| 화면 | 시작 화면, /backend-connection | /survey의 몸 상태·우선 부위·목적·강도 입력과 저장 결과 |
| 테스트 | 기존 기반 검사와 병합된 JWT smoke. PR #21에 기능 테스트 초안 18개 | mockJwt()로 인증 변경 후 API 검사, 화면·실제 저장·통합 검사·오류 주입 시험 |

## 적용할 계약

- 기본은 현재 [API](../API.md)·[데이터](../DATA-MODEL.md)다. API 보완 [PR #36](https://github.com/TungTungBall/tungtungball/pull/36)은 문서 main에 병합됐다. 개발자1은 저장 API 구현 전에 DATA-MODEL과 병합 SQL의 생성 값·쓰기 권한 차이를 맞춘다.
- 현행 부위는 상체·하체·허리, 목적은 기존 5가지, 강도는 1~10이다. 자유 입력 원문과 우선 부위 순서를 보존한다. `기타` 결정은 개발자1·2의 공동 작업이며 US-07의 운동 후 통증 응답과 구분한다.
- 실행 SQL의 id·created_at은 DB 기본값으로 생성되며 사용자 JWT로 INSERT할 때 이 두 컬럼을 직접 지정하지 않는다. 서버는 검증한 사용자 식별자와 입력·prepared를 저장하고 반환 행을 사용한다. 개발자1이 DATA-MODEL·API 설명과 대조한 커밋을 #16에 연결한다.
- 성공은 새 제출 한 건과 prepared 표시까지다. 저장 이후 자동 LLM·큐·초안 생성·화면 이동·게임 시작을 추가하지 않는다.
- 타입·누락·추가 필드·부위 충돌 검사를 통과하기 전에는 저장하지 않는다. 요청 소유자는 검증한 JWT에서만 정한다.

## 1. 테크 리드 — 공유 인증·DB 준비

[JWT #22](https://github.com/TungTungBall/tungtungball-dev/pull/22)·[SQL #23](https://github.com/TungTungBall/tungtungball-dev/pull/23)·[JWT smoke #24](https://github.com/TungTungBall/tungtungball-dev/pull/24)는 기준 main에 병합됐다. 아래 인증·SQL 항목은 현재 구현과 실제 프로젝트에서 대조할 확인 항목이다. 로그인 세션과 실제 Supabase 검증은 별도다.

| 수정할 곳 | 할 일 | 끝났는지 확인할 근거 |
| --- | --- | --- |
| healthmith-backend/build.gradle | 현재 선택한 Boot·Security에 맞는 JWT Resource Server 의존성 추가. 기존 버전·lock·프론트 패키지를 함께 갱신하지 않음 | 의존성 차이와 필요한 이유, Gradle 검사 |
| healthmith-backend/src/main/java/tungtungball/healthmithbackend/config/SecurityConfig.java·새 JWT 설정 | 실제 프로젝트의 issuer·키·서명 방식에 맞춰 JWT 검증. health 공개와 JSON 401을 유지 | 유효·누락·만료·다른 발급자·변조 토큰 검사. 시험용 인증과 실제 발급 토큰을 구분 |
| healthmith-backend/src/main/resources/application.properties | JWT 등 새 설정은 이름·자리표시자로 기록. 기존 Supabase 설정 재사용 | 실제 비밀 값 없는 설정 차이와 미설정 시 동작 |
| supabase/migrations/의 기존 SQL 2개 | 20261103000000_create_survey_submissions.sql과 20261103010000_restrict_survey_submission_columns.sql을 순서대로 적용. 테이블·JSON 제약·RLS·최소 컬럼 권한 확인 | 빈 환경 적용, 유효/무효 INSERT, A/B 사용자 접근 결과. 직접 Data API 접근과 id·created_at 직접 지정 거절도 검사 |
| supabase/seed.sql | 실제 사용자 정보를 쓰지 않는 가상 시드. auth.users와 FK가 있으면 테스트 계정 준비 절차를 분리 | 시드 전제·초기화 명령과 실제 결과. 문서 UUID만 넣고 실제 계정이 있다고 가정하지 않음 |
| healthmith-frontend/src/config/의 서버 전용 인증 진입점, env.ts·필요한 설정/의존성 | 현재 없는 Supabase 사용자 세션을 준비. 인증된 세션의 액세스 토큰을 서버 전달 함수에서 사용 | 토큰 미확보·무효 세션 거절, 비밀 값·서버 주소의 클라이언트 유출 없음 |

실제 프로젝트 정보·계정 준비·허용 출처가 없으면 값을 만들어 넣지 않는다. 이 경우 외부 연동 검사는 미실행으로 남기고 순수 입력·응답 검사부터 진행한다. 계정 삭제·보관 기간·자유 입력 길이·요청 크기는 아직 미정이다. 첫 저장 계약에 없는 정책을 SQL에 임의로 확정하지 않는다.

## 2. 개발자1 — 서버

아래 Java 경로는 healthmith-backend/src/main/java/tungtungball/healthmithbackend/ 기준이다.

| 새 파일·영역 | 구현할 내용 |
| --- | --- |
| dto/SurveySubmissionRequest.java·SurveyAnswers.java와 중첩 record | 필수 키·중첩 필수 객체·타입을 표현하고 @Valid·필수/범위 검사 적용. customText는 목적에 따라 null을 허용하되 키 누락과 구분 |
| dto/SurveySubmissionResponse.java·저장 행 record | 외부 응답은 id·answers·generationRequestStatus·createdAt만. 내부 저장 행에는 userId를 별도로 포함 |
| service/SurveySubmissionService.java | 목적·배열·제약 유무·충돌 검사 → 검증한 사용자·입력·prepared로 한 INSERT → DB 기본값을 포함한 반환 행 확인. 값을 자동 수정하거나 LLM 호출하지 않음 |
| client/SurveySubmissionClient.java | 기존 supabaseWebClient에 요청별 사용자 JWT를 전달. 저장 결과의 필수 필드와 한 행 반환 여부 확인, DB 실패를 SAVE_FAILED로 변환 |
| controller/SurveySubmissionController.java | POST 경로·@Valid·@ApiInputErrorCode("INVALID_SURVEY")·201 응답. 검증된 인증 주체를 서비스로 전달. client 직접 호출 없음 |

요청 처리 경로에 block()을 넣지 않는다. 입력 오류는 기존 ApiException·ApiFieldError와 공통 핸들러를 사용한다. 업무 규칙 오류의 field는 실제 JSON 경로로 지정한다. 입력 전체·JWT·DB 내부 오류를 사용자 응답에 넣지 않는다.

## 3. 개발자2 — 화면

이번 화면의 진행안은 브라우저 → 서버 전용 Server Function → Spring POST → Supabase 저장 흐름이다. Server Function은 인증된 세션 확인·전달·응답 검사만 맡고, DB 저장·최종 입력/소유권 검사는 Spring이 맡는다. [Next.js Server Function 문서](https://nextjs.org/docs/app/api-reference/directives/use-server)의 인증·권한 확인 원칙을 따른다.

아래 경로는 healthmith-frontend/ 기준이다.

| 새 파일·영역 | 구현할 내용 |
| --- | --- |
| src/app/survey/page.tsx | /survey 진입, 서버 전용 인증 경계와 화면 연결. 자동으로 게임에 진입하지 않음 |
| src/app/survey/survey-form.tsx | M02~M03 입력. 신체 제약·우선 부위 별도 상태, 목적 5개·강도 입력, 레이블·키보드 조작·오류 안내 |
| src/app/survey/types.ts | 요청·응답의 JSON 경계 키는 snake_case. UI 상태·함수·변수는 camelCase |
| src/app/survey/validation.ts | 화면 입력 검사와 충돌 안내. 강도 문자열을 검사한 뒤 숫자로 만들며 누락을 0·기본 강도로 채우지 않음. 자유 입력 원문 유지 |
| src/app/survey/response.ts | unknown인 응답의 구조·코드 검사. 잘못된 201 본문을 저장 성공으로 표시하지 않음 |
| src/app/survey/actions.ts·submit.ts | 서버 전용 제출 진입점과 Spring 호출. 기존 env.ts에서 주소를 읽고 검증된 사용자 토큰 전달. 주소·토큰을 응답이나 로그에 넣지 않음 |
| 기존 토큰 연결이 필요한 CSS·공통 UI | DESIGN의 토큰을 사용. 전역 CSS·공통 컴포넌트 수정이나 새 shadcn 도입은 공유 기반 변경으로 분리 |

| 상황 | 화면 표시·유지할 것 |
| --- | --- |
| 미입력·수정 중 | 라벨·입력값·부위 순서 표시. 제약 부위와 우선 부위를 합치지 않음 |
| 제출 중 | 저장 중 안내. 임시 응답을 저장 성공으로 표시하지 않음 |
| 201과 유효한 응답 | 사전조사 저장 성공. 초안 생성·게임 시작 성공으로 표현하지 않음 |
| 400 | 입력을 유지하고 필드 수정 안내. 부위 충돌이면 우선 부위 수정 안내 |
| 401 | 인증 상태 확인 안내. 세션 확인 없이 다른 사람 토큰으로 재시도하지 않음 |
| 500 SAVE_FAILED | 저장 실패 안내. 이번 제출을 성공·prepared로 표시하지 않음 |
| 연결 끊김·타임아웃·예상 밖 응답 | 저장 여부를 확인할 수 없다는 안내. 자동 재전송하지 않는 모의안. 기존 제출 삭제·덮어쓰기 없음 |

Server Function 전달안은 브라우저 직접 Spring 호출의 CORS 검증을 대신하지 않는다. 직접 호출 방식을 채택하면 별도 공개 설정과 실제 브라우저 검사를 계획에 추가한다.

## 4. 테스트 담당 — 시나리오를 실행 가능한 검사로 옮기기

| 제안 파일 | 범위·의존성 |
| --- | --- |
| healthmith-frontend/tests/unit/survey-validation.test.ts | 입력·강도·자유 입력·부위 관계. 외부 서버 없이 실행. 현재 Vitest 탐색에 맞는 .test.ts 사용 |
| healthmith-frontend/tests/unit/survey-response.test.ts | 정상/오류/이상 응답을 unknown에서 검사하고 화면 상태로 분기 |
| healthmith-frontend/tests/e2e/survey.spec.ts | /survey 입력·오류·순서·저장 결과·다음 기능 미호출. 대체 응답과 실제 Spring 연결을 구분 |
| healthmith-backend/src/test/java/tungtungball/healthmithbackend/controller/SurveySubmissionControllerTest.java | 정상·검증 오류·소유자 주입 거절·201/400/401/500 계약. 시험용 인증은 실제 JWT 검증과 분리 |
| healthmith-backend/src/test/java/tungtungball/healthmithbackend/service/SurveySubmissionServiceTest.java | 업무 규칙·저장 전 거절·요청당 한 번 저장·반환 값 보존·DB 오류 |
| healthmith-backend/src/test/java/tungtungball/healthmithbackend/client/SurveySubmissionClientTest.java | 외부 응답 대역으로 Data API 요청·사용자 JWT 전달·저장 결과·오류 확인. 실제 Supabase 검증과 분리 |
| healthmith-backend/src/test/java/tungtungball/healthmithbackend/Us01SurveySubmissionTest.java | PR #21의 실제 파일. 후속 테스트 PR #28을 대조해 mockUser()를 mockJwt()로 교체하고 API 구현 전·후의 실패/성공 원인을 기록 |
| 실제 JWT·RLS 통합 검사 | 실제 프로젝트의 A/B 계정·SQL 적용 후 유효/무효 토큰·소유자 위조·타인 행 접근·저장 거절을 별도 검사. 모의 인증이나 SQL 단독 검사로 실제 연동을 통과 처리하지 않음 |

원문 조건과 시나리오를 먼저 확인한 뒤 실패하는 기능 테스트부터 작성한다. 기능 부재의 404, 인증 모의가 맞지 않아 생긴 401, 테스트 설정 오류, 잘못된 구현을 잡은 실패를 구분한다. 기대값을 구현에 맞춰 낮추지 않고 각 실행의 코드·테스트 커밋과 명령·결과를 남긴다.

## 단계별 진행 순서

각 단계의 병합은 최신 커밋 승인·필수 검사·미해결 리뷰·충돌을 확인한 뒤 한다. 에이전트 검토나 이 계획의 체크 표시로 팀원의 GitHub Approve를 대신하지 않는다.

### 1단계 — 병렬 준비

| 담당 역할 | 저장소·수정 범위 | 다음 단계에 넘길 것 |
| --- | --- | --- |
| PM | 문서 저장소 PR #41: PRD v1.0·roles·이 계획·검토 기록·.claude/agents/prd-reviewer.md | 적용할 범위·담당자·선행 조건과 남은 질문. 검토 에이전트는 배포본의 읽기 전용 도구만 허용 |
| 개발자1 | 실행 #16의 저장 API, 문서 저장소 DATA-MODEL | API PR과 모델 수정 PR·검사 커밋. SQL의 DB 기본값·컬럼 권한과 문서 일치 |
| 개발자2 | 실행 #17의 입력·검사·오류/로딩 화면, 임시 응답 | 화면 PR과 임시 응답 파일·함수 위치. 실제 DB 저장 결과로 표시하지 않음 |
| 개발자1·2 | 사전조사 부위 선택지 `기타` 공동 결정 | 제공/미제공·이유·수정할 API/모델/디자인/SQL/테스트 목록. 결정한 두 사람·날짜·근거 커밋 |
| 테스트 담당 | 기능 테스트의 mockJwt() 변경 PR | 테스트 파일만 바꾸고 코드·테스트 조합과 실제 결과 기록. JWT #24는 이미 병합돼 재승인 작업 대상에서 제외 |
| 테크 리드 | 문서 정합성 PR, 로그인 세션 PR | CODE-STYLE·지침의 현재 JWT 사용법, 필요 없는 MCP-설정-조각.md·gitignore-추가-조각.md 정리. 프론트 세션 진입점과 로그인/만료/토큰 전달 검사 |

임시 화면은 API·세션을 기다리지 않고 준비한다. 실제 연결에 필요한 요청·응답 타입은 현재 API 계약과 같게 유지한다. GitHub 이슈에는 각자 PR을 연결하고 실제 담당자를 확인한다.

### 2단계 — 테스트 인증 교체 후 저장 API

1. 테스트 담당의 mockJwt() PR을 먼저 병합한다. 기능 부재의 실패가 남으면 원인을 기록하며 RED를 API 통과로 표시하지 않는다. CODE-STYLE의 예외가 필요하면 테크 리드 문서 PR의 조건·기한을 따른다.
2. 개발자1이 최신 main의 기능 테스트와 #16 API를 함께 실행해 원문 조건 1~5·부위 충돌·저장 실패를 확인한다. 시험용 인증·외부 응답 대역·실제 DB 결과를 구분한다.
3. 테스트 담당이 확인한 코드/테스트 커밋과 명령·결과를 #16에 남긴 뒤 승인·병합 조건을 확인한다. 조회·수정 조건 6번은 후속으로 남긴다.

### 3단계 — API·세션 병합 후 실제 화면 연결

개발자2가 #16과 로그인 세션이 병합된 main을 받은 뒤 임시 응답을 실제 서버 호출로 바꾼다. first-feature의 임시 응답 표에 파일·기존 대역·교체한 위치·확인 커밋을 적는다. 화면 → 서버 전용 전달 함수 → Spring → 실제 DB의 정상 저장과 거절을 확인한다. 토큰 미확보를 가짜 성공 토큰으로 우회하지 않는다.

### 4단계 — 회귀 검사와 일부러 틀린 구현 시험

테스트 담당은 전체 기존 검사와 기능 검사를 다시 실행한다. 정상 구현이 통과한 뒤 임시 작업 영역에서 강도 0 허용·부위 충돌 검사 제거 등 원문 조건을 어기는 변경을 하나씩 넣어 해당 검사가 실패하는지 확인하고 원복한다. 오류·잡아야 할 조건·실제 실패 검사·놓친 경우 추가 검사를 first-feature 3절에 남긴다. 테크 리드는 적용 중인 CODE-STYLE 한시 예외의 종료 조건을 확인해 삭제한다.

### 5단계 — 새 기능을 5명 각자 Mac에서 실행

각자 같은 통합 커밋을 받아 서버·화면·기능 테스트를 직접 실행한다. PM·테스트 담당은 기기·버전·대상 커밋·명령·실제 결과·남은 오류를 first-feature 3절에 취합한다. 앞서 확인한 기본 실행 5/5는 별도 기록이며 이 단계의 새 기능 실행을 대신하지 않는다.

### 6단계 — 문서·기록 마무리

| 담당 | 할 일 | 완료 근거 |
| --- | --- | --- |
| 테크 리드 | CLAUDE.md의 확인된 실행 방법에 5명이 모두 성공한 명령만 반영. CLAUDE-추가-조각.md 삭제 후 실행 저장소 CLAUDE.md 동기화 | 다섯 사람의 같은 범위 실행 기록과 두 저장소 사본의 차이 확인 |
| PM | first-feature 4절에 못 끝낸 작업·후속 담당을 남김. 구글 로그인 등 연기한 항목은 이유·재개 시점을 확인 | 구현 범위·실제 결과와 남은 작업의 연결. 미확정은 미확정으로 표시 |
| PM | 실제 개인 판단만 ai-check-log에 취합하고 ai-check-log-추가줄.md 삭제. README 문서 지도를 맞춘 뒤 README-문서지도-추가.md 삭제 | 본인의 판단 근거·중복 없는 기록·상대 링크·표 검사 |
| PM | 마지막 PR의 최신 승인·검사·충돌을 확인해 병합한 뒤 팀 채팅에 링크와 변경 내용 알림 | 병합 커밋과 실제 알림. 다른 단계가 남아 있으면 마무리 완료로 기록하지 않음 |
| 전원 | 각자 git log로 오늘 커밋을 확인하고 본인 일지 작성, 최신 main 받기 | 개인별 일지와 각자의 git pull 결과. PM이 다른 사람 대신 실행했다고 기록하지 않음 |

## 검사 명령

실행 저장소의 각 프로젝트 폴더에서 실행한다. 아래는 앞으로 기능 코드를 검사할 때의 명령이며 기능 테스트 통과 기록이 아니다.

```bash
# healthmith-backend/
./gradlew test --no-daemon --console=plain

# healthmith-frontend/
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm build
pnpm test:e2e

# 실행 저장소 루트
git diff --check
```

SQL 적용·실제 외부 연동은 선택한 Supabase 프로젝트와 절차가 확인된 뒤 실행한다. 문서 저장소에서는 앱 테스트를 실행하지 않는다. 정상 결과뿐 아니라 입력 오류 뒤 행 수·소유자·저장 값, 응답 유실의 불확실성도 증거로 남긴다.
