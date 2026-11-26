# 상담 테이블

상담 문의, 상담원, 만족도 설문을 다룹니다.

## 한눈에

**«만족도»는 응답한 문의만 대상입니다.** 문의 32,789건 중 설문이 있는 문의는 9,687건(29.5%)입니다. 응답하지 않은 고객의 만족도는 이 데이터로 알 수 없습니다.

**어느 날짜로 월을 나눌지 먼저 정합니다.** 정의서 `csat_satisfaction_rate` 는 문의 접수일(`support_tickets.created_date`)을 씁니다. 설문일(`csat_survey.survey_date`)로 나누면 12월 말 문의의 설문이 2026-01로 넘어갑니다.

**고정 거르기 조건은 없습니다.**

---

## support_tickets

**위치**: `data/support_tickets.parquet`
**한 행**: 문의 1건 · 32,789행
**기본 키**: `ticket_id`
**기간**: 접수일 2025-01-01 ~ 2025-12-31

| 컬럼 | 형식 | 뜻 | 주의 |
|------|------|----|------|
| **customer_id** | VARCHAR | 문의한 고객 | 한 고객이 여러 건 문의한다 |
| **agent_id** | VARCHAR | 맡은 상담원 | 비어 있는 문의 없음 |
| **created_date** | DATE | 접수일 | 만족도 월 기준 |
| **contact_channel** | VARCHAR | 접수 채널 | 전화 · 챗봇 · 앱 · 이메일 |
| **ticket_category** | VARCHAR | 문의 유형 | 요금 · 품질 · 가입변경 · 기타 · 해지 |
| **status** | VARCHAR | 처리 상태 | 완료 29,772 · 진행중 2,002 · 보류 1,015 |
| **resolution_hours** | DOUBLE | 해결 시간 | 비어 있는 행 없음(진행중 포함) |
| **is_recontact** | BOOLEAN | 재문의 여부 | 전체 22.7% |

---

## csat_survey

**위치**: `data/csat_survey.parquet`
**한 행**: 설문 1건 · 9,687행
**기본 키**: `survey_id`
**기간**: 설문일 2025-01-02 ~ 2026-01-03 (문의일 1~3일 뒤)

| 컬럼 | 형식 | 뜻 | 주의 |
|------|------|----|------|
| **ticket_id** | VARCHAR | 설문 대상 문의 | 문의당 0개 또는 1개 |
| **customer_id** | VARCHAR | 응답 고객 | 연결된 문의의 고객과 항상 같다 |
| **csat** | INTEGER | 만족도 1~5점 | 5점 46.1%, 1점 14.7% |
| **nps** | INTEGER | 추천 의향 0~10점 | csat와 상관 0.92 |
| **comment** | VARCHAR | 의견 | 69.8%가 비어 있고, 정해진 문장 12개뿐이며 문장마다 csat가 고정돼 있다 |

---

## agents

**위치**: `data/agents.parquet`
**한 행**: 상담원 1명 · 120행
**기본 키**: `agent_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|------|------|----|------|
| **team** | VARCHAR | 팀 | 일반 · 요금팀 · 가입팀 · 품질팀 · 해지방어팀 |
| **is_resigned** | BOOLEAN | 퇴사 여부 | 퇴사 13명이 맡은 문의 3,701건 |
| **job_satisfaction** · **burnout_score** · **training_hours** | DOUBLE | 상담원 만족도 · 소진 · 교육 시간 | 고객 만족도(csat)와 다른 지표 |

---

## 지표

정의서: `csat_satisfaction_rate`. 계산은 정의서 SQL을 따른다(`references/metrics.md`).

---

## 예시 쿼리

### 접수월별 상담 만족 비율
```sql
SELECT strftime(t.created_date, '%Y-%m') AS 접수월,
       COUNT(*) AS 응답_문의,
       COUNT(*) FILTER (WHERE s.csat >= 4) AS 만족_문의,
       ROUND(100.0 * COUNT(*) FILTER (WHERE s.csat >= 4) / COUNT(*), 2) AS 만족_비율
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
GROUP BY 1
ORDER BY 1
```

### 채널별 응답률과 만족 비율 (2025-12)
```sql
SELECT t.contact_channel,
       COUNT(*) AS 접수_문의,
       COUNT(s.ticket_id) AS 응답_문의,
       ROUND(100.0 * COUNT(s.ticket_id) / COUNT(*), 1) AS 응답률,
       ROUND(100.0 * COUNT(*) FILTER (WHERE s.csat >= 4) / NULLIF(COUNT(s.ticket_id), 0), 1) AS 만족_비율
FROM support_tickets t
LEFT JOIN csat_survey s ON s.ticket_id = t.ticket_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
GROUP BY 1
ORDER BY 2 DESC
```

### 팀별 재문의 비율과 해결 시간 (2025-12)
```sql
SELECT a.team,
       COUNT(*) AS 문의,
       ROUND(100.0 * AVG(t.is_recontact::INT), 1) AS 재문의_비율,
       ROUND(MEDIAN(t.resolution_hours), 1) AS 해결시간_중앙값
FROM support_tickets t
JOIN agents a ON a.agent_id = t.agent_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
GROUP BY 1
ORDER BY 2 DESC
```

---

## 자주 틀리는 곳

1. **만족도를 «고객 몇 명 중 몇 명»으로 읽는다**: 단위는 문의이고, 대상은 응답한 문의뿐이다.
2. **채널별로 나누면 표본이 작다**: 2025-12 채널별 응답 문의는 102~348건이다. 정의서의 최소 표본(분모 300건)에 못 미치는 채널이 있다.
3. **설문일로 월을 나눈다**: 정의서는 접수일 기준이다. 설문일로 나누면 2026-01 설문 52건이 생긴다.
4. **`comment` 를 의견 분석에 쓴다**: 정해진 문장이고 csat와 1:1로 묶여 있어 csat 이상의 정보가 없다.
