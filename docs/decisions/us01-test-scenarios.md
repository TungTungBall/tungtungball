# US-01 테스트 시나리오

- 작성일: 2026-11-03
- 상태: 테스트 담당 시나리오 초안. 실행 저장소에 테스트 코드 초안을 작성했고 구현 전 실패 기준을 확인했다.
- 기준: [첫 기능 2절의 기존 인수 조건 1~5](first-feature.md#2-완성-기준-기존-인수-조건-원문), [백로그 US-01](../requirements/backlog.md#us-01-사전조사-입력), [API 계약](../API.md), [데이터 구조](../DATA-MODEL.md).
- 시나리오 번호는 사례를 구분하는 번호이며 새 인수 조건이 아니다.

## 공통 전제와 기본 입력

- 게임은 시작 전이다. 각 사례는 아래의 유효 입력에서 지정한 필드만 바꾸며, 변형 입력은 서로 독립 실행한다.
- 요청은 `POST /api/survey-submissions`, `Content-Type: application/json`이다. 테스트에서는 인증이 필요한 경로에 `mockUser()`를 적용한다. 이는 실제 Supabase JWT 검증을 통과한 결과로 기록하지 않는다.
- 성공은 API 계약의 HTTP 201, 응답·저장된 answers, `generation_request_status=prepared`로 확인한다. `prepared`는 입력 저장을 뜻하며 실제 LLM 요청 본문·초안 생성은 US-02 범위다.
- 실패 입력은 API 계약에 적힌 400 `INVALID_SURVEY` 및 `field_errors`를 확인하고, 저장소/저장 모의 객체에 새 행이 없는지 확인한다.
- 실제 Supabase 저장, RLS, 사용자 A/B 접근은 이 시나리오 범위에서 실행하지 않는다. 인증 모의 결과와 실제 JWT·DB 결과를 섞어 기록하지 않는다.

## 테스트 코드 작성 및 현재 실행 결과

- 테스트 전용 브랜치: `test/18-us01-scenarios` (실행 저장소).
- 테스트 파일: `healthmith-backend/src/test/java/tungtungball/healthmithbackend/Us01SurveySubmissionTest.java`.
- 기준 main: `97aeafd` (공통 기반과 API smoke 테스트가 포함된 상태).
- 실행 명령: `healthmith-backend/`에서 `./gradlew test --tests 'tungtungball.healthmithbackend.Us01SurveySubmissionTest'`.
- 2026-11-03 Windows 실행: main/test 컴파일 통과, 18개 테스트 실행, 18개 실패. 모든 요청이 기대한 `201`/`400` 대신 `404 NOT_FOUND`를 받았다. `/api/survey-submissions` 구현이 아직 없어 발생한 RED 기준이며, API 동작이 확인된 결과는 아니다. Mac 실행 결과는 별도로 기록한다.

```json
{
  "answers": {
    "physical_limitations": {"present": false, "body_parts": []},
    "purpose": {"type": "체력", "custom_text": null},
    "intensity": 5,
    "priority_body_parts": ["하체", "상체"]
  }
}
```

## 기존 인수 조건별 시나리오

| 사례 | 조건 | 입력·상황 | 기대 결과 | 확인 방법 |
| --- | --- | --- | --- | --- |
| 01 | 1 | 기본 입력을 제출한다. | HTTP 201. 제출 행이 저장되고 `generation_request_status=prepared`; 게임은 시작 전으로 유지된다. 입력한 answers가 보존된다. | 인증된 통합 요청 후 응답과 테스트 저장소의 행을 대조한다. 게임 상태가 바뀌지 않고 LLM/초안 생성 호출이 없음을 확인한다. |
| 02 | 1 | 기본 입력에서 `physical_limitations`를 `present=true`, `body_parts=["허리"]`로 바꿔 제출한다. | HTTP 201. 제약 부위와 우선 부위가 별도 필드로 저장·응답되고, 시작 전 상태와 `prepared`가 유지된다. | 응답 JSON과 테스트 저장소의 두 배열 및 상태를 대조한다. |
| 03 | 2 | 목적을 `체력`, `감량`, `근력`, `자세`, `자유 입력`으로 각각 설정한다. 비자유 입력은 `custom_text=null`, 자유 입력은 유효한 문장을 보낸다. | 화면에 다섯 선택지가 제공된다. 각 목적이 API 허용값과 일치하고 유효 요청은 HTTP 201이다. | 화면 선택지를 확인하고 각 요청을 독립 실행해 응답의 `answers.purpose`를 확인한다. |
| 04 | 2 | 자유 입력 목적 문장 앞뒤에 공백이 있는 유효 문자열을 보낸다. | 공백만 제외한 검사 결과가 비어 있지 않으면 HTTP 201이며 원문 문자열이 저장·응답에서 그대로 보존된다. 실제 생성 요청 본문 포함 여부는 이번 API 계약 범위 밖이다. | 요청 문자열과 응답·테스트 저장소의 `answers.purpose.custom_text`를 정확히 비교한다. |
| 05 | 3 | 나머지를 유효하게 두고 강도 1, 강도 10을 각각 제출한다. 제약 부위와 우선 부위도 서로 다른 값·순서로 설정한다. | 두 경계값 모두 HTTP 201. 두 부위 배열은 별도 필드에서 각각 입력한 순서로 보존된다. | 두 요청을 독립 실행하고 응답과 테스트 저장소를 비교한다. |
| 06 | 4 | `intensity`를 누락한다. | HTTP 400, 최상위 `INVALID_SURVEY`, 강도 경로의 `INVALID_INPUT`; 새 행과 `prepared`가 없다. | 응답 코드·field 경로를 확인하고 저장소 쓰기가 발생하지 않았는지 확인한다. |
| 07 | 4 | 강도를 0과 11로 각각 제출한다. | 각 요청이 HTTP 400 `INVALID_SURVEY`; 강도 경로에 `INVALID_INPUT`; 저장되지 않는다. | 각각 독립 실행해 오류 응답과 저장소 쓰기 여부를 확인한다. |
| 08 | 4 | 목적을 선택하지 않은 상태(필수 `purpose.type` 누락 또는 null)를 제출한다. | HTTP 400 `INVALID_SURVEY`; 목적 경로의 `INVALID_INPUT`; 저장되지 않는다. | 요청 응답의 오류 경로와 저장소 쓰기 여부를 확인한다. 화면에서는 선택 전 제출 시 목적 오류 표시를 확인한다. |
| 09 | 4 | `purpose.type="자유 입력"`에 공백만 있는 `custom_text`를 제출한다. | HTTP 400 `INVALID_SURVEY`; 자유 입력 문장 경로의 `INVALID_INPUT`; 저장되지 않는다. | 오류 필드 경로와 저장소 쓰기 여부를 확인한다. |
| 10 | 5 | `physical_limitations.present=true`, `body_parts=[]`로 제출한다. | 화면에 제약 부위 오류가 표시된다. 서버는 HTTP 400 `INVALID_SURVEY`와 제약 부위 경로의 `INVALID_INPUT`을 반환하며 저장하지 않는다. | 화면 오류를 확인하고 인증된 서버 요청도 독립 실행한다. 응답·저장소 쓰기 여부를 확인한다. |

## API·PM 결정의 추가 시나리오

아래는 인수 조건 번호를 새로 만들지 않는다. API의 검증 규칙과 PM이 확인한 부위 충돌 정책을 검사한다.

| 사례 | 입력·상황 | 기대 결과 | 확인 방법 |
| --- | --- | --- | --- |
| 11 | `present=false`인데 `body_parts=["허리"]`를 보낸다. | API가 모순된 제약 응답·부위 입력을 유효하게 저장하지 않는다. | HTTP 400 `INVALID_SURVEY`/`INVALID_INPUT`, 저장소 쓰기 없음을 확인한다. 세부 field 경로는 구현 전에 API 오류 계약과 대조한다. |
| 12 | `present=true`, 제약 부위 `["허리"]`, 우선 부위 `["허리", "하체"]`를 보낸다. | 화면은 제출을 막고 우선 부위 수정 안내를 표시한다. 우회 서버 요청은 HTTP 400 `INVALID_SURVEY`, `field=answers.priority_body_parts`, `code=BODY_PART_CONFLICT`; 저장·`prepared`가 없다. | 화면 동작과 인증된 서버 요청을 따로 확인하고, 오류 응답 및 저장소 쓰기 여부를 확인한다. |

## 범위에서 제외하거나 미정으로 남기는 항목

- backlog US-01 조건 6의 사용자 A/B 조회·수정 권한은 이번 기능에 조회·수정 API가 없으므로 테스트하지 않는다.
- 실제 Supabase JWT 검증, RLS, 사용자 A/B 직접 Data API 접근은 인증·테스트 계정 준비 후 별도로 확인한다. `mockUser()` 검증을 실제 JWT 결과로 기록하지 않는다.
- 네트워크 응답 유실 뒤 재전송, 중복 제출 방지, 입력값 유지 등 문서가 정하지 않은 동작은 기대값으로 단정하지 않는다.
- 잘못된 Content-Type, 미지원 HTTP 메서드의 상태·오류 코드는 API 계약에 구체화되지 않아 별도 결정 전에는 고정하지 않는다.
- 실제 생성 요청 본문, Gemini 호출, 커리큘럼 초안 생성·게임 시작은 US-02 이후다. 이번 단계에서는 `prepared`와 게임 시작 전 상태까지만 확인한다.

## 테스트 구현 시 적용

- 서버 테스트 인증은 팀 지침대로 `mockUser()`를 사용한다. 실제 JWT/RLS 테스트는 별도 환경으로 분리한다.
- 각 입력 변형은 독립 테스트로 작성한다. 실패 하나가 다른 변형의 실행을 건너뛰게 하지 않는다.
- 테스트 이름은 `describe("US-01 사전조사 입력")` 아래에 경로 라벨을 포함한 `it("(실패·거절) ...")` 형식으로 쓴다. 기반 검사는 `smoke`로 표시한다.
- 구현 PR에 테스트 파일을 넣지 않는다. 테스트 PR 전 CODE-STYLE 확인 명령 C7·C8을 실행한다. 기대값은 원문 인수 조건이나 API 계약이 바뀔 때만 바꾼다.

