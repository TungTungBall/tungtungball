# 사전조사 API 계약

- 작성일: 2026-11-02
- 범위: US-01 / F-01의 입력 검사·저장·생성 요청 준비 한 항목.
- 상태: PM이 범위·부위 충돌 정책을 확인했다. 경로·필드·상태 코드·오류 코드는 서버·화면 담당이 구현 전에 검토할 기술 초안이다.
- 근거: [US-01 원문](requirements/backlog.md#us-01-사전조사-입력), [데이터 구조](DATA-MODEL.md), [첫 기능](decisions/first-feature.md).

## 공통 규칙

| 항목 | 계약 초안 |
| --- | --- |
| 본문·응답 | JSON. 요청 Content-Type은 application/json |
| 인증 | `Authorization: Bearer <사용자 액세스 토큰>`. STACK의 Supabase JWT를 서버에서 검증한다. 문서에는 실제 토큰을 넣지 않는다 |
| 소유자 | 검증한 JWT의 사용자. 요청 본문에 id·user_id·서버 생성 필드를 넣어 소유자를 지정하지 않는다 |
| 오류 | `code`, `message`, `field_errors` 배열. 배열 항목은 `field`, `code`, `message`를 가진다 |
| 저장 | 모든 검증을 통과한 뒤 한 행을 저장한다. 오류면 부분 저장·생성 요청 준비 없음 |
| LLM·게임 | 이 API에서 호출·시작하지 않는다 |

## 항목 1: 사전조사 제출 (F-01 / US-01)

| 항목 | 내용 |
| --- | --- |
| 요청 | `POST /api/survey-submissions` |
| 입력 | `answers` 객체. 하위 필드와 허용값은 DATA-MODEL.md의 answers 구조와 동일 |
| 성공 | HTTP 201. 저장한 `id`, `answers`, `generation_request_status`, `created_at` 반환 |
| 실패 | 아래 오류 표. 입력 실패 시 해당 필드 수정 안내 표시 |
| 권한 | 토큰이 없거나 검증에 실패하면 거절. user_id는 서버에서만 결정 |
| 바뀌는 상태 | 사전조사 제출 행이 생기고 내부 생성 요청 표시가 prepared가 됨. 게임은 시작 전 유지 |
| 관련 원문 조건 | 첫 기능 2절의 1~5번. 6번 조회·수정 API의 전체 검증은 후속 범위 |
| 화면이 쓰는 곳 | US-01 사전조사 입력 화면. 구체적인 경로·레이아웃은 화면 담당이 DESIGN.md에 기록 |

`prepared`는 입력 저장에 성공했다는 뜻이다. 지원 운동 필터링·Gemini용 요청 본문 생성·큐 실행·초안 생성은 US-02 범위로 남긴다. 화면은 저장 성공을 안내하고 자동으로 다음 API를 호출하거나 게임으로 이동하지 않는다.

### 입력 검사 순서

1. 사용자 JWT를 확인한다. 본문의 소유자 값으로 인증을 대체하지 않는다.
2. JSON 구조와 필드 타입을 검사한다. 루트는 `answers` 하나만, answers는 `physical_limitations`, `purpose`, `intensity`, `priority_body_parts` 네 필드만 받는다. physical_limitations는 `present`, `body_parts`, purpose는 `type`, `custom_text`만 받는다. 이 필드들은 모두 필수이고 각 객체는 null일 수 없다. 어느 깊이에서든 정의하지 않은 필드나 서버 생성 필드를 보내면 `INVALID_INPUT`으로 거절하며 저장하지 않는다.
3. 목적 5가지와 자유 입력 문장, 강도 1~10 정수, 제약 응답·부위, 우선 부위를 검사한다. 선택지 누락·공백·허용 목록 밖 값·배열 중복·제약 유무와 배열의 모순을 성공으로 저장하지 않는다. 임의의 숫자 변환이나 부위 자동 제거는 하지 않는다.
4. 제약 부위와 우선 부위의 교집합이 있으면 `BODY_PART_CONFLICT`를 반환한다. 화면에서도 같은 검사를 하고 제출을 막는다. 서버 검사는 화면 검사를 우회한 요청에도 적용한다.
5. 검사에 성공하면 서버의 사용자 식별자·시각과 `prepared`를 넣어 한 행을 저장한다. DB 실패를 성공으로 응답하지 않는다.

`purpose.type`은 데이터 문서의 목적 5가지 중 하나와 정확히 일치해야 한다. `자유 입력`이면 custom_text는 문자열이어야 하고, 앞뒤 공백을 제외한 검사 값이 비어 있으면 `INVALID_INPUT`이다. 검사에 통과하면 저장·응답에는 입력 문장 원문을 보존한다. 다른 목적이면 custom_text는 명시적인 null이어야 하며, 문자열을 보내면 값을 버리거나 null로 바꾸지 않고 오류로 거절한다. 우선 부위의 순서도 저장·응답 과정에서 유지한다.

### 오류 응답

| HTTP | 최상위 code | field_errors의 code | 발생 조건·처리 |
| --- | --- | --- | --- |
| 400 | INVALID_SURVEY | INVALID_INPUT | 필드 누락·형식·범위·배열 검사 실패. field에 실제 입력 경로를 넣고 저장하지 않음 |
| 400 | INVALID_SURVEY | BODY_PART_CONFLICT | 제약 부위와 우선 부위가 겹침. field는 answers.priority_body_parts. 우선 부위 수정 안내, 저장하지 않음 |
| 401 | UNAUTHORIZED | 없음 (빈 배열) | 인증 누락·검증 실패. 저장하지 않음 |
| 500 | SAVE_FAILED | 없음 (빈 배열) | 저장 실패. 성공·prepared 결과를 반환하지 않음 |

첫 기능에서 새 조회·수정 endpoint는 만들지 않는다. US-01의 타인 조회·수정 거절 조건은 원문에 그대로 남겨 두고 후속 API에서 확인한다. 오늘 POST의 인증 확인만으로 그 조건 전체를 통과했다고 기록하지 않는다.

## 정상 입력과 응답

가상 예시다. 요청에 user_id를 넣지 않는다.

```json
{
  "answers": {
    "physical_limitations": {"present": true, "body_parts": ["허리"]},
    "purpose": {"type": "근력", "custom_text": null},
    "intensity": 10,
    "priority_body_parts": ["상체", "하체"]
  }
}
```

HTTP 201 응답 예시:

```json
{
  "id": "10000000-0000-4000-8000-000000000002",
  "answers": {
    "physical_limitations": {"present": true, "body_parts": ["허리"]},
    "purpose": {"type": "근력", "custom_text": null},
    "intensity": 10,
    "priority_body_parts": ["상체", "하체"]
  },
  "generation_request_status": "prepared",
  "created_at": "2026-11-02T05:00:00Z"
}
```

## 부위 충돌 예시

아래 입력은 저장할 수 없다. 오류 뒤에 우선 부위를 바꿔 다시 제출하도록 안내한다. 기존에 성공한 다른 제출을 삭제하거나 바꾸지 않는다.

```json
{
  "answers": {
    "physical_limitations": {"present": true, "body_parts": ["허리"]},
    "purpose": {"type": "체력", "custom_text": null},
    "intensity": 5,
    "priority_body_parts": ["허리", "하체"]
  }
}
```

HTTP 400 응답 예시:

```json
{
  "code": "INVALID_SURVEY",
  "message": "입력 내용을 확인해 주세요.",
  "field_errors": [
    {
      "field": "answers.priority_body_parts",
      "code": "BODY_PART_CONFLICT",
      "message": "운동할 수 없는 부위가 우선 부위에 포함되어 있습니다. 우선 부위를 수정해 주세요."
    }
  ]
}
```

## 아직 없는 항목

US-01 조회·수정과 중복 제출 처리, US-02 생성 실행·초안 조회, 확정·반려·게임·설문 API는 이번 계약에서 구현하지 않는다. JWT 프로젝트 설정·실제 배포 주소·CORS·SQL·테스트 실행 결과도 이 문서의 예시로 완료 처리하지 않는다.
