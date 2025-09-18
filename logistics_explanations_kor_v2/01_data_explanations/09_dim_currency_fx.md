# dim_currency_fx.csv — 환율(→ USD 기준)
각 월의 통화를 **USD로 바꾸기 위한 환율**입니다.

## 주요 컬럼
- `fx_date`(월초 날짜), `from_ccy`(원통화), `to_ccy`(대상통화=USD), `fx_to_usd`(환율)
- 예: EUR→USD 1.09 라면, 1 EUR ≈ 1.09 USD

## 왜 중요할까?
- 국가가 다르면 통화도 달라요. **한 통화(USD)로 비교**하려면 환율이 필요합니다.
