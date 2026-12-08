# 헬스미스 기술 스택 결정

> 2026-12-08 대조: 아래 초기 기준·체크 표시는 당시 기록으로 보존한다. 현재 구현 차이는 [제안서 v2 변경 요약](proposal/proposal-v2.md), 실행은 [RUNBOOK](RUNBOOK.md), 검증·미완료는 [검증 근거](performance/verification.md)를 따른다. 기존 인수 조건을 소급 완료 처리하지 않았다.

## 1. 결정 요약

헬스미스는 **Next.js·TypeScript 프론트엔드와 Java·Spring Boot·Spring WebFlux 백엔드를 분리한 반응형 웹 애플리케이션**으로 개발한다.
카메라 영상은 브라우저에서 MediaPipe Pose Landmarker로 처리하고 서버로 전송하거나 저장하지 않는다.
LLM 호출과 업무 API는 Spring WebFlux 백엔드에서 수행하며, 운동 기록과 피드백은 Supabase PostgreSQL에 저장한다.

- 변경일: 2026-11-02
- 변경 내용: 백엔드를 Spring WebFlux로 선택한다. 기존 비교 후보의 Python·FastAPI와 기존 최종안의 Next.js Route Handlers를 업무 API에 사용하지 않는다.
- 후속 정리: PM의 미결정 정리 요청에 따라 지원 운동의 선정 상태와 LLM 요약 범위를 기존 PRD·MVP에 맞췄다. 2026-10-27의 기술 구성 선택은 유지한다. 판단 근거는 [PRD 검토 기록](decisions/prd-review.md)에 있다.

| 영역 | 선택 기술 |
| --- | --- |
| 언어 | TypeScript (프론트엔드), Java (백엔드) |
| 프론트엔드 | Next.js App Router, React |
| UI | Tailwind CSS, shadcn/ui |
| 포즈 인식 | MediaPipe Tasks Vision Pose Landmarker |
| 횟수 판정 | 관절 각도와 상태 머신을 이용한 규칙 기반 로직 |
| 영상 처리 | 브라우저, Web Worker |
| 서버 API | Spring Boot, Spring WebFlux, Reactor Netty |
| 외부 API 호출 | Spring WebClient |
| LLM | Gemini API Flash 계열 모델 |
| LLM 출력 검증 | Structured Output, Jackson DTO 역직렬화, Jakarta Bean Validation, 업무 규칙 검증 |
| 데이터베이스 | Supabase PostgreSQL |
| 데이터 접근 | Spring WebClient로 Supabase Data API 호출 |
| 인증 | Supabase Auth, Spring Security의 JWT 검증 |
| 프론트엔드 단위 테스트 | Vitest |
| 백엔드 테스트 | JUnit 5, Reactor Test, WebTestClient |
| E2E 테스트 | Playwright |
| CI | GitHub Actions |
| 배포 | 프론트엔드 Vercel, DB·인증 Supabase, WebFlux 서버 별도 배포 (호스팅 미정) |
| 패키지·빌드 관리 | pnpm (프론트엔드), Gradle Wrapper (백엔드) |

Java·Spring Boot 등 구체적인 버전과 호환성, 설치·실행 결과는 [초기화 계획](SETUP-PLAN.md)에 별도로 기록한다.

## 2. 후보 비교

| 비교 항목 | 후보 A 웹 통합형 | 후보 B 프론트엔드 백엔드 분리형 |
| --- | --- | --- |
| 프론트엔드 | Next.js, TypeScript | Next.js, TypeScript |
| 백엔드 | Next.js Route Handlers | Spring Boot, Spring WebFlux, Java |
| 포즈 인식 | 브라우저 MediaPipe | 브라우저 MediaPipe |
| 데이터베이스 | Supabase PostgreSQL | Supabase PostgreSQL |
| 배포 | Vercel과 Supabase | Vercel, Supabase와 별도 WebFlux 서버 |
| 사용하는 언어 | TypeScript 하나 | TypeScript와 Java |
| 학습량 | 비교적 적음 | 비교적 많음 |
| 배포와 통합 | 단순함 | API, CORS, 서버 배포를 추가로 관리해야 함 |
| 서버 역할 | 웹 프로젝트 안에서 업무 API 처리 | Java 서버에서 업무 API와 외부 호출 처리 |
| 일정 영향 | 서버 운영 부담이 적음 | 별도 서버 구성·통합·배포 시간을 확보해야 함 |

**최종 결정은 후보 B 프론트엔드 백엔드 분리형이다.**

2026-10-27 백엔드 변경 요청을 반영해 Spring WebFlux를 선택했다. [팀원 경험](decisions/stack-inputs.md#팀원별-경험)에 있는 Java·Spring·WebFlux 경험을 활용하고, LLM·데이터 API 호출을 WebClient로 비동기 처리한다. 별도 API 계약, CORS와 서버 배포를 관리해야 하므로 초기화 계획에 포함한다. 실제 시연 날짜와 남은 개발 시간은 준비표의 미정 상태를 따른다.

포즈 인식과 횟수 판정은 계속 브라우저에서 수행한다. WebFlux 백엔드는 커리큘럼 생성·검증, 운동 기록과 피드백 저장을 맡는다.

### 프론트엔드와 백엔드 연결

- Next.js는 화면과 브라우저 로직을 맡고, 업무 API 요청은 Spring WebFlux 서버로 보낸다.
- Gemini API 키와 외부 서비스 비밀 값은 백엔드 환경 변수에서 관리한다.
- 개발·배포 환경별 API 주소를 분리하고, 백엔드 CORS에는 허용할 프론트엔드 출처를 명시한다.
- WebClient 호출에는 타임아웃과 오류 처리를 구성하고, 요청 처리 경로에서 `block()`이나 블로킹 I/O를 사용하지 않는다.
- 프론트엔드와 백엔드는 각각 빌드·테스트·배포한다. WebFlux 서버의 무료 호스팅 가능 여부는 준비표의 제약 확인 항목으로 남긴다.

## 3. 프로젝트 요구사항과 선택 근거

### 카메라와 포즈 인식

- 카메라 프레임은 브라우저 안에서만 처리한다.
- MediaPipe가 반환한 관절 좌표로 운동별 주요 관절 각도를 계산한다.
- 운동 횟수는 `준비 자세 → 수행 자세 → 준비 자세` 상태 전이가 완성됐을 때 증가시킨다.
- 인식 신뢰도가 기준보다 낮으면 횟수를 올리지 않고 촬영 위치를 안내한다.
- 첫 시연은 검증한 운동 1종으로 흐름을 연결하고, 최종 범위는 고객이 요청한 맨몸운동 약 3종으로 확장한다. 스쿼트는 검토 후보이며 확정 종목이 아니다. 실제 목록·부위 매핑·반복 판정 기준은 US-02·05 계획 전에 선정 기록으로 확정한다. 범위는 [MVP 포함 절](decisions/mvp-scope.md#포함-8주-안에-반드시-동작)을 따른다.
- UI 끊김을 줄이기 위해 추론 작업은 Web Worker에서 수행한다.

### LLM

- LLM은 운동 커리큘럼 초안·Internal Focus 안내, 설문을 반영한 다음 루틴 초안, 누적 설문 요약을 만든다. 관련 스토리는 US-02·04·07·09다.
- US-09 요약은 첫 데모 이후의 8주 MVP 범위이며 기존 요구사항대로 유지한다. 요약이 저장됐다고 커리큘럼을 확정하거나 게임 상태를 바꾸지 않는다. 입력 범위·전송 금지 정보는 [PRD의 LLM 역할](PRD.md#6-llm의-역할)과 해당 스토리 원문을 따른다.
- LLM은 게임의 단계 통과, 횟수 인정 또는 운동 완료를 결정하지 않는다.
- Spring WebClient로 Gemini API를 호출하고 JSON Schema 기반 Structured Output으로 결과를 받는다.
- 백엔드에서 Jackson으로 DTO에 역직렬화하고 Jakarta Bean Validation과 업무 규칙으로 필수 필드·범위·지원 운동을 검증한다. LLM 응답 DTO의 검증도 명시적으로 실행한다.
- 결과에 포함된 운동 ID가 지원 운동 목록에 있는지 확인한다.
- 경험 수준별 횟수, 세트, 휴식 시간 상한을 규칙으로 검사한다.
- 검증을 통과한 초안도 사용자가 확인한 후에만 게임에 적용한다.
- API 키는 서버 환경 변수에만 두고 브라우저에 노출하지 않는다.

### 데이터베이스

첫 MVP에서 필요한 주요 테이블은 다음과 같다.

| 테이블 | 저장 내용 |
| --- | --- |
| `profiles` | 사용자 표시 정보와 운동 경험 수준 |
| `exercise_catalog` | 지원 운동, 주요 관절, 판정 규칙과 안전 상한 |
| `curricula` | LLM이 생성한 커리큘럼과 확정 또는 반려 상태 |
| `curriculum_items` | 단계별 운동, 목표 횟수, 세트와 지시어 |
| `workout_sessions` | 게임 시작, 진행, 중단, 포기와 완료 상태 |
| `stage_results` | 단계별 목표 및 실제 완료 횟수 |
| `feedback` | 난이도, 재미, 통증 여부와 사용자 의견 |

사용자별 데이터에는 Row Level Security를 적용한다. 첫 시연에서는 계정 기능보다 핵심 사이클을 우선하고, 인증이 필요하면 Supabase 익명 인증으로 시작한 뒤 이메일 로그인을 추가한다.

브라우저는 Supabase Auth에서 받은 사용자 액세스 토큰을 WebFlux API에 전달하고, 백엔드는 Spring Security로 JWT를 검증한다. 백엔드는 Supabase Data API에 publishable key를 `apikey` 헤더로, 사용자 JWT를 `Authorization: Bearer` 헤더로 전달해 사용자별 RLS 정책을 적용한다. 일반 사용자 요청에 RLS를 우회하는 service role·secret key를 사용하지 않는다. JWT 서명 알고리즘·issuer·공개키 설정은 실제 Supabase 프로젝트에 맞춰 초기화 때 확인한다.

## 4. 개인정보와 안전 경계

다음 정보는 서버와 LLM에 보내지 않는다.

- 카메라 영상과 이미지
- MediaPipe가 만든 관절 좌표
- 이름과 연락처
- 사용자를 직접 식별할 수 있는 정보
- 구체적인 부상 이력과 의료 정보

서버에는 게임 상태, 운동 ID, 완료 횟수, 사용자가 직접 입력한 비식별 피드백만 저장한다. 통증이 입력되면 LLM 추천보다 운동 중단과 전문가 상담 안내를 우선한다.

## 5. 테스트 기준

### Vitest (프론트엔드)

- 관절 각도 계산
- 자세 상태 전이
- 한 동작을 여러 번 세지 않는 디바운스 규칙
- 낮은 신뢰도에서 횟수를 세지 않는 규칙
- 게임의 시작, 진행, 중단, 재개, 포기와 완료 상태 전이

### JUnit 5, Reactor Test, WebTestClient (백엔드)

- 커리큘럼 JSON 역직렬화와 DTO 검증
- 허용되지 않은 운동과 안전 상한 거부
- WebClient 외부 호출의 성공·타임아웃·실패 처리
- Reactor Test로 비동기 처리의 결과와 오류 검증
- WebTestClient로 API 입력 검증, 상태 코드와 응답 형식 확인
- 누락·만료·잘못된 JWT 거부와 사용자별 데이터 접근 제한
- Supabase Data API 호출 시 사용자 JWT 전달과 RLS 적용 확인

### Playwright

- 운동 목적 입력부터 커리큘럼 생성까지의 흐름
- 커리큘럼 확정과 다시 만들기
- 카메라 권한이 없을 때의 안내
- 테스트용 관절 데이터로 게임 완료 흐름 검증
- 운동 후 설문 저장과 다음 커리큘럼 반영
- 모바일 화면 크기에서 핵심 조작 가능 여부

카메라 정확도는 자동 테스트와 별도로 사람이 센 기준 영상의 횟수와 비교해 오차율을 기록한다.

## 6. 구현 순서

1. Next.js 프론트엔드와 Spring Boot·WebFlux 백엔드 프로젝트, pnpm·Gradle 기반 CI를 구성한다.
2. API 계약·CORS·환경 변수·상태 확인 API를 정리하고, Supabase 테이블·RLS·인증과 WebClient 데이터 접근을 구성한다.
3. 선정 기록으로 확정한 운동 1종의 카메라 화면과 Pose Landmarker를 연결한다. 후보인 스쿼트를 선정 완료로 가정하지 않는다.
4. 각도 기반 횟수 판정과 단위 테스트를 작성한다.
5. 커리큘럼 확정부터 게임 완료까지 상태 흐름을 연결한다.
6. WebFlux 백엔드에 WebClient 기반 Gemini API 커리큘럼 생성과 DTO·업무 규칙 검증을 연결한다.
7. 운동 후 설문·다음 커리큘럼 반영과 누적 설문 요약(US-09)을 구현한다.
8. 검증한 지원 운동을 고객이 요청한 맨몸운동 약 3종으로 확대하고 E2E 테스트를 보강한다.

## 7. 다시 검토할 조건

다음 조건이 생기면 Spring WebFlux API와 분리된 추론 서비스 또는 클라이언트 구성을 다시 검토한다.

- 자체 포즈 모델을 학습해야 하는 경우
- 브라우저에서 목표 기기의 실시간 처리 속도를 확보하지 못한 경우
- MediaPipe 관절 정보만으로 목표 운동의 횟수 정확도를 달성하지 못한 경우
- 클라이언트가 모바일 네이티브 앱을 필수로 요구하는 경우

## 8. 공식 참고 자료

- [MediaPipe Pose Landmarker 웹 예제](https://github.com/google-ai-edge/mediapipe-samples/blob/main/examples/pose_landmarker/js/README.md)
- [MediaPipe Tasks Vision 웹 문서](https://github.com/google-ai-edge/mediapipe/blob/master/mediapipe/tasks/web/vision/README.md)
- [Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Spring WebClient](https://docs.spring.io/spring-framework/reference/web/webflux-webclient.html)
- [Spring WebFlux Validation](https://docs.spring.io/spring-framework/reference/web/webflux/controller/ann-validation.html)
- [Spring Security Reactive JWT](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/jwt.html)
- [WebTestClient](https://docs.spring.io/spring-framework/reference/testing/webtestclient.html)
- [Gemini Structured Output](https://ai.google.dev/gemini-api/docs/structured-output?lang=web)
- [Supabase Auth](https://supabase.com/docs/guides/auth)
- [Supabase 데이터 보안](https://supabase.com/docs/guides/database/secure-data)
- [Supabase Data API](https://supabase.com/docs/guides/api)
- [Supabase API 키](https://supabase.com/docs/guides/getting-started/api-keys)
- [Vitest](https://vitest.dev/guide/)
- [Playwright](https://playwright.dev/docs/intro)

