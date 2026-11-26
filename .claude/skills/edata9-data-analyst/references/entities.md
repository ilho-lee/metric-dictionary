# 엔티티

조인하기 전에 한 행이 무엇인지(그레인)부터 봅니다. 그레인은 `list_tables` 가 알려 주며 사람이 정한 설명입니다.

## 고객 (customer)

- **뜻**: 서비스에 가입한 회원 1명
- **테이블**: `customers` (50,000행, 한 행 = 고객 1명)
- **ID**: `customer_id` (`C000001` 형식, 중복 없음)
- **다른 ID**: `visitor_id` — 가입 전 방문 기록과 잇는 키. 2025년 가입 고객 6,485명에게만 있다.
- **관계**:
  - `usage_monthly` 1 : 여러 행 (`customer_id`). 가입한 달부터 해지한 달까지만 행이 있다.
  - `support_tickets` 1 : 0건 이상 (`customer_id`). 문의한 고객은 23,398명, 한 고객 최대 7건.
  - `csat_survey` 1 : 0건 이상 (`customer_id`). 설문의 고객은 연결된 문의의 고객과 항상 같다.
- **거르기**: 고정 조건 없음. 시점이 있는 질문은 `signup_date` · `churn_date` 로 센다.

## 방문자 (visitor)

- **뜻**: 웹 · 앱을 방문한 사람. 가입하지 않았을 수 있다.
- **테이블**: `sessions` (한 행 = 방문 세션 1회), `funnel_events` (한 행 = 퍼널 단계 도달 1건)
- **ID**: `visitor_id` (`V0000001` 형식)
- **관계**: 고객과는 `customers.visitor_id` 로 이어지지만, 이어지는 고객은 2025년 가입자뿐이다.

## 문의 (ticket)

- **뜻**: 고객의 상담 문의 1건
- **테이블**: `support_tickets` (32,789행)
- **ID**: `ticket_id` (`T000001` 형식, 중복 없음)
- **관계**: `agent_id` → `agents` (모든 문의에 상담원이 있다), `customer_id` → `customers`, `ticket_id` ← `csat_survey` (0개 또는 1개)

## 설문 (survey)

- **뜻**: 문의 한 건에 대한 고객의 만족도 응답 1건
- **테이블**: `csat_survey` (9,687행)
- **ID**: `survey_id` (`S000001` 형식). `sessions.session_id`(`S00000001`, 8자리)와 접두사만 같고 서로 다른 ID 체계다.

## 상담원 (agent)

- **뜻**: 문의를 처리한 사내 직원 1명
- **테이블**: `agents` (120행, 퇴사 13명)
- **ID**: `agent_id`
