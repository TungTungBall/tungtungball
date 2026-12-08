# 사전조사 API 계약

> 2026-12-08 대조: 아래 초기 기준·체크 표시는 당시 기록으로 보존한다. 현재 구현 차이는 [제안서 v2 변경 요약](proposal/proposal-v2.md), 실행은 [RUNBOOK](RUNBOOK.md), 검증·미완료는 [검증 근거](performance/verification.md)를 따른다. 기존 인수 조건을 소급 완료 처리하지 않았다.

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

### 요청 필드

루트와 하위 객체의 필드는 모두 필수다. 선택하지 않은 자유 입력 목적도 custom_text 키를 생략하지 않고 null로 보낸다. 아래 부위 목록은 데이터 모델과 같으며 실제 지원 운동의 확정을 뜻하지 않는다. 사전조사 부위에 `기타`는 제공하지 않는다(2026-11-05 개발자1·2 결정, [데이터 모델](DATA-MODEL.md#answers-구조)).

| JSON 경로 | 타입·허용값 | 검사·보존 규칙 |
| --- | --- | --- |
| answers | 객체 | 정의한 하위 필드 네 개만 허용 |
| answers.physical_limitations | 객체 | present·body_parts만 허용 |
| answers.physical_limitations.present | boolean | true·false만 허용. 문자열·숫자 변환 없음 |
| answers.physical_limitations.body_parts | 문자열 배열 | `상체`, `하체`, `허리`. 중복 없음. present=false면 빈 배열, true면 1개 이상 |
| answers.purpose | 객체 | type·custom_text만 허용 |
| answers.purpose.type | 문자열 | `체력`, `감량`, `근력`, `자세`, `자유 입력` 중 하나와 정확히 일치 |
| answers.purpose.custom_text | 문자열 또는 null | 자유 입력이면 공백뿐이지 않은 문자열. 다른 목적이면 명시적인 JSON null. 유효한 문자열 원문 보존 |
| answers.intensity | 정수 | 1~10. 문자열·소수·boolean 거절 |
| answers.priority_body_parts | 문자열 배열 | `상체`, `하체`, `허리` 중 1개 이상, 중복 없음. 입력 순서 보존. 제약 부위와 겹치면 거절 |

서버 생성 필드인 id·user_id·generation_request_status·created_at은 어느 요청에도 추가하지 않는다. 비정상 입력을 기본값으로 채우거나, 부위를 자동 제거하거나, 자유 입력을 임의로 잘라 저장하지 않는다. 자유 입력 최대 길이·요청 본문 크기 제한은 미정이다.

### 성공 응답 필드

| 필드 | 타입·값 | 의미 |
| --- | --- | --- |
| id | UUID 문자열 | 저장한 사전조사 제출 식별자 |
| answers | 요청과 같은 구조 | 검증·저장한 입력 값. 목적 원문과 부위 배열 순서 유지 |
| generation_request_status | 문자열 `prepared` | 입력 저장 성공. Gemini 호출·큐 등록·초안 생성 성공을 뜻하지 않음 |
| created_at | UTC ISO 8601 문자열 | 서버가 기록한 저장 시각 |

응답에는 user_id·JWT·외부 서비스 키를 넣지 않는다. POST 성공은 새 제출 한 건이며 기존 제출을 덮어쓰지 않는다. 반환한 id를 조회할 GET 경로가 이미 존재한다고 가정하지 않는다.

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

### 오류 필드와 화면 처리

| 응답 항목 | 사용 방법 |
| --- | --- |
| code | 화면이 오류 종류를 분기하는 안정적인 코드. message 문장을 비교해 분기하지 않음 |
| message | 사용자에게 보여 줄 전체 안내. DB 내부 오류·토큰·입력 전체를 포함하지 않음 |
| field_errors | 필드 오류 배열. 인증·저장 오류에서는 빈 배열 |
| field_errors[].field | `answers.intensity`처럼 요청 필드 경로. 부위 충돌은 `answers.priority_body_parts` |
| field_errors[].code | INVALID_INPUT 또는 BODY_PART_CONFLICT |
| field_errors[].message | 해당 입력을 수정할 수 있도록 안내하는 문장 |

여러 오류를 한 번에 반환할지, 첫 오류만 반환할지와 배열 항목 순서는 아직 미정이다. 화면은 오류 개수·순서에 의존하지 않는다. JSON 파싱 실패·잘못된 Content-Type·본문 크기 초과·허용하지 않은 HTTP 메서드·예상 밖 서버 예외의 상태 코드와 공통 오류 변환은 구현 전에 추가로 합의한다. 위 오류 표가 프레임워크의 모든 오류까지 이미 처리한다는 뜻은 아니다.

| 결과 | 화면 처리 초안 |
| --- | --- |
| 201 | 저장 성공과 생성 요청 준비 표시. 게임은 시작 전 유지 |
| 400 | 입력 값을 유지하고 해당 필드 수정 안내. 부위 충돌은 우선 부위 수정 안내 |
| 401 | 인증 상태 확인 안내. 토큰 갱신·로그인 화면 이동 방식은 인증 구현 시 결정 |
| 500 | 저장 실패 안내. 성공한 제출이나 prepared 결과로 표시하지 않음 |
| 타임아웃·연결 끊김 | 저장 여부를 확정할 수 없음을 안내. 자동 재전송 정책은 미정 |

서버에서 INSERT가 완료된 뒤 응답만 유실될 수 있다. 현재 계약은 성공한 POST마다 새 id를 발급하고 멱등성 키를 정의하지 않았으므로 재전송 시 중복 행이 생길 수 있다. 네트워크 오류를 곧바로 저장 실패로 단정하거나 중복 방지가 구현됐다고 표시하지 않는다.

### 인증·저장·외부 전송

- 브라우저는 Supabase 사용자 액세스 토큰을 WebFlux API에 전달한다. 토큰 누락·만료·서명 등 검증 실패는 401이며 요청 본문의 소유자 값으로 대체할 수 없다.
- 서버는 검증한 JWT의 사용자 ID로 한 행을 저장한다. Data API에는 publishable key와 해당 사용자 JWT를 전달하며 RLS로 소유권을 검사한다. 일반 요청에서 service role·secret key로 우회하지 않는다.
- 한 INSERT에 user_id·answers·prepared를 기록하고 id·created_at은 DB 기본값으로 함께 생긴다. 저장 결과를 확인하기 전에 201을 반환하지 않는다. RLS·DB 제약은 [데이터 모델](DATA-MODEL.md#소유권과-rls)의 기술 초안과 함께 구현한다.
- 이번 요청은 신체 제약 선택값을 서버에 저장하지만 Gemini에는 보내지 않는다. 카메라 영상·관절 좌표·이름·연락처·구체적인 의료 이력을 위한 필드는 추가하지 않는다.
- 자유 입력을 후속 LLM 호출에 그대로 붙이지 않는다. US-02의 식별 정보 전송 방지·지원 운동 필터링은 후속 생성 API에서 검증한다.
- 실제 API 호스트·허용 출처·JWT issuer와 공개키 설정·환경변수 이름은 실제 연동에서 정한다. GET /health 연결 성공은 이 POST의 인증·CORS·DB 연동 성공을 뜻하지 않는다.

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

## 입력 오류·인증·저장 실패 예시

모두 문서용 가상 응답이다. 실제 서버에서 받은 결과나 테스트 통과 기록이 아니다. 오류 message 문장은 화면 담당 검토 대상이며 분기는 code를 기준으로 한다.

강도 0을 보냈을 때의 HTTP 400 예시:

```json
{
  "code": "INVALID_SURVEY",
  "message": "입력 내용을 확인해 주세요.",
  "field_errors": [
    {
      "field": "answers.intensity",
      "code": "INVALID_INPUT",
      "message": "운동 강도는 1부터 10까지의 정수로 입력해 주세요."
    }
  ]
}
```

인증 누락·검증 실패의 HTTP 401 예시:

```json
{
  "code": "UNAUTHORIZED",
  "message": "인증 상태를 확인해 주세요.",
  "field_errors": []
}
```

저장 실패의 HTTP 500 예시:

```json
{
  "code": "SAVE_FAILED",
  "message": "사전조사를 저장하지 못했습니다. 잠시 후 다시 시도해 주세요.",
  "field_errors": []
}
```

## 계약 대조용 사례

아래는 기존 계약에서 도출한 검토 사례다. 백로그의 인수 조건이나 첫 기능 문서의 테스트 담당 칸을 대신 작성하거나 통과 처리한 것이 아니다. 각 오류 사례는 명시한 항목 외에는 정상 입력을 사용한다.

| 입력·상황 | 기대 계약 결과 |
| --- | --- |
| 제약 없음(false·빈 배열), 체력·custom_text=null, 강도 1, 우선 부위 [하체, 상체] | 201, 입력 값·순서 보존, prepared |
| 정상 예시처럼 제약 [허리], 강도 10, 우선 부위 [상체, 하체] | 201, 제약·우선 부위 별도 저장 |
| 자유 입력·custom_text=`  오래 걷고 싶다  ` | 201, 앞뒤 공백을 포함한 문장 보존 |
| 강도 누락·0·11·문자열·소수·boolean 각각 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| 자유 입력 목적이 공백뿐이거나 custom_text 누락 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| 자유 입력 외 목적에 문자열 custom_text | 400 / INVALID_SURVEY / INVALID_INPUT, 자동 null 변환 없음 |
| 제약 true·빈 배열 또는 false·비어 있지 않은 배열 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| 우선 부위 빈 배열·중복·허용 목록 밖 값 각각 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| 제약 [허리], 우선 부위 [허리, 하체] | 400 / INVALID_SURVEY / BODY_PART_CONFLICT, 저장 없음 |
| 루트에 user_id 추가 또는 하위 객체에 미정의 필드 추가 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| 필수 객체 null·배열 대신 문자열 | 400 / INVALID_SURVEY / INVALID_INPUT, 저장 없음 |
| JWT 누락·만료·검증 실패 각각 | 401 / UNAUTHORIZED, 저장 없음 |
| DB 저장 실패 | 500 / SAVE_FAILED, 성공 응답 없음 |
| 응답 유실 뒤 동일 요청 재전송 | 중복 방지 보장 없음. 재전송이 저장에 성공하면 새 id 생성 |

## 구현 전 확인 사항

| 확인할 항목 | 확인 역할·시점 |
| --- | --- |
| 필드·선택지·정상 및 오류 응답과 화면 연결 | 서버·화면 담당, 구현 전 |
| JSON 파싱·HTTP 계층 오류 변환과 복수 필드 오류 반환 방식 | 서버·화면 담당, 구현 전 |
| JWT 실제 설정·RLS·테이블 권한·DB 제약 | 서버 담당·테크리더, 연동 전 |
| 자유 입력 길이·본문 크기·재전송·중복 처리 정책 | PM·서버·화면 담당, 해당 정책 구현 전 |
| 기존 조건과 PM 부위 충돌 정책의 실제 검증 | 테스트 담당, 구현 전 사례 확정 후 구현에서 실행 |

## 아직 없는 항목

US-01 조회·수정과 중복 제출 처리, US-02 생성 실행·초안 조회, 확정·반려·게임·설문 API는 이번 계약에서 구현하지 않는다. JWT 프로젝트 설정·실제 배포 주소·CORS·SQL·테스트 실행 결과도 이 문서의 예시로 완료 처리하지 않는다.
