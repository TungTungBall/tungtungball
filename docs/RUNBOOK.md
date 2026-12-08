# 실행·검사·시연 안내

2026-12-08 실행 저장소 `cc6c22c` 기준. 초기 프로젝트 생성 기록은 SETUP-PLAN에 보존하며 지금 실행할 때는 이 문서를 따른다.

## 새 폴더에서 시작

```sh
git clone https://github.com/TungTungBall/tungtungball-dev.git
cd tungtungball-dev
git rev-parse HEAD
cd healthmith-frontend
node --version
pnpm --version
pnpm install --frozen-lockfile
```

Node는 `.node-version`의 24.20.0, pnpm은 11.25.0, 백엔드는 JDK 21·저장소 Gradle wrapper를 사용한다. 테스트에는 Python 3·Docker와 Chromium이 필요하다. 최초 설치·MediaPipe 모델 준비에는 네트워크가 필요하다.

## 실제 서비스 연결

백엔드 `.env.example`을 `.env`, 프론트 `.env.example`을 `.env.local`로 복사하고 관리자가 전달한 값으로 채운다. 비밀값은 Git·보고서·스크린샷에 넣지 않는다. DB 앱 계정과 worker 계정을 구분하고 CA 인증서를 백엔드의 지정 경로에 둔다. 앱은 운영 migration을 자동 적용하지 않는다.

공유 DB는 기존 초기화 이력과 migration 버전 충돌 여부를 관리자가 대조한 뒤 미적용 SQL만 적용한다. 11/30 초기화 ZIP으로 만든 DB에 전체 migration을 다시 실행하지 않는다. 새 부위 운동은 `20261208000000_add_body_part_exercises.sql` 적용 여부를 확인한다. 코드 병합을 공유 DB 적용 성공으로 간주하지 않는다.

Google OAuth 콜백은 Supabase의 `/auth/v1/callback`, 앱 Redirect URL은 `http://localhost:3000/auth/callback`이다. 프론트 `APP_URL`과 접속 호스트를 일치시킨다. 프론트·백엔드의 Supabase 프로젝트도 같아야 한다. worker는 Gemini 키·사용 가능한 모델·별도 DB 계정을 설정하고 `GENERATION_WORKER_ENABLED=true`로 활성화한다. 구체적인 변수는 실행 저장소의 두 `.env.example`과 [백엔드 안내](https://github.com/TungTungBall/tungtungball-dev/blob/main/healthmith-backend/BACKEND-DEVELOPMENT.md)를 따른다.

터미널 1은 실행 저장소 `healthmith-backend/`에서 `./gradlew bootRun`, 터미널 2는 `healthmith-frontend/`에서 `pnpm dev`를 실행한다. 인증서 상대 경로 때문에 백엔드 실행 위치를 지킨다. `/health` 200은 DB·Google·Gemini 성공까지 뜻하지 않는다.

## 비밀값 없는 자동 검사

```sh
# healthmith-backend/
python3 scripts/test-workout-setup.py
./gradlew test bootJar --no-daemon --console=plain
python3 scripts/check-test-results.py

# healthmith-frontend/
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm build
pnpm exec playwright install chromium
pnpm test:e2e
pnpm test:workout
```

운동 E2E는 backend jar를 먼저 만든 뒤 실행한다. 3000·8081·8091을 쓰며 기존 서버를 재사용하지 않는다. 자신의 서버만 종료하고 재시도한다. 격리 PostgreSQL·임시 JWT·테스트 생성 응답을 사용하므로 운영 Supabase·Google·Gemini 키를 넣지 않는다. 가상 카메라·합성 관절 검사는 실제 사람 인식률 검사가 아니다.

## 실패 시 확인

| 증상 | 확인 |
| --- | --- |
| 로그인 복귀 실패 | APP_URL·OAuth 공급자·redirect URL·테스트 사용자 등록 |
| 저장 실패 | 같은 Supabase 프로젝트, DB 역할·권한·TLS·migration 적용 여부 |
| 생성 대기/실패 | worker 활성화·모델 사용 가능 여부·요청 상태·서버 로그. 가짜 성공으로 대체하지 않음 |
| 카메라 시작 불가 | localhost/HTTPS·브라우저 권한·다른 앱 사용 여부 |
| 판정 불가 | 정면 구도·필요 관절 노출·조명. 횟수·단계 보존 확인 |
| Docker/Chromium 없음 | Docker 기동·Chromium 설치 후 재실행, 미실행을 통과로 적지 않음 |
| 빌드 보안 경고 | Next.js 보안 업데이트 검토. 재실행 성공과 취약점 해결을 구분 |

[검증 근거](performance/verification.md), [발표 전날·당일 확인표](demo/final-readiness.md)를 함께 따른다. 실제 로그인·생성·카메라·저장·조회가 하나라도 실패하면 전체 실서비스 흐름 완료로 기록하지 않는다.
