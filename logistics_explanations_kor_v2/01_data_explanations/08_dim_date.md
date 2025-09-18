# dim_date.csv — 날짜 차원 테이블
날짜를 **연/분기/월/주** 등으로 쉽게 묶어주는 달력표입니다.

## 주요 컬럼
- `date`, `date_key`(YYYYMMDD 정수키)
- `year`, `quarter`, `month`, `month_name`
- `week`, `day`, `iso_week_start`(그 주의 월요일 날짜)

## 왜 중요할까?
- 라인차트/막대차트에서 **월별/분기별** 집계에 꼭 필요
- 코호트에서 **월차(M+1, M+2 …)** 계산에 도움
