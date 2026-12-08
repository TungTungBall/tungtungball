# 최종 발표 검증 근거

2026-12-08, 실행 저장소 기준 `cc6c22c4838b16eb03ef212e6f0c6fbb961a354c`. 새 작업 폴더에서 고정 lockfile로 설치하고 실행했다. 이후 변경은 안내 문서·설정·이미지이며 제품 코드를 바꾸지 않았다.

## 이번 로컬 검사

macOS arm64, Node 24.20.0, pnpm 11.25.0, JDK 21, Docker PostgreSQL Testcontainers, Chromium 데스크톱·Pixel 7 에뮬레이션.

| 검사 | 실제 결과 |
| --- | --- |
| pnpm install --frozen-lockfile | 성공 |
| pnpm lint / pnpm typecheck | 각각 통과 |
| pnpm test:unit | 22개 파일·261개 통과 |
| ./gradlew test bootJar | 성공 |
| python3 scripts/check-test-results.py | 364개·실패 0·오류 0·건너뜀 0, 32 suites |
| pnpm build | 첫 실행 Next.js 보안 경고로 종료, 같은 명령 재실행 성공 |
| pnpm test:e2e | 26개 통과 |
| pnpm test:workout | 22개 통과 |

빌드 재실행 성공은 보안 경고 해결을 뜻하지 않는다. 배포 전 Next.js 보안 업데이트를 검토해야 한다. 실제 휴대폰·Safari·실시간 여러 사람 웹캠·실제 Gemini 호출·운영 배포는 이번 검사에 포함하지 않았다. 운동 E2E는 실제 격리 DB와 Spring을 쓰지만 임시 JWT·테스트 생성 응답·가상 카메라/합성 관절을 사용한다.

## CI 근거

- [같은 main의 백엔드 CI](https://github.com/TungTungBall/tungtungball-dev/actions/runs/48016334938)
- [같은 main의 프론트 CI](https://github.com/TungTungBall/tungtungball-dev/actions/runs/48016335199)

위 실행의 검사 범위는 두 workflow 원문을 따른다. CI artifact 보존은 7일이므로 결과 요약과 테스트 원본 경로를 함께 기록한다. CI 성공과 다른 팀원 Mac 실행은 별개다.

## 조건과 검사 연결

| 조건 | 검사 근거 |
| --- | --- |
| 조사 저장·수정·재조회·버전 충돌 | tests/workout-e2e/survey-v2.spec.ts |
| 5단계 완료·선택 설문·다음 추천 | tests/workout-e2e/cycle.spec.ts |
| 추적 누락 시 횟수·단계 보존 | 같은 파일의 추적 누락·화면 숨김 검사, DB counts·stage 비교 |
| 제한된 무릎 푸시업 시작 차단 | 같은 파일의 무릎 통증 검사 |
| 새 네 부위 선택·판정기·횟수 저장 | tests/workout-e2e/body-parts.spec.ts |
| 카메라 판정 경계·데이터셋 | tests/unit/frontal-*.test.ts, pose-dataset.test.ts |

데이터셋 판정 한계는 [부위별 운동 기록](https://github.com/TungTungBall/tungtungball-dev/blob/main/docs/body-part-exercises.md)을 따른다. 광학 모션 캡처 결과를 웹캠 정확도로 바꾸어 표현하지 않는다. 목의 독립 양성 holdout은 아직 없다.

## 일부러 틀린 구현을 넣은 기록

[첫 기능 11/5 기록](../decisions/first-feature.md)에 10가지 단일 변경을 적용·복구한 결과가 있다. 목적 허용목록 제거는 기존 69개 검사가 놓쳤고, 미등록 목적 입력 검사를 추가한 뒤 3개 실패로 검출했다. 발표에는 이 놓친 사례와 보완 과정을 함께 제시한다. 이번 12/8에는 같은 mutation을 다시 실행하지 않았다.

## 완료로 표시하지 않은 항목

공유 Supabase 새 운동 SQL 적용 여부, 실제 Google·Gemini·웹캠 연속 흐름, 실제 휴대폰 성능·인식률, 배포 URL, 전원 실행·개인 회고, 최종 PPT·영상·클래스룸 제출은 별도 확인이다. [준비표](../demo/final-readiness.md)의 12/13 밤·12/14 아침 확인은 미래 일정이므로 미실행이다.
