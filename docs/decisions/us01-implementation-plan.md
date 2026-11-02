# US-01 구현 계획

- 작성일: 2026-11-02
- 상태: 네 역할의 모의 검토를 바탕으로 PM의 착수 요청을 반영했다. 실행 이슈는 등록했으며 실제 기능 구현·검증·팀원 승인은 별도다.
- 범위와 정책: [첫 기능](first-feature.md)의 PM 결정과 1절을 따른다.
- 검토 근거·실제 기존 검사: [모의 검토](us01-role-review.md).
- 기능별 확인 방법: [모의 테스트 시나리오](us01-test-scenarios.md).

## PM 진행 범위

2026-11-02 PM이 구현 계획 확인·착수, PRD 미결정 정리, 실제 결과 취합을 요청했다. 기존 코드·계약과 모의 검토를 대조해 아래 범위의 준비·구현 작업을 실행 이슈로 연결했다. 실제 담당자 이름을 만들지 않고 관리 계정은 somonox로 두었다.

| 실행 작업 | 담당 역할·관리 계정 | 선행 조건 | 지금 진행할 수 있는 범위 |
| --- | --- | --- | --- |
| [실행 #15 — 공유 인증·DB·세션](https://github.com/TungTungBall/tungtungball-dev/issues/15) | 테크 리드 / somonox 관리 | 실제 외부 연동에는 Supabase 프로젝트·서명/issuer·테스트 계정·로컬 비밀 설정 필요 | 기존 설정을 재사용한 코드·SQL·검사 초안 준비. 값 미제공을 설치·연동 완료로 바꾸지 않음 |
| [실행 #16 — 저장 API](https://github.com/TungTungBall/tungtungball-dev/issues/16) | 개발자1 / somonox 관리 | 실제 JWT·DB 연결은 #15 필요 | DTO·업무 검사·외부 응답 대역 연동을 먼저 준비. 실제 연결은 #15 결과 확인 후 |
| [실행 #17 — 사전조사 화면](https://github.com/TungTungBall/tungtungball-dev/issues/17) | 개발자2 / somonox 관리 | 실제 세션은 #15, 실제 제출은 #16 필요 | 입력·검사·상태 표시·응답 검사부터 구현. 임시 응답의 위치와 실제 연결을 구분 |
| [실행 #18 — 기능 테스트](https://github.com/TungTungBall/tungtungball-dev/issues/18) | 테스트 담당 / somonox 관리 | 실제 통합은 #15·16·17 필요 | 22개 시나리오의 순수 검사·실패 테스트부터 준비. 테스트 설정 오류와 기능 부재의 실패를 구분 |

이번 진행안은 서버 전용 세션·전달 함수를 거쳐 Spring 업무 API를 호출하고, 사전조사 부위는 현재 계약의 상체·하체·허리를 사용한다. 추가 프로젝트 MCP는 연결하지 않는다. 기존 범위를 유지한 선택이며 실제 팀원 배정·회신·Approve를 대신하지 않는다.

입력·응답 검사와 코드·SQL 준비는 실제 계정 정보 수신과 나눠 진행한다. 외부 연결을 끝내려면 실제 프로젝트 설정이 필요하다. 테스트 담당이 기대 결과를 확인하고 실패 테스트를 작성한 뒤 관련 기능 구현을 진행한다. 기존 기반의 실제 결과와 아직 없는 기능은 [오늘 결과 취합](first-feature.md#6-pm의-오늘-결과-취합)에서 확인한다.

## 현재 있는 것과 만들 것

실행 저장소 [8673257](https://github.com/TungTungBall/tungtungball-dev/tree/8673257560ab29d4f8d85570e92156397564a595) 기준이다. 아래 새 경로는 모두 **실행 저장소 기준의 제안**이다. 파일이 이미 있다는 뜻이 아니다.

| 영역 | 현재 있는 것 | 이번에 필요한 것 |
| --- | --- | --- |
| 공통 | env.ts, SupabaseProperties·supabaseWebClient, 엄격한 Jackson, API 오류 클래스·핸들러, CORS·401, 기존 테스트 | 실제 JWT 검증과 사용자 세션, 테이블·DB 제약·RLS·가상 시드 |
| 서버 | GET /health | POST /api/survey-submissions의 DTO·검사·저장·응답 |
| 화면 | 시작 화면, /backend-connection | /survey의 몸 상태·우선 부위·목적·강도 입력과 저장 결과 |
| 테스트 | 백엔드 18개, 프론트 단위 2개·브라우저 smoke 2개 | US-01 입력·권한·저장·화면·통합 테스트 |

## 적용할 계약

- 기본은 현재 [API](../API.md)·[데이터](../DATA-MODEL.md)다. [API PR #36의 25c8950](https://github.com/TungTungBall/tungtungball/blob/25c89508dfa449791b1a4c63cd3de2cdcc767346/docs/API.md)은 보완 제안으로 대조했다. 미병합 내용을 이미 확정된 계약으로 처리하지 않는다.
- 부위는 상체·하체·허리, 목적은 기존 5가지, 강도는 1~10이다. 자유 입력 원문과 우선 부위 순서를 보존한다. 모의 화면안은 사전조사의 기타를 제공하지 않는다.
- 성공은 새 제출 한 건과 prepared 표시까지다. 저장 이후 자동 LLM·큐·초안 생성·화면 이동·게임 시작을 추가하지 않는다.
- 타입·누락·추가 필드·부위 충돌 검사를 통과하기 전에는 저장하지 않는다. 요청 소유자는 검증한 JWT에서만 정한다.

## 1. 테크 리드 — 공유 인증·DB 준비

| 수정할 곳 | 할 일 | 끝났는지 확인할 근거 |
| --- | --- | --- |
| healthmith-backend/build.gradle | 현재 선택한 Boot·Security에 맞는 JWT Resource Server 의존성 추가. 기존 버전·lock·프론트 패키지를 함께 갱신하지 않음 | 의존성 차이와 필요한 이유, Gradle 검사 |
| healthmith-backend/src/main/java/tungtungball/healthmithbackend/config/SecurityConfig.java·새 JWT 설정 | 실제 프로젝트의 issuer·키·서명 방식에 맞춰 JWT 검증. health 공개와 JSON 401을 유지 | 유효·누락·만료·다른 발급자·변조 토큰 검사. 시험용 인증과 실제 발급 토큰을 구분 |
| healthmith-backend/src/main/resources/application.properties | JWT 등 새 설정은 이름·자리표시자로 기록. 기존 Supabase 설정 재사용 | 실제 비밀 값 없는 설정 차이와 미설정 시 동작 |
| supabase/migrations/의 새 SQL | survey_submissions·필수 타입/범위·JSON 구조·부위 불변 조건·RLS·최소 권한. 마이그레이션 파일 이름은 생성 때 발급 | 빈 환경 적용, 유효/무효 INSERT, A/B 사용자 접근 결과. 직접 Data API 접근도 검사 |
| supabase/seed.sql | 실제 사용자 정보를 쓰지 않는 가상 시드. auth.users와 FK가 있으면 테스트 계정 준비 절차를 분리 | 시드 전제·초기화 명령과 실제 결과. 문서 UUID만 넣고 실제 계정이 있다고 가정하지 않음 |
| healthmith-frontend/src/config/의 서버 전용 인증 진입점, env.ts·필요한 설정/의존성 | 현재 없는 Supabase 사용자 세션을 준비. 인증된 세션의 액세스 토큰을 서버 전달 함수에서 사용 | 토큰 미확보·무효 세션 거절, 비밀 값·서버 주소의 클라이언트 유출 없음 |

실제 프로젝트 정보·계정 준비·허용 출처가 없으면 값을 만들어 넣지 않는다. 이 경우 외부 연동 검사는 미실행으로 남기고 순수 입력·응답 검사부터 진행한다. 계정 삭제·보관 기간·자유 입력 길이·요청 크기는 아직 미정이다. 첫 저장 계약에 없는 정책을 SQL에 임의로 확정하지 않는다.

## 2. 개발자1 — 서버

아래 Java 경로는 healthmith-backend/src/main/java/tungtungball/healthmithbackend/ 기준이다.

| 새 파일·영역 | 구현할 내용 |
| --- | --- |
| dto/SurveySubmissionRequest.java·SurveyAnswers.java와 중첩 record | 필수 키·중첩 필수 객체·타입을 표현하고 @Valid·필수/범위 검사 적용. customText는 목적에 따라 null을 허용하되 키 누락과 구분 |
| dto/SurveySubmissionResponse.java·저장 행 record | 외부 응답은 id·answers·generationRequestStatus·createdAt만. 내부 저장 행에는 userId를 별도로 포함 |
| service/SurveySubmissionService.java | 목적·배열·제약 유무·충돌 검사 → 서버 생성 값 준비 → 한 INSERT → 저장된 응답 확인. 값을 자동 수정하거나 LLM 호출하지 않음 |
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
| 실제 JWT·RLS 통합 검사 | 실제 프로젝트의 A/B 테스트 계정·SQL 적용이 준비된 뒤 사례 14~16 실행. 명령·응답·행 변화 기록 |

원문 조건과 시나리오를 먼저 확인한 뒤 실패하는 기능 테스트부터 작성한다. 기능이 없어서 404가 나온 것, 테스트 설정이 깨져 실행 자체가 안 된 것, 잘못된 구현을 잡은 실패를 구분한다. 실제 실패 로그를 받기 전에는 ‘실패 테스트 작성·실행 완료’로 표시하지 않는다.

## 순서와 PR 단위

1. 기본 계약은 문서 main b54f09a의 API·데이터다. 보완 PR #36과 이 계획의 사용 커밋은 각 실행 이슈에 고정한다. 관리 계정은 somonox이며 실제 팀원 배정은 별도로 기록한다.
2. 공유 인증·SQL 준비와 테스트 초안을 각각 준비한다. 순수 입력·응답 검사는 외부 계정 준비와 나눠 진행할 수 있다.
3. 서버 구현 PR과 테스트 PR을 함께 대조하고, 검사한 각 커밋과 실행 조합을 기록한다. 공유 설정·테스트·서버 파일을 한 구현 PR에 섞지 않는다.
4. 화면은 입력·검사·상태 표시를 먼저 만들 수 있다. 임시 응답 사용 위치를 first-feature.md에 기록한다. 세션·서버가 준비되면 실제 경로로 연결한다.
5. 실제 화면 → Spring → DB의 저장과 거절을 확인하고, 최신 승인·미해결 리뷰·충돌·CI·수동 결과를 확인해 PR을 병합한다.
6. 각자 실행 결과와 일부러 틀린 구현 시험을 첫 기능 문서에 모은다. 후속 조회·수정 조건은 별도로 유지한다.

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
