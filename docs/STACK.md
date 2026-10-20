# 헬스미스 기술 스택 결정

## 1. 결정 요약

헬스미스는 **Next.js와 TypeScript 기반의 반응형 웹 애플리케이션**으로 개발한다.
카메라 영상은 브라우저에서 MediaPipe Pose Landmarker로 처리하고 서버로 전송하거나 저장하지 않는다.
LLM 호출은 Next.js 서버 API에서 수행하며, 운동 기록과 피드백은 Supabase PostgreSQL에 저장한다.

| 영역 | 선택 기술 |
| --- | --- |
| 언어 | TypeScript |
| 프론트엔드 | Next.js App Router, React |
| UI | Tailwind CSS, shadcn/ui |
| 포즈 인식 | MediaPipe Tasks Vision Pose Landmarker |
| 횟수 판정 | 관절 각도와 상태 머신을 이용한 규칙 기반 로직 |
| 영상 처리 | 브라우저, Web Worker |
| 서버 API | Next.js Route Handlers |
| LLM | Gemini API Flash 계열 모델 |
| LLM 출력 검증 | Structured Output, Zod |
| 데이터베이스 | Supabase PostgreSQL |
| 인증 | Supabase Auth |
| 단위 테스트 | Vitest |
| E2E 테스트 | Playwright |
| CI | GitHub Actions |
| 배포 | Vercel, Supabase |
| 패키지 관리 | pnpm |

## 2. 후보 비교

| 비교 항목 | 후보 A 웹 통합형 | 후보 B 프론트엔드 백엔드 분리형 |
| --- | --- | --- |
| 프론트엔드 | Next.js, TypeScript | React와 Vite, TypeScript |
| 백엔드 | Next.js Route Handlers | FastAPI, Python |
| 포즈 인식 | 브라우저 MediaPipe | 브라우저 MediaPipe 또는 Python 서버 |
| 데이터베이스 | Supabase PostgreSQL | PostgreSQL |
| 배포 | Vercel과 Supabase | Vercel과 별도 Python 서버 |
| 사용하는 언어 | TypeScript 하나 | TypeScript와 Python |
| 학습량 | 비교적 적음 | 비교적 많음 |
| 배포와 통합 | 단순함 | API, CORS, 서버 배포를 추가로 관리해야 함 |
| 커스텀 ML 확장 | 보통 | 유리함 |
| 11월 16일 MVP 가능성 | 높음 | 상대적으로 낮음 |

**최종 결정은 후보 A 웹 통합형이다.**

현재 MVP는 새로운 포즈 모델을 학습하는 프로젝트가 아니다. 기존 Pose Landmarker로 관절 위치를 얻고, 관절 각도와 동작 상태를 이용해 횟수를 판정하면 된다. 따라서 Python 서버를 별도로 운영할 이점보다 개발과 배포 복잡도가 더 크다. 한 언어와 한 웹 프로젝트로 통일해 카메라, 게임 진행, LLM, 데이터 저장을 빠르게 연결하는 편이 일정에 적합하다.

## 3. 프로젝트 요구사항과 선택 근거

### 카메라와 포즈 인식

- 카메라 프레임은 브라우저 안에서만 처리한다.
- MediaPipe가 반환한 관절 좌표로 운동별 주요 관절 각도를 계산한다.
- 운동 횟수는 `준비 자세 → 수행 자세 → 준비 자세` 상태 전이가 완성됐을 때 증가시킨다.
- 인식 신뢰도가 기준보다 낮으면 횟수를 올리지 않고 촬영 위치를 안내한다.
- 첫 MVP에서는 스쿼트 1종만 지원하고 검증 후 운동을 2~3종으로 늘린다.
- UI 끊김을 줄이기 위해 추론 작업은 Web Worker에서 수행한다.

### LLM

- LLM은 운동 커리큘럼 초안과 Internal Focus 지시어만 만든다.
- LLM은 게임의 단계 통과, 횟수 인정 또는 운동 완료를 결정하지 않는다.
- 서버에서 JSON Schema 기반 Structured Output으로 결과를 받고 Zod로 다시 검증한다.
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

## 4. 개인정보와 안전 경계

다음 정보는 서버와 LLM에 보내지 않는다.

- 카메라 영상과 이미지
- MediaPipe가 만든 관절 좌표
- 이름과 연락처
- 사용자를 직접 식별할 수 있는 정보
- 구체적인 부상 이력과 의료 정보

서버에는 게임 상태, 운동 ID, 완료 횟수, 사용자가 직접 입력한 비식별 피드백만 저장한다. 통증이 입력되면 LLM 추천보다 운동 중단과 전문가 상담 안내를 우선한다.

## 5. 테스트 기준

### Vitest

- 관절 각도 계산
- 자세 상태 전이
- 한 동작을 여러 번 세지 않는 디바운스 규칙
- 낮은 신뢰도에서 횟수를 세지 않는 규칙
- 커리큘럼 JSON 검증
- 허용되지 않은 운동과 안전 상한 거부
- 게임의 시작, 진행, 중단, 재개, 포기와 완료 상태 전이

### Playwright

- 운동 목적 입력부터 커리큘럼 생성까지의 흐름
- 커리큘럼 확정과 다시 만들기
- 카메라 권한이 없을 때의 안내
- 테스트용 관절 데이터로 게임 완료 흐름 검증
- 운동 후 설문 저장과 다음 커리큘럼 반영
- 모바일 화면 크기에서 핵심 조작 가능 여부

카메라 정확도는 자동 테스트와 별도로 사람이 센 기준 영상의 횟수와 비교해 오차율을 기록한다.

## 6. 구현 순서

1. Next.js 프로젝트와 CI를 구성한다.
2. Supabase 테이블과 접근 정책을 구성한다.
3. 스쿼트 1종의 카메라 화면과 Pose Landmarker를 연결한다.
4. 각도 기반 횟수 판정과 단위 테스트를 작성한다.
5. 커리큘럼 확정부터 게임 완료까지 상태 흐름을 연결한다.
6. Gemini API 커리큘럼 생성과 출력 검증을 연결한다.
7. 운동 후 설문과 다음 커리큘럼 반영을 구현한다.
8. 지원 운동을 2~3종으로 확대하고 E2E 테스트를 보강한다.

## 7. 다시 검토할 조건

다음 조건이 생기면 Python 백엔드 또는 별도 추론 서비스를 다시 검토한다.

- 자체 포즈 모델을 학습해야 하는 경우
- 브라우저에서 목표 기기의 실시간 처리 속도를 확보하지 못한 경우
- MediaPipe 관절 정보만으로 목표 운동의 횟수 정확도를 달성하지 못한 경우
- 클라이언트가 모바일 네이티브 앱을 필수로 요구하는 경우

## 8. 공식 참고 자료

- [MediaPipe Pose Landmarker 웹 예제](https://github.com/google-ai-edge/mediapipe-samples/blob/main/examples/pose_landmarker/js/README.md)
- [MediaPipe Tasks Vision 웹 문서](https://github.com/google-ai-edge/mediapipe/blob/master/mediapipe/tasks/web/vision/README.md)
- [Next.js Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [Gemini Structured Output](https://ai.google.dev/gemini-api/docs/structured-output?lang=web)
- [Supabase Auth](https://supabase.com/docs/guides/auth)
- [Supabase 데이터 보안](https://supabase.com/docs/guides/database/secure-data)
- [Vitest](https://vitest.dev/guide/)
- [Playwright](https://playwright.dev/docs/intro)

