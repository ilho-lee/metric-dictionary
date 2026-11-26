# 고객과 이용 테이블

고객 수, 가입 · 해지, 월별 이용량과 청구를 다룹니다.

## 한눈에

**«고객 수»는 시점을 먼저 정합니다.**
- 그 달 말일에 남아 있는 고객: `signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)` — 정의서 `month_end_retained_customers`
- 그 달에 사용 기록이 있는 고객: `usage_monthly` 의 그 달 행 수 (그 달 중간 해지 고객 포함)

**고정 거르기 조건은 없습니다.** 테스트 · 내부 계정이 없습니다.

---

## customers

**위치**: `data/customers.parquet` (`edata9-data` 에서 `customers`)
**한 행**: 고객 1명 · 50,000행
**기본 키**: `customer_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|------|------|----|------|
| **customer_id** | VARCHAR | 고객 ID | `C000001` 형식 |
| **signup_date** | DATE | 가입일 | 2018-12-25 ~ 2025-12-31 |
| **churn_date** | DATE | 해지일 | 해지하지 않았으면 NULL. 값은 2025년에만 있다 |
| **is_churned** | BOOLEAN | 지금 해지 상태인가 | 지금 상태다. 지난 달을 셀 때 쓰지 않는다 |
| **plan_type** | VARCHAR | 요금제 | LTE기본 · LTE무제한 · 5G스탠다드 · 알뜰 · 5G프리미엄 |
| **monthly_fee** | INTEGER | 요금제 정가 | 실제 청구(`billing_amount`)와 다르다 |
| **acquisition_channel** | VARCHAR | 유입 채널 | 검색 · 추천 · 디스플레이 · 제휴 · 오프라인 |
| **visitor_id** · **campaign_id** | VARCHAR | 방문자 · 캠페인 연결 | 2025년 가입자 6,485명에게만 있다 |
| **region** · **age_group** · **device_os** | VARCHAR | 지역(17개) · 연령대 · 기기 | 지역으로 나누면 1,000명 미만인 곳이 있다 |

**관계**: `usage_monthly` · `support_tickets` · `csat_survey` 의 `customer_id` 가 모두 이 테이블에 있다(없는 값 0건).

---

## usage_monthly

**위치**: `data/usage_monthly.parquet`
**한 행**: 고객 1명의 한 달 · 523,825행
**기본 키**: (`customer_id`, `year_month`) — 중복 없음
**기간**: 2025-01 ~ 2025-12

| 컬럼 | 형식 | 뜻 | 주의 |
|------|------|----|------|
| **year_month** | VARCHAR | 이용 월 | `'2025-12'` 문자열 |
| **billing_amount** | INTEGER | 그 달 청구액 | 모든 행이 0보다 크다 |
| **app_login_count** | INTEGER | 앱 로그인 횟수 | 0~36. 활성 고객 기준(8회)에 쓴다 |
| **data_gb** | DOUBLE | 데이터 사용량 | 해지율과 거의 관계가 없었다(구간별 4~5%) |
| **voice_min** · **sms_count** · **service_count** | BIGINT | 통화 · 문자 · 부가서비스 수 | |
| **is_active** | BOOLEAN | 활성 여부(이름만) | 전부 TRUE. 쓰지 않는다 |

**행이 있는 기간**: 고객마다 가입한 달부터 해지한 달까지만 행이 있다. 2025-01 이전은 기록이 없으므로 «첫 사용 달»을 가입 달로 쓰면 2025-01에 기존 고객 전원이 잡힌다.

---

## 지표

정의서: `new_customers` · `month_end_retained_customers` · `monthly_billing_total` · `active_customer_rate` · `revenue_per_customer`. 계산은 정의서 SQL을 따른다(`references/metrics.md`).

---

## 예시 쿼리

### 요금제별 월말 유지 고객 수 (2025-12)
```sql
SELECT c.plan_type, COUNT(*) AS 월말_유지_고객
FROM customers c
WHERE c.signup_date <= DATE '2025-12-31'
  AND (c.churn_date IS NULL OR c.churn_date > DATE '2025-12-31')
GROUP BY 1
ORDER BY 2 DESC
```

### 월별 월말 유지 고객의 청구 합계
```sql
SELECT u.year_month, COUNT(*) AS 청구_고객, SUM(u.billing_amount) AS 청구_합계
FROM usage_monthly u
JOIN customers c ON c.customer_id = u.customer_id
WHERE c.signup_date <= (CAST(u.year_month || '-01' AS DATE) + INTERVAL 1 MONTH - INTERVAL 1 DAY)
  AND (c.churn_date IS NULL
       OR c.churn_date > (CAST(u.year_month || '-01' AS DATE) + INTERVAL 1 MONTH - INTERVAL 1 DAY))
GROUP BY 1
ORDER BY 1
```

### 2025년 가입 고객의 유입 채널과 캠페인 연결
```sql
SELECT c.acquisition_channel, COUNT(*) AS 가입_고객, COUNT(c.campaign_id) AS 캠페인_연결
FROM customers c
WHERE c.signup_date BETWEEN DATE '2025-01-01' AND DATE '2025-12-31'
GROUP BY 1
ORDER BY 2 DESC
```

---

## 자주 틀리는 곳

1. **과거 달을 지금 상태로 센다**
   - 틀림: `WHERE is_churned = FALSE AND signup_date <= 말일` (2025-01이 37,093명)
   - 맞음: `WHERE signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)` (2025-01이 43,297명)
2. **사용 기록 수를 활성 고객 수로 쓴다**: 12월 사용 행 43,412개에는 12월 중 해지한 668명이 들어 있다. 활성 고객은 정의서(`active_customer_rate`)대로 센다.
3. **청구를 문의와 직접 조인한다**: 문의 건수만큼 청구 행이 복제된다. `EXISTS` 를 쓰거나 문의를 고객 단위로 먼저 줄인다.
