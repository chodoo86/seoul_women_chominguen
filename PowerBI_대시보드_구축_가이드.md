# Power BI 물류 대시보드 구축 완벽 가이드

## 📋 목차

1. [데이터 준비 및 모델링](#1-데이터-준비-및-모델링)
2. [페이지 1: Executive Overview](#2-페이지-1-executive-overview)
3. [페이지 2: Demand &amp; Network Trends](#3-페이지-2-demand--network-trends)
4. [페이지 3: Customer Segmentation](#4-페이지-3-customer-segmentation)
5. [페이지 4: Retention &amp; Cohort](#5-페이지-4-retention--cohort)
6. [페이지 5: Sales Ops &amp; Risk](#6-페이지-5-sales-ops--risk)
7. [공통 DAX 측정값](#7-공통-dax-측정값)

---

## 1. 데이터 준비 및 모델링

### 1.1 데이터 가져오기

1. **Power BI Desktop 실행**
2. **홈 탭** → **데이터 가져오기** → **텍스트/CSV**
3. 다음 9개 파일을 순서대로 가져오기:
   - `fact_shipment.csv`
   - `fact_invoice_payment.csv`
   - `dim_customer.csv`
   - `dim_lane.csv`
   - `dim_geo.csv`
   - `dim_mode.csv`
   - `dim_service.csv`
   - `dim_date.csv`
   - `dim_currency_fx.csv`

### 1.2 데이터 변환 (Power Query)

각 테이블을 가져올 때 다음 변환 수행:

#### fact_shipment 테이블

1. **데이터 형식 변경**:
   - 날짜 컬럼들 (`booked_at`, `pickup_date` 등): **날짜** 형식
   - 숫자 컬럼들 (`weight_kg`, `total_revenue` 등): **소수** 형식
   - `on_time_flag`, `damage_claim_flag`: **정수** 형식

#### dim_date 테이블

1. **date_key 컬럼 추가**:
   - **사용자 지정 컬럼 추가**
   - 수식: `Number.FromText(Text.Replace(Text.From([date]), "-", ""))`

### 1.3 관계 설정

**모델 뷰**에서 다음 관계 생성:

```
fact_shipment (1) ← (Many) fact_invoice_payment
- shipment_id ↔ shipment_id

fact_shipment (Many) → (1) dim_customer
- customer_id ↔ customer_id

fact_shipment (Many) → (1) dim_lane
- lane_id ↔ lane_id

fact_shipment (Many) → (1) dim_mode
- mode ↔ mode_code

fact_shipment (Many) → (1) dim_service
- service_level ↔ service_level

fact_shipment (Many) → (1) dim_date
- booked_at ↔ date (활성 관계)
- pickup_date ↔ date (비활성 관계)
- delivered_date ↔ date (비활성 관계)

dim_lane (Many) → (1) dim_geo (origin)
- origin_locode ↔ locode

dim_lane (Many) → (1) dim_geo (destination) 
- dest_locode ↔ locode (비활성 관계)
```

**참고**: fact_invoice_payment에 이미 `invoice_amount_usd` 컬럼이 있어 환율 변환이 처리되어 있습니다.

---

## 2. 페이지 1: Executive Overview

### 2.1 페이지 설정

- **페이지 이름**: "Executive Overview"
- **페이지 크기**: 16:9 (1280 x 720)
- **배경색**: 흰색 또는 연한 회색

### 2.2 상단 KPI 카드 (6개)

#### 2.2.1 총 운송건수 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `TotalShipments` (새 측정값)
3. **DAX 측정값**:

```dax
TotalShipments = COUNTROWS(fact_shipment)
```

4. **서식**:
   - 글꼴 크기: 36pt
   - 색상: 파란색 (#1F77B4)
   - 천 단위 구분 기호: 표시

#### 2.2.2 총 매출 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `TotalRevenue_USD` (새 측정값)
3. **DAX 측정값**:

```dax
TotalRevenue_USD = 
CALCULATE(
    SUM(fact_invoice_payment[invoice_amount_usd])
)
```

4. **서식**:
   - 글꼴 크기: 36pt
   - 색상: 녹색 (#2CA02C)
   - 통화: 달러($)
   - 천 단위 구분 기호: 표시

#### 2.2.3 평균 마진율 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `AverageMarginRate` (새 측정값)
3. **DAX 측정값**:

```dax
AverageMarginRate = 
VAR TotalRevenue = SUM(fact_shipment[total_revenue])
VAR TotalCost = SUM(fact_shipment[total_cost])
RETURN 
IF(TotalRevenue = 0, 0, (TotalRevenue - TotalCost) / TotalRevenue)
```

4. **서식**: 백분율, 소수점 1자리

#### 2.2.4 정시도착율 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `OnTimeRate` (새 측정값)
3. **DAX 측정값**:

```dax
OnTimeRate = 
DIVIDE(
    CALCULATE(COUNTROWS(fact_shipment), fact_shipment[on_time_flag] = 1),
    COUNTROWS(fact_shipment),
    0
)
```

#### 2.2.5 클레임율 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `ClaimRate` (새 측정값)
3. **DAX 측정값**:

```dax
ClaimRate = 
DIVIDE(
    CALCULATE(COUNTROWS(fact_shipment), fact_shipment[damage_claim_flag] = 1),
    COUNTROWS(fact_shipment),
    0
)
```

#### 2.2.6 평균 DSO 카드

1. **시각화**: **카드**
2. **필드**:
   - **값**: `AverageDSO` (새 측정값)
3. **DAX 측정값**:

```dax
AverageDSO = 
AVERAGEX(
    FILTER(fact_invoice_payment, fact_invoice_payment[paid_date] <> BLANK()),
    DATEDIFF(fact_invoice_payment[invoice_date], fact_invoice_payment[paid_date], DAY)
)
```

### 2.3 월별 매출 추이 차트

1. **시각화**: **꺾은선형 차트**
2. **필드**:
   - **X축**: `dim_date[month_name]`
   - **Y축**: `MonthlyRevenue_USD` (새 측정값)
3. **DAX 측정값**:

```dax
MonthlyRevenue_USD = 
CALCULATE(
    SUM(fact_invoice_payment[invoice_amount_usd]),
    USERELATIONSHIP(fact_shipment[booked_at], dim_date[date])
)
```

4. **서식**:
   - 선 색상: 파란색
   - 데이터 레이블 표시
   - Y축: 달러 형식

### 2.4 운송모드별 분포 도넛차트

1. **시각화**: **도넛형 차트**
2. **필드**:
   - **범례**: `dim_mode[mode_desc]`
   - **값**: `TotalShipments`
3. **서식**:
   - 범례 위치: 오른쪽
   - 데이터 레이블: 백분율 표시

### 2.5 상위 5개 노선 막대차트

1. **시각화**: **묶은 세로 막대형 차트**
2. **필드**:
   - **X축**: `TopRouteName` (새 계산 컬럼)
   - **Y축**: `TotalShipments`
3. **계산 컬럼 생성** (dim_lane 테이블):

```dax
TopRouteName = dim_lane[origin_city] & " → " & dim_lane[dest_city]
```

4. **필터**: 상위 5개 노선만 표시
5. **서식**:
   - X축 레이블 45도 회전
   - 막대 색상: 진한 파란색

---

## 3. 페이지 2: Demand & Network Trends

### 3.1 페이지 설정

- **페이지 이름**: "Demand & Network"
- 좌측에 슬라이서, 우측에 차트 배치

### 3.2 슬라이서 패널 (좌측)

#### 3.2.1 연도 슬라이서

1. **시각화**: **슬라이서**
2. **필드**: `dim_date[year]`
3. **설정**: 드롭다운 스타일

#### 3.2.2 운송모드 슬라이서

1. **시각화**: **슬라이서**
2. **필드**: `dim_mode[mode_desc]`
3. **설정**: 체크박스 스타일

#### 3.2.3 출발국가 슬라이서

1. **시각화**: **슬라이서**
2. **필드**: `fact_shipment[origin_country]`
3. **설정**: 드롭다운 스타일

### 3.3 상위 노선 테이블

1. **시각화**: **테이블**
2. **필드**:
   - `상위노선명`
   - `TotalShipments`
   - `TotalRevenue_USD`
   - `AverageMarginRate`
   - `OnTimeRate`
3. **정렬**: TotalRevenue_USD 내림차순
4. **서식**:
   - 교대로 행 음영 표시
   - 헤더 배경색: 진한 파란색

### 3.4 지연사유 분석 차트

1. **시각화**: **가로 막대형 차트**
2. **필드**:
   - **Y축**: `fact_shipment[delay_reason_code]`
   - **X축**: `DelayedShipments` (새 측정값)
3. **DAX 측정값**:

```dax
DelayedShipments = 
CALCULATE(
    COUNTROWS(fact_shipment),
    fact_shipment[on_time_flag] = 0,
    fact_shipment[delay_reason_code] <> BLANK()
)
```

4. **필터**: 지연사유가 있는 건만 표시

### 3.5 약속 vs 실제 리드타임 산점도

1. **시각화**: **분산형 차트**
2. **필드**:
   - **X축**: `fact_shipment[promised_transit_days]`
   - **Y축**: `fact_shipment[actual_transit_days]`
   - **크기**: `fact_shipment[total_revenue]`
   - **범례**: `dim_mode[mode_desc]`
3. **서식**:
   - 기준선 추가 (y=x 대각선)
   - 점 투명도: 70%

### 3.6 단위경제 지표

1. **시각화**: **다중 행 카드**
2. **필드**:
   - `RevenuePerKG` (새 측정값)
   - `RevenuePerCBM` (새 측정값)
   - `AverageMarginPerShipment` (새 측정값)
3. **DAX 측정값**:

```dax
RevenuePerKG = 
DIVIDE(
    SUM(fact_invoice_payment[invoice_amount_usd]),
    SUM(fact_shipment[weight_kg]),
    0
)

RevenuePerCBM = 
DIVIDE(
    SUM(fact_invoice_payment[invoice_amount_usd]),
    SUM(fact_shipment[volume_cbm]),
    0
)

AverageMarginPerShipment = 
DIVIDE(
    SUMX(
        fact_shipment,
        VAR InvoiceAmount = RELATED(fact_invoice_payment[invoice_amount_usd])
        VAR RevenueAmount = fact_shipment[total_revenue]
        VAR MarginAmount = fact_shipment[gross_margin]
        RETURN
        IF(RevenueAmount = 0, 0, MarginAmount * InvoiceAmount / RevenueAmount)
    ),
    [TotalShipments],
    0
)
```

---

## 4. 페이지 3: Customer Segmentation

### 4.1 페이지 설정

- **페이지 이름**: "Customer Segmentation"

### 4.2 RFM 분석을 위한 계산 컬럼 생성

#### 4.2.1 dim_customer 테이블에 RFM 컬럼 추가

1. **Recency 계산**:

```dax
Recency_Days = 
VAR LastShipDate = 
    CALCULATE(
        MAX(fact_shipment[booked_at]),
        ALLEXCEPT(fact_shipment, fact_shipment[customer_id])
    )
RETURN 
DATEDIFF(LastShipDate, TODAY(), DAY)
```

2. **Frequency 계산**:

```dax
Frequency = 
CALCULATE(
    COUNTROWS(fact_shipment),
    ALLEXCEPT(fact_shipment, fact_shipment[customer_id])
)
```

3. **Monetary 계산**:

```dax
Monetary_USD = 
CALCULATE(
    SUM(fact_invoice_payment[invoice_amount_usd]),
    ALLEXCEPT(fact_shipment, fact_shipment[customer_id])
)
```

4. **RFM 점수 계산**:

```dax
R_Score = 
SWITCH(
    TRUE(),
    [Recency_Days] <= 30, 5,
    [Recency_Days] <= 60, 4,
    [Recency_Days] <= 90, 3,
    [Recency_Days] <= 180, 2,
    1
)

F_Score = 
SWITCH(
    TRUE(),
    [Frequency] >= 20, 5,
    [Frequency] >= 10, 4,
    [Frequency] >= 5, 3,
    [Frequency] >= 2, 2,
    1
)

M_Score = 
VAR MonetaryPercentile = 
    PERCENTRANK.INC(
        ALL(dim_customer),
        dim_customer[Monetary_USD],
        [Monetary_USD]
    )
RETURN
SWITCH(
    TRUE(),
    MonetaryPercentile >= 0.8, 5,
    MonetaryPercentile >= 0.6, 4,
    MonetaryPercentile >= 0.4, 3,
    MonetaryPercentile >= 0.2, 2,
    1
)
```

5. **고객 세그먼트 분류**:

```dax
Customer_Segment = 
VAR RFM_Score = [R_Score] & [F_Score] & [M_Score]
RETURN
SWITCH(
    TRUE(),
    [R_Score] >= 4 && [F_Score] >= 4 && [M_Score] >= 4, "Champions",
    [R_Score] >= 3 && [F_Score] >= 3 && [M_Score] >= 3, "Loyal Customers",
    [R_Score] >= 4 && [F_Score] <= 2, "New Customers",
    [R_Score] <= 2 && [F_Score] >= 3, "At Risk",
    [R_Score] <= 2 && [F_Score] <= 2, "Lost Customers",
    "Potential Loyalists"
)
```

### 4.3 RFM 히트맵

1. **시각화**: **매트릭스**
2. **필드**:
   - **행**: `R_Score`
   - **열**: `F_Score`
   - **값**: `CustomerCount` (새 측정값)
3. **DAX 측정값**:

```dax
CustomerCount = COUNTROWS(dim_customer)
```

4. **조건부 서식**:
   - 배경색: 데이터 막대
   - 색상 척도: 흰색 → 진한 파란색

### 4.4 고객 분포 산점도

1. **시각화**: **분산형 차트**
2. **필드**:
   - **X축**: `Frequency`
   - **Y축**: `Monetary_USD`
   - **크기**: `평균마진율`
   - **범례**: `Customer_Segment`
3. **서식**:
   - 로그 스케일 적용 (Y축)
   - 범례 위치: 오른쪽

### 4.5 세그먼트별 운송모드 믹스

1. **시각화**: **누적 세로 막대형 차트**
2. **필드**:
   - **X축**: `Customer_Segment`
   - **범례**: `dim_mode[mode_desc]`
   - **Y축**: `TotalShipments`
3. **서식**: 100% 누적 막대

### 4.6 상위 고객 상세 테이블

1. **시각화**: **테이블**
2. **필드**:
   - `dim_customer[customer_name]`
   - `Customer_Segment`
   - `Frequency`
   - `Monetary_USD`
   - `AverageMarginRate`
   - `OnTimeRate`
3. **정렬**: Monetary_USD 내림차순
4. **필터**: 상위 20개 고객만 표시

---

## 5. 페이지 4: Retention & Cohort

### 5.1 페이지 설정

- **페이지 이름**: "Retention & Cohort"

### 5.2 코호트 분석을 위한 계산 테이블 생성

#### 5.2.1 코호트 테이블 생성

```dax
Cohort_Analysis = 
VAR CohortData = 
    ADDCOLUMNS(
        SUMMARIZE(
            fact_shipment,
            dim_customer[customer_id],
            dim_customer[first_ship_date]
        ),
        "CohortMonth", 
        FORMAT([first_ship_date], "yyyy-mm"),
        "CohortMonthNumber",
        YEAR([first_ship_date]) * 12 + MONTH([first_ship_date])
    )
VAR ShipmentData = 
    ADDCOLUMNS(
        fact_shipment,
        "ShipmentMonth",
        FORMAT(fact_shipment[booked_at], "yyyy-mm"),
        "ShipmentMonthNumber",
        YEAR(fact_shipment[booked_at]) * 12 + MONTH(fact_shipment[booked_at])
    )
VAR JoinedData = 
    NATURALLEFTOUTERJOIN(CohortData, ShipmentData)
RETURN
ADDCOLUMNS(
    JoinedData,
    "MonthsAfterFirst",
    [ShipmentMonthNumber] - [CohortMonthNumber]
)
```

### 5.3 코호트 매트릭스

1. **시각화**: **매트릭스**
2. **필드**:
   - **행**: `CohortMonth`
   - **열**: `MonthsAfterFirst`
   - **값**: `CohortRetentionRate` (새 측정값)
3. **DAX 측정값**:

```dax
CohortRetentionRate = 
VAR CohortSize = 
    CALCULATE(
        DISTINCTCOUNT(Cohort_Analysis[customer_id]),
        Cohort_Analysis[MonthsAfterFirst] = 0
    )
VAR ActiveCustomers = 
    DISTINCTCOUNT(Cohort_Analysis[customer_id])
RETURN
DIVIDE(ActiveCustomers, CohortSize, 0)
```

4. **조건부 서식**:
   - 배경색 척도: 빨강 → 노랑 → 초록
   - 글꼴: 흰색

### 5.4 특정 코호트 유지율 곡선

1. **시각화**: **꺾은선형 차트**
2. **필드**:
   - **X축**: `MonthsAfterFirst`
   - **Y축**: `CohortRetentionRate`
   - **범례**: `CohortMonth` (슬라이서로 선택 가능)
3. **슬라이서 추가**: 코호트 월 선택용

### 5.5 재주문 간격 히스토그램

1. **계산 컬럼 생성** (fact_shipment 테이블):

```dax
ReorderInterval = 
VAR PrevOrderDate = 
    CALCULATE(
        MAX(fact_shipment[booked_at]),
        FILTER(
            fact_shipment,
            fact_shipment[customer_id] = EARLIER(fact_shipment[customer_id]) &&
            fact_shipment[booked_at] < EARLIER(fact_shipment[booked_at])
        )
    )
RETURN
IF(
    ISBLANK(PrevOrderDate),
    BLANK(),
    DATEDIFF(PrevOrderDate, fact_shipment[booked_at], DAY)
)
```

2. **시각화**: **히스토그램**
3. **필드**:
   - **X축**: `ReorderInterval` (구간화)
   - **Y축**: `COUNTROWS(fact_shipment)`

### 5.6 신규 vs 재구매 고객 추이

1. **계산 컬럼 생성**:

```dax
CustomerType = 
IF(
    fact_shipment[booked_at] = RELATED(dim_customer[first_ship_date]),
    "New Customer",
    "Returning Customer"
)
```

2. **시각화**: **누적 영역형 차트**
3. **필드**:
   - **X축**: `dim_date[month_name]`
   - **Y축**: `DISTINCTCOUNT(fact_shipment[customer_id])`
   - **범례**: `CustomerType`

---

## 6. 페이지 5: Sales Ops & Risk

### 6.1 페이지 설정

- **페이지 이름**: "Sales Ops & Risk"

### 6.2 휴면 고객 퍼널

1. **계산 측정값들**:

```dax
ActiveCustomers = 
CALCULATE(
    DISTINCTCOUNT(fact_shipment[customer_id]),
    fact_shipment[booked_at] >= TODAY() - 30
)

Inactive30Days = 
CALCULATE(
    DISTINCTCOUNT(fact_shipment[customer_id]),
    FILTER(
        ALL(fact_shipment),
        CALCULATE(MAX(fact_shipment[booked_at])) >= TODAY() - 60 &&
        CALCULATE(MAX(fact_shipment[booked_at])) < TODAY() - 30
    )
)

Inactive60Days = 
CALCULATE(
    DISTINCTCOUNT(fact_shipment[customer_id]),
    FILTER(
        ALL(fact_shipment),
        CALCULATE(MAX(fact_shipment[booked_at])) >= TODAY() - 90 &&
        CALCULATE(MAX(fact_shipment[booked_at])) < TODAY() - 60
    )
)

Inactive90Days = 
CALCULATE(
    DISTINCTCOUNT(fact_shipment[customer_id]),
    FILTER(
        ALL(fact_shipment),
        CALCULATE(MAX(fact_shipment[booked_at])) < TODAY() - 90
    )
)
```

2. **시각화**: **깔때기형 차트**
3. **필드**: 위 4개 측정값

### 6.3 DSO & 미수잔액 트렌드

1. **시각화**: **꺾은선형 및 묶은 세로 막대형 차트**
2. **필드**:

   - **공유 X축**: `dim_date[month_name]`
   - **세로 막대형 Y축**: `MonthlyOutstandingBalance` (새 측정값)
   - **꺾은선형 Y축**: `MonthlyDSO` (새 측정값)
3. **DAX 측정값**:

```dax
MonthlyOutstandingBalance = 
CALCULATE(
    SUMX(
        FILTER(
            fact_invoice_payment,
            ISBLANK(fact_invoice_payment[paid_date])
        ),
        fact_invoice_payment[invoice_amount_usd]
    )
)

MonthlyDSO = 
CALCULATE(
    AVERAGEX(
        FILTER(
            fact_invoice_payment,
            NOT ISBLANK(fact_invoice_payment[paid_date])
        ),
        DATEDIFF(
            fact_invoice_payment[invoice_date],
            fact_invoice_payment[paid_date],
            DAY
        )
    )
)
```

### 6.4 위험 고객 상세 테이블

1. **시각화**: **테이블**
2. **필드**:

   - `dim_customer[customer_name]`
   - `LastUsageDate` (새 측정값)
   - `Frequency`
   - `AverageMarginRate`
   - `OnTimeRate`
   - `RiskLevel` (새 계산 컬럼)
   - `RecommendedAction` (새 계산 컬럼)
3. **DAX 측정값**:

```dax
LastUsageDate = 
CALCULATE(
    MAX(fact_shipment[booked_at]),
    ALLEXCEPT(fact_shipment, fact_shipment[customer_id])
)
```

4. **계산 컬럼** (dim_customer):

```dax
RiskLevel = 
VAR DaysSinceLastOrder = TODAY() - [LastUsageDate]
RETURN
SWITCH(
    TRUE(),
    DaysSinceLastOrder <= 30, "Safe",
    DaysSinceLastOrder <= 60, "Caution",
    DaysSinceLastOrder <= 90, "Risk",
    "High Risk"
)

RecommendedAction = 
SWITCH(
    [RiskLevel],
    "Caution", "Bi-weekly Email",
    "Risk", "Discount Coupon",
    "High Risk", "Direct Phone Call",
    "Regular Communication"
)
```

### 6.5 플레이북 예시 카드

1. **시각화**: **다중 행 카드**
2. **필드**: 텍스트 상자로 직접 입력
   - "Champions: 프리미엄 서비스 제안"
   - "At Risk: 개인 맞춤 할인"
   - "Lost: 재활성화 캠페인"

---

## 7. 공통 DAX 측정값

### 7.1 기본 집계 측정값

```dax
// 기본 카운트 및 합계
TotalShipments = COUNTROWS(fact_shipment)
TotalCustomers = DISTINCTCOUNT(fact_shipment[customer_id])
TotalRevenue_LocalCurrency = SUM(fact_shipment[total_revenue])
TotalCost = SUM(fact_shipment[total_cost])
TotalMargin = SUM(fact_shipment[gross_margin])

// USD 환산 (이미 처리된 데이터 사용)
TotalRevenue_USD = SUM(fact_invoice_payment[invoice_amount_usd])

TotalCost_USD = 
SUMX(
    fact_shipment,
    VAR InvoiceAmount = RELATED(fact_invoice_payment[invoice_amount_usd])
    VAR RevenueAmount = fact_shipment[total_revenue]
    VAR CostAmount = fact_shipment[total_cost]
    RETURN
    IF(RevenueAmount = 0, 0, CostAmount * InvoiceAmount / RevenueAmount)
)

// 비율 계산
AverageMarginRate = DIVIDE([TotalRevenue_USD] - [TotalCost_USD], [TotalRevenue_USD], 0)
OnTimeRate = DIVIDE(
    CALCULATE([TotalShipments], fact_shipment[on_time_flag] = 1),
    [TotalShipments],
    0
)
ClaimRate = DIVIDE(
    CALCULATE([TotalShipments], fact_shipment[damage_claim_flag] = 1),
    [TotalShipments],
    0
)
```

### 7.2 시간 인텔리전스 측정값

```dax
// 이전 월 비교
PreviousMonthRevenue = 
CALCULATE(
    [TotalRevenue_USD],
    DATEADD(dim_date[date], -1, MONTH)
)

RevenueGrowthRate = 
DIVIDE(
    [TotalRevenue_USD] - [PreviousMonthRevenue],
    [PreviousMonthRevenue],
    0
)

// 연도별 누적
YTDRevenue = 
CALCULATE(
    [TotalRevenue_USD],
    DATESYTD(dim_date[date])
)

// 이동평균
ThreeMonthMovingAvgRevenue = 
AVERAGEX(
    DATESINPERIOD(
        dim_date[date],
        LASTDATE(dim_date[date]),
        -3,
        MONTH
    ),
    [TotalRevenue_USD]
)
```

### 7.3 고급 분석 측정값

```dax
// 고객별 평균 주문 가치
AOV = DIVIDE(SUM(fact_invoice_payment[invoice_amount_usd]), [TotalShipments], 0)

// 고객 생애 가치 (단순화)
EstimatedCLV = 
AVERAGEX(
    VALUES(dim_customer[customer_id]),
    CALCULATE(SUM(fact_invoice_payment[invoice_amount_usd])) * 
    CALCULATE([Frequency]) / 12 * 2  // 2년 추정
)

// 지연 심각도 점수
DelaySeverityScore = 
AVERAGEX(
    FILTER(fact_shipment, fact_shipment[on_time_flag] = 0),
    fact_shipment[actual_transit_days] - fact_shipment[promised_transit_days]
)

// 수익성 지수
ProfitabilityIndex = 
VAR AverageMargin = AVERAGE(fact_shipment[gross_margin])
VAR CurrentMargin = [TotalMargin]
RETURN
DIVIDE(CurrentMargin, AverageMargin, 0)
```

---

## 8. 추가 팁 및 베스트 프랙티스

### 8.1 성능 최적화

1. **DirectQuery 대신 Import 모드 사용**
2. **불필요한 컬럼 제거**
3. **관계 최적화**: 일대다 관계 유지
4. **측정값 최적화**: SUMX보다 SUM 선호

### 8.2 사용자 경험

1. **일관된 색상 테마 사용**
2. **툴팁 사용자화**
3. **드릴스루 페이지 활용**
4. **북마크로 시나리오 저장**

### 8.3 유지보수

1. **측정값 그룹화**
2. **주석 달기**
3. **테스트 데이터로 검증**
4. **정기적인 데이터 새로고침 설정**

---

이 가이드를 따라 단계별로 구현하면 완전한 물류 대시보드를 구축할 수 있습니다. 각 페이지는 독립적으로 구현 가능하며, 필요에 따라 추가 기능을 확장할 수 있습니다.
