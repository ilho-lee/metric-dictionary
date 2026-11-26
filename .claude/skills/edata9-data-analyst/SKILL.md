---
name: edata9-data-analyst
description: "edata9 통신사 데이터(이 폴더 data/ 의 parquet 12개, edata9-data 로 조회) 분석 스킬. 고객 · 이용 · 청구 · 상담 · 설문 테이블의 뜻, 조인 키, 지표 정의서(metrics/) 읽는 법, 자주 틀리는 곳을 담았다. 이 데이터로 (1) 고객 수 · 해지 · 이용량을 세거나, (2) 청구 · 매출을 집계하거나, (3) 상담 문의 · 만족도를 분석하거나, 그 밖에 이 데이터에 SQL을 쓰는 모든 질문에 쓴다."
---

# edata9 데이터 분석

통신사 가상 데이터입니다. 테이블 12개가 `data/*.parquet` 에 있고 `edata9-data` MCP(`list_tables` · `describe_table` · `query`)로 조회합니다. 지표의 정의는 이 스킬이 아니라 `metrics/*.json` 정의서에 한 번만 적혀 있습니다.

## SQL 방언: DuckDB

- 읽기 전용입니다. `SELECT` 나 `WITH` 로 시작하는 한 문장만 돕니다.
- 조건부 집계는 `COUNT(*) FILTER (WHERE …)` 를 씁니다.
- 날짜 리터럴은 `DATE '2025-12-31'`, 월 문자열은 `strftime(날짜, '%Y-%m')` 입니다.
- `usage_monthly.year_month` 는 날짜가 아니라 `'2025-12'` 같은 문자열입니다. 말일이 필요하면 `CAST(year_month || '-01' AS DATE) + INTERVAL 1 MONTH - INTERVAL 1 DAY` 로 만듭니다.
- 불리언을 세려면 `SUM(is_recontact::INT)` 처럼 정수로 바꿉니다. 중앙값은 `MEDIAN()`, 분위수는 `QUANTILE_CONT(열, 0.95)` 입니다.
- `BETWEEN` 은 양 끝을 포함합니다.

---

## 지표를 셀 때 — 정의서가 먼저다

이 폴더의 `CLAUDE.md` 규칙을 따릅니다.

1. 지표를 세 달라는 말을 받으면, 세기 전에 `metrics/index.json` 과 정의서를 찾아 읽고 그 `sql` 대로 셉니다.
2. 답의 첫 줄에 따른 정의서 id를 적습니다.
3. 정의서가 없는 지표면 세지 말고, 정해야 할 가정(분자 · 분모 · 기간 · 거르기 · 제외)을 먼저 묻습니다.

정의서의 SQL을 이 스킬이나 다른 곳에 복사해 두지 않습니다. 정의는 정의서 한 곳에만 둡니다. 지표 목록과 읽는 법은 `references/metrics.md` 에 있습니다.

---

## 엔티티 구분

**«고객»은 `customers` 의 한 행(가입한 회원)입니다.** 비슷한 말과 구분합니다.

- **고객**: 가입한 회원. `customers.customer_id`
- **방문자**: 웹 · 앱을 방문한 사람. 가입 전이라 고객이 아닐 수 있습니다. `sessions.visitor_id` · `funnel_events.visitor_id`
- **상담원**: 문의를 처리한 사내 직원. 고객이 아닙니다. `agents.agent_id`
- **월말 유지 고객**: 그 달 말일에 가입 상태인 고객. 정의서 `month_end_retained_customers`

**관계** (데이터로 확인한 것)

- 고객 → 월별 이용: 1 : 여러 행 (`usage_monthly.customer_id`, 가입한 달부터 해지한 달까지만 행이 있음)
- 고객 → 문의: 1 : 0개 이상 (`support_tickets.customer_id`)
- 상담원 → 문의: 1 : 여러 건 (`support_tickets.agent_id`)
- 문의 → 설문: 1 : 0개 또는 1개 (`csat_survey.ticket_id`)
- 고객 → 방문자: 2025년 가입 고객만 `customers.visitor_id` 로 이어짐

자세한 것은 `references/entities.md` 에 있습니다.

---

## 용어

| 용어 | 뜻 | 주의 |
|------|------|------|
| 활성 고객 | 그 달 앱 로그인 8회 이상인 월말 유지 고객 | `usage_monthly.is_active` 가 아니다 |
| 해지 | `customers.churn_date` 가 있는 고객 | `is_churned` 는 지금 상태다 |
| 월말 유지 고객 | 가입일 ≤ 말일, 해지일이 없거나 말일보다 뒤 | 말일에 해지한 고객은 유지가 아니다 |
| 청구 | `usage_monthly.billing_amount` | 요금제 정가 `monthly_fee` 와 다르다 |
| 상담 만족 | 설문 csat 4점 이상 | 응답한 문의만 대상이다 |

---

## 기본 거르기

**모든 쿼리에 고정으로 넣는 조건은 없습니다.** 테스트 · 내부 계정 표시 컬럼이 없고, 이름에 «test» · «테스트»가 든 고객도 0명입니다. 대신 지표마다 거르기 · 제외 조건이 정의서에 있으니 그것을 따릅니다.

쓰지 않는 컬럼:
- `usage_monthly.is_active`: 523,825행 전부 TRUE라서 아무것도 가르지 못합니다.
- 지난 달을 셀 때의 `customers.is_churned`: 지금 상태라서 그 달 이후에 해지한 고객까지 과거 달에서 빠집니다. 날짜(`signup_date` · `churn_date`)로 셉니다.

---

## 데이터 기간

| 테이블 | 기간 | 메모 |
|--------|------|------|
| `usage_monthly` | 2025-01 ~ 2025-12 | 2024년 이전은 «0»이 아니라 «기록 없음» |
| `support_tickets` | 접수일 2025-01-01 ~ 2025-12-31 | |
| `csat_survey` | 설문일 2025-01-02 ~ 2026-01-03 | 12월 말 문의의 설문이 1월로 넘어간다 |
| `customers` | 가입일 2018-12-25 ~ 2025-12-31, 해지일 2025년만 | |

데이터는 고정된 가상 데이터라 갱신되지 않습니다. 확인할 때:
```sql
SELECT MIN(year_month), MAX(year_month) FROM usage_monthly
```

---

## 참고 파일

| 영역 | 파일 | 쓰는 곳 |
|------|------|---------|
| 고객과 이용 | `references/tables/customers.md` | customers · usage_monthly, 고객 수 · 해지 · 청구 |
| 상담 | `references/tables/support.md` | support_tickets · csat_survey · agents, 문의 · 만족도 |
| 엔티티 | `references/entities.md` | 엔티티 정의와 조인 키 |
| 지표 | `references/metrics.md` | 정의서 목록과 읽는 법 |

나머지 테이블(`sessions` · `funnel_events` · `campaigns` · `ad_spend` · `experiments` · `experiment_assignments` · `voc`)은 아직 정리하지 않았습니다. 쓸 때는 `describe_table` 로 컬럼과 한 행의 뜻부터 봅니다.

---

## 자주 틀리는 곳

- **조인 팬아웃**: `usage_monthly` 와 `support_tickets` 를 `customer_id` 로만 직접 조인하면 문의 건수만큼 청구 행이 복제됩니다. 2025-12 청구 합계가 20.5% 부풀었습니다. → 조건만 필요하면 `EXISTS`, 문의 정보가 필요하면 문의를 고객 단위로 먼저 집계한 뒤 조인합니다. 조인한 뒤에는 행 수와 합계를 조인 전과 비교합니다.
- **상태 컬럼으로 과거 달 세기**: `is_churned = FALSE` 로 2025-01 월말 고객을 세면 37,093명이 나오고, 날짜로 세면 43,297명입니다. 12월에는 둘이 같아서 12월만 보면 차이가 드러나지 않습니다.
- **분자와 분모의 대상**: «합계 ÷ 대상 수»에서 분자에만 있는 대상이 있으면 비율이 높게 나옵니다(예: 그 달 중간 해지 고객의 청구).
- **결과가 이미 정해진 사람을 분모에 넣기**: 9월 행동으로 10~12월 해지를 볼 때, 9월 안에 이미 해지한 고객은 분모에서 뺍니다.
- **`visitor_id` · `campaign_id`**: 2025년 가입 고객 6,485명에게만 있고, 2024년 이전 가입 43,515명은 비어 있습니다. 이 키로 조인하면 기존 고객이 모두 빠집니다.
