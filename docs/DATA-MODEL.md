# 사전조사 데이터 구조

> 2026-12-08 대조: 아래 초기 기준·체크 표시는 당시 기록으로 보존한다. 현재 구현 차이는 [제안서 v2 변경 요약](proposal/proposal-v2.md), 실행은 [RUNBOOK](RUNBOOK.md), 검증·미완료는 [검증 근거](performance/verification.md)를 따른다. 기존 인수 조건을 소급 완료 처리하지 않았다.

- 작성일: 2026-11-02
- 범위: US-01 / F-01 — 입력 검사·저장·커리큘럼 생성 요청 준비.
- 상태: PM이 범위·부위 충돌 정책을 확인했다. 2026-11-05 개발자1이 실행 저장소 main의 SQL(#23, `supabase/migrations/`)과 저장 API(#16, PR #27)를 대조해 생성 값 책임·권한·부위 선택지를 맞췄다. 실제 Supabase 프로젝트의 사용자 A/B 권한 검증은 아직 없다.
- 근거: [US-01 원문](requirements/backlog.md#us-01-사전조사-입력), [PM 결정](decisions/first-feature.md#pm이-확인한-결정), [STACK](STACK.md#데이터베이스).

## 모델과 필드

첫 기능은 `survey_submissions` 한 모델로 시작한다. 사전조사 한 건을 저장하면서 생성 요청이 준비됐음을 같은 행에 기록한다. 별도 생성 작업·큐·게임·커리큘럼 레코드는 만들지 않는다.

| 모델 | 필드 | 타입 | 필수 | 설명 | 연결된 기능 ID |
| --- | --- | --- | --- | --- | --- |
| survey_submissions | id | UUID | 예 | DB 기본값(`gen_random_uuid()`)으로 만든 제출 식별자. API 요청 본문에서도, Data API INSERT에서도 지정하지 않는다 | F-01 |
| survey_submissions | user_id | UUID | 예 | 검증한 Supabase JWT의 사용자 식별자. 요청 본문에서는 받지 않는다 | F-01 |
| survey_submissions | answers | JSON 객체 | 예 | 아래 입력 구조. 유효한 제출 값을 저장한다 | F-01 |
| survey_submissions | generation_request_status | 문자열 `prepared` | 예 | 입력이 저장되어 후속 생성 작업에서 참조할 수 있다는 내부 표시. LLM 호출·초안 생성 성공을 뜻하지 않는다 | F-01 |
| survey_submissions | created_at | UTC 시각 | 예 | DB 기본값(`now()`)으로 기록하는 저장 시각. 지정하지 않는다. API는 UTC ISO 8601로 반환한다 | F-01 |

API와 저장 데이터는 같은 필드 이름·값을 쓴다. `user_id`는 응답에도 내보내지 않고 서버에서 소유권 검사에 사용한다. 요청·응답 항목은 [API 계약](API.md#항목-1-사전조사-제출-f-01--us-01)을 따른다.

### answers 구조

| 필드 | 타입 | 입력·보존 규칙 |
| --- | --- | --- |
| physical_limitations | 객체 | `present`는 제약 유무(boolean), `body_parts`는 제약 부위 문자열 배열. 제약 없음은 `false`와 빈 배열로 표현한다 |
| purpose | 객체 | `type`은 `체력`, `감량`, `근력`, `자세`, `자유 입력` 중 하나와 정확히 일치한다. `custom_text`는 자유 입력에서 필수 문자열이며 공백뿐인 문장은 거절한다. 다른 유형에서는 명시적인 null만 허용한다 |
| intensity | 정수 | 1~10. 누락·0·11은 오류이며 소수·문자열을 임의로 정수로 바꾸지 않는다 |
| priority_body_parts | 문자열 배열 | 우선 운동할 부위를 높은 우선순위부터 저장한다. 제약 부위 배열과 별개다 |

answers의 네 필드, physical_limitations의 `present`·`body_parts`, purpose의 `type`·`custom_text`는 모두 필수다. 객체는 null일 수 없고 정의하지 않은 추가 필드도 받지 않는다. 잘못된 입력은 API의 `INVALID_INPUT`으로 거절한다. 자유 입력 문장은 공백 검사 때만 앞뒤 공백을 제외하며, 유효한 원문은 저장·응답에서 바꾸지 않는다.

부위 값은 기존 US-02에 나온 `상체`, `하체`, `허리` 세 가지다. 이는 실제 지원 운동·운동별 매핑의 확정이 아니다.

**사전조사 부위의 `기타` (2026-11-05 개발자1·2 결정): 제공하지 않는다.** 이유: ① US-02는 신체 제약 부위의 운동을 지원 목록에서 먼저 빼야 하는데, `기타`는 어떤 운동을 뺄지 정할 매핑이 없다. ② 자유 서술로 받으면 질환·부상 이력이 서버에 남고 LLM 전송 금지 범위가 넓어진다. ③ API·SQL(#23)·서버(#16)·화면(#17)이 이미 세 가지로 맞춰져 있다. 따라서 DESIGN M02 시안의 `기타`는 구현하지 않고, 운동 후 설문(US-07)의 통증 `기타`와는 별개로 유지한다. 실제 사용자 요구로 다시 필요해지면 US-02 부위 매핑과 함께 API·SQL·화면·테스트를 같이 바꾼다.

## 관계와 저장

- 검증한 사용자 1명 → 사전조사 제출 여러 건. 각 제출의 소유자는 서버가 JWT에서 정한다.
- API 한 번의 성공은 행 하나의 저장이다. 저장 실패 시 성공 응답이나 `prepared` 결과를 반환하지 않는다.
- 동일 요청의 재전송·중복 제출 정책은 US-01 원문에 정해져 있지 않다. 이번 초안은 성공한 POST마다 새 id를 발급하며 중복 방지를 구현했다고 주장하지 않는다.
- Supabase Data API 접근은 STACK의 사용자 JWT 전달·RLS 기준을 따른다. 일반 요청에 service role로 권한 검사를 우회하지 않는다.
- 조회·수정 API와 US-02의 생성 실행은 후속 범위다. 기존 제출을 덮어쓰거나 저장 직후 Gemini를 호출하지 않는다.

## PostgreSQL 저장 설계 (기술 초안)

아래는 위 논리 모델과 실행 저장소의 마이그레이션 `supabase/migrations/20261103000000_create_survey_submissions.sql`·`20261103010000_restrict_survey_submission_columns.sql`(#23)을 대조한 결과다. SQL은 실행 저장소가 기준이며, 이 표와 다르면 SQL을 따르고 이 문서를 고친다. 실제 Supabase 프로젝트에서 사용자 A/B의 권한 검증은 아직 하지 않았다.

| 컬럼 | PostgreSQL 타입 | 키·제약 | 값 생성 책임 |
| --- | --- | --- | --- |
| id | `uuid` | PRIMARY KEY, NOT NULL, DEFAULT `gen_random_uuid()` | DB 기본값. 사용자(authenticated)에게 이 컬럼의 INSERT 권한이 없다 |
| user_id | `uuid` | NOT NULL, `auth.users(id)` 참조 | 서버가 검증한 JWT의 사용자 ID를 넣고, RLS가 `auth.uid() = user_id`로 다시 확인 |
| answers | `jsonb` | NOT NULL, 최상위 JSON 객체 | 서버가 아래 검사를 통과한 입력 저장 |
| generation_request_status | `text` | NOT NULL, `prepared`만 허용하는 CHECK | 서버가 저장 시 `prepared`로 지정 |
| created_at | `timestamptz` | NOT NULL, DEFAULT `now()` | DB 기본값. 사용자에게 이 컬럼의 INSERT 권한이 없다. API는 UTC ISO 8601로 직렬화 |

`answers`를 JSONB로 묶는 이유는 사전조사 한 건을 하나의 입력 스냅샷으로 저장하고, 첫 기능에서 하위 항목별 조회·수정을 제공하지 않기 때문이다. 우선순위는 JSON 배열 순서로 표현한다. JSON 객체 키의 출력 순서나 공백까지 원본 요청과 같아야 한다는 뜻은 아니다. 자유 입력 문자열 내용은 앞뒤 공백을 포함해 보존한다.

`user_id` 외래 키의 계정 삭제 시 동작은 보관·삭제 정책과 함께 결정한다. 자동 연쇄 삭제나 사용자별 제출 수 제한을 이 초안만으로 확정하지 않는다. 기본 키 외에 사용자별 접근을 위한 `user_id` 인덱스를 제안한다. 사용자별 최신 제출 조회용 복합 인덱스와 JSONB 검색 인덱스는 후속 조회 요구가 정해진 뒤 검토한다. `user_id`나 `answers`에 UNIQUE를 걸어 여러 제출을 막지 않는다.

### 저장 전 불변 조건

다음은 기존 API 검사를 저장 관점에서 모은 것이다. 새로운 인수 조건이나 테스트 통과 기록이 아니다.

| 대상 | 저장할 수 있는 값 |
| --- | --- |
| 객체 구조 | API에서 정의한 필수 필드만 존재. 누락·추가 필드·객체 null 거절 |
| physical_limitations.present | JSON boolean. 문자열 `"true"`·`"false"`를 변환하지 않음 |
| physical_limitations.body_parts | 허용 부위 문자열 배열, 중복 없음. present=false면 빈 배열, true면 1개 이상 |
| purpose | type은 목적 선택지 5개 중 하나. 자유 입력이면 공백뿐이지 않은 문자열, 그 외 custom_text는 JSON null |
| intensity | JSON 숫자 중 정수 1~10. 문자열·소수·boolean 거절 |
| priority_body_parts | 허용 부위 문자열 배열, 1개 이상·중복 없음. 사용자가 정한 순서 유지 |
| 두 부위 배열 | 교집합 없음. 충돌 시 저장·prepared 표시 모두 거절 |
| 서버 생성 필드 | id·user_id·generation_request_status·created_at을 요청에서 지정할 수 없음 |

서버에서 모든 입력 검사를 수행한다. DB의 NOT NULL만으로 JSON 내부 누락이나 JSON null을 막을 수 있다고 보지 않는다. DB에도 JSON 객체 타입과 내부 구조·범위의 방어 제약을 두는 방향으로 검토하며, 실제 마이그레이션은 위 조건과 동일하게 작성해야 한다. Data API 직접 접근이 가능하므로 서버 검증만으로 DB에 잘못된 입력이 들어오지 않는다고 주장하지 않는다.

### 소유권과 RLS

| 접근 | 정책 설계안 |
| --- | --- |
| 인증 없는 접근 | 사전조사 테이블의 읽기·쓰기 허용 안 함. Supabase 익명 인증으로 발급받은 유효한 사용자 JWT와 구분 |
| INSERT | 인증한 사용자의 `auth.uid()`와 새 행의 user_id가 일치하는 WITH CHECK 정책. 서버도 본문 대신 JWT로 소유자 결정 |
| SELECT | 소유 행만 허용하는 `auth.uid() = user_id` USING 정책 제안. POST 저장 결과 반환에 필요한 권한을 검토하며 조회 endpoint 추가와 구분 |
| UPDATE·DELETE | 첫 기능에서는 허용 정책을 추가하지 않음. 후속 수정·삭제 계약이 생기면 별도 검토 |
| 서버의 Data API 호출 | publishable key와 사용자 JWT 전달. 일반 요청에 service role·secret key 사용 안 함 |

RLS 활성화와 역할별 테이블 권한을 함께 설정해야 한다. 소유권 정책은 입력 구조 검사를 대신하지 않는다. 실제 Supabase 프로젝트에서 사용자 A·B의 접근과 직접 Data API 요청을 확인하기 전에는 권한 검증 완료로 기록하지 않는다. 정책·권한·DB 제약의 구체적인 SQL은 구현 전 검토 대상이다.

### 저장 수명과 실패 처리

1. JWT 확인 → 입력 구조·값 검사 → 부위 충돌 검사 순서로 처리한다.
2. `user_id`·`answers`·`generation_request_status=prepared` 세 컬럼만 한 번에 INSERT한다(`Prefer: return=representation`). id·created_at은 DB 기본값이 채운다. 입력 저장과 prepared 표시를 나눠 저장하지 않는다.
3. 돌려받은 한 행의 id·created_at이 있고 answers·prepared가 보낸 값과 같은지 확인한 뒤 HTTP 201을 반환한다. user_id는 Data API에 요청하지도, 응답에 넣지도 않는다(`select=id,answers,generation_request_status,created_at`).
4. DB 저장 실패 시 SAVE_FAILED로 처리한다. 오류 메시지·로그에 토큰이나 사전조사 전체 내용을 그대로 남기지 않는다.

저장은 성공했지만 응답이 유실된 경우 재전송으로 새 행이 생길 수 있다. 현재 계약에는 멱등성 키나 중복 병합이 없다. prepared 행의 자동 소비·재시도·상태 변경도 이번 기능에 포함하지 않는다. 보관 기간·사용자 삭제 요청·백업에서의 삭제 처리와 자유 입력 길이·요청 크기 제한은 아직 미정이며 운영 적용 전에 결정한다.

## 상태값

| 대상·필드 | 값 | 근거·바꾸는 주체 | 의미 |
| --- | --- | --- | --- |
| generation_request_status | prepared | 이번 저장 계약의 내부 표시. 서버가 입력 검증과 저장 성공 때 기록 | 후속 생성 작업에서 참조할 입력이 있음 |
| 게임 상태 | 시작 전 | US-01·사용자 흐름의 기존 상태. 이번 API로 변경하지 않음 | 게임·초안 생성 완료를 의미하지 않음 |

`prepared`는 게임의 새 상태가 아니다. 비어 있는 `03-rules-states-llm.md`의 예시 상태를 가져오지 않는다. 생성 성공·실패 상태는 US-02를 구현할 때 별도로 정한다.

## 부위 충돌과 검증

PM은 제약 부위와 운동 우선 부위가 겹치면 제출을 막고 우선 부위 수정 안내를 표시하기로 했다. 화면과 서버가 같은 두 배열의 교집합을 검사한다. 겹치는 입력은 행을 저장하지 않고 생성 요청도 준비하지 않는다. 서버는 값을 몰래 삭제하거나 순서를 바꿔서 통과시키지 않는다.

제약이 있다고 답했는데 부위가 비어 있으면 오류다. 제약 없음과 비어 있지 않은 제약 배열처럼 서로 모순되는 입력도 성공으로 저장하지 않는다. 목적 자유 입력의 공백, 빈 우선 부위, 허용 목록 밖 부위와 중복 부위 등 기술 검증의 초안은 [API 계약](API.md#입력-검사-순서)에 모았다.

## 외부 전송 경계

- 이 API는 사전조사 입력을 서버에 저장한다. Gemini 요청은 전혀 보내지 않는다.
- 부위는 위 선택지 값으로 받으며 질환·부상 이력 서술, 카메라 영상·관절 좌표·이름·연락처 필드는 만들지 않는다.
- US-02를 구현할 때 서버는 제약 부위 운동을 지원 목록에서 먼저 빼고, 부위 값 자체를 LLM에 보내지 않는다. `answers` 전체를 그대로 LLM 요청에 붙이지 않는다.

## 가상 시드 데이터

아래는 문서·화면 확인용 가상 자료다. 실제 사용자·DB 저장·테스트 통과 기록이 아니다. 상세 JSON은 [API의 정상 예시](API.md#정상-입력과-응답)와 같은 구조를 쓴다. 테스트 담당의 시나리오 확정은 별도다.

| # | id | user_id | physical_limitations | purpose | intensity | priority_body_parts | generation_request_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 10000000-0000-4000-8000-000000000001 | 20000000-0000-4000-8000-000000000001 | present=false, body_parts=[] | type=체력, custom_text=null | 1 | [하체, 상체] | prepared |
| 2 | 10000000-0000-4000-8000-000000000002 | 20000000-0000-4000-8000-000000000001 | present=true, body_parts=[허리] | type=근력, custom_text=null | 10 | [상체, 하체] | prepared |
| 3 | 10000000-0000-4000-8000-000000000003 | 20000000-0000-4000-8000-000000000002 | present=false, body_parts=[] | type=자유 입력, custom_text=오래 걸을 체력을 기르고 싶다 | 5 | [하체] | prepared |

세 건의 created_at 예시는 모두 `2026-11-02T05:00:00Z`로 둔다. 부위가 겹치는 오류 예시는 시드로 저장하지 않고 API 오류 예시로만 사용한다.

### 저장 행 JSON 예시

위 가상 시드 2번을 저장 계층에서 표현한 예시다. API 응답과 달리 소유권 검사용 user_id가 포함된다. 실제 계정 없이 이 예시를 DB에 삽입했다는 뜻은 아니다.

```json
{
  "id": "10000000-0000-4000-8000-000000000002",
  "user_id": "20000000-0000-4000-8000-000000000001",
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

## 후속 모델과의 경계

[STACK의 주요 테이블](STACK.md#데이터베이스)은 MVP 전체의 방향이고, 이번 survey_submissions는 첫 기능의 입력 저장 모델이다. 다음 테이블의 컬럼·외래 키·상태를 이번 작업에서 확정하지 않는다.

| 후속 후보 | 관련 요구사항 | 구조를 정할 때 확인할 것 |
| --- | --- | --- |
| profiles | US-09·10, STACK | Auth 사용자와 표시 정보의 구분, 요약 저장 위치 |
| exercise_catalog | US-02·04·05·07 | 실제 지원 운동·부위 매핑·판정 규칙·안전 상한 |
| curricula / curriculum_items | US-02·03·04·07 | 제출과 초안의 연결, 재생성 이력, 5단계 순서, 사용자 확정·반려 |
| workout_sessions / stage_results | US-03·05·08·10 | 확정 커리큘럼과 실행 기록의 연결, 중단·재개·포기·완료 구분 |
| feedback | US-07·09·10 | 게임 완료와 설문 저장 구분, 통증·난이도·재미, 다음 루틴·요약 연결 |

신체 제약 부위·운동 우선 부위·운동 후 통증 부위는 별도 의미를 유지한다. 통증 부위를 사전조사 answers에 추가하거나, prepared를 커리큘럼 확정·게임 완료 상태로 재사용하지 않는다. US-06의 단계 실패는 MVP 제외 범위를 따른다.

## 구현 전 담당자 확인

| 확인할 것 | 확인할 역할·시점 |
| --- | --- |
| 모델·필드 타입·RLS와 저장 방법 | 개발자1·테크리더, 구현 전 |
| 부위 선택지·필드 이름·오류 표시 연결 | 개발자1·2, 구현 전 |
| 실제 Supabase 프로젝트의 JWT 설정·환경변수 이름 | 테크리더·개발자1, 연동 전. 비밀 값은 문서에 적지 않음 |
| 테스트 입력·기대 결과 | 테스트 담당, 구현 전. 첫 기능 2절에 본인이 기록 |

추가로 결정할 항목은 계정 삭제 시 외래 키 처리, 보관·삭제 정책, 자유 입력 길이·요청 크기 제한, 직접 Data API 접근 시 적용할 DB 제약이다. 위 설계안을 담당자가 검토한 뒤 실행 저장소의 마이그레이션·RLS·저장 코드와 대조한다.
