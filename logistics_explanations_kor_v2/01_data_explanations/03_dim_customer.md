# dim_customer.csv — 고객 마스터
고객의 기본 정보를 담은 표입니다.

## 주요 컬럼
- `customer_id`, `customer_name`
- `hq_country`(본사 국가), `industry`(산업), `company_size`(규모: SMB/Mid/Enterprise)
- `sales_owner_id`(담당 영업), `contract_flag`(계약 여부)
- `first_ship_date`(이 고객이 처음 운송한 날짜)

## 왜 중요할까?
- 산업/국가/규모에 따라 **고객군 비교** 가능
- `first_ship_date`를 이용해 **코호트(첫 거래 기준 그룹)** 분석 가능
