# fact_invoice_payment.csv — 청구/수금 데이터(인보이스)
배송이 끝난 뒤 발행한 **청구서(인보이스)와 결제일**이 들어 있습니다.

## 주요 컬럼
- `invoice_id`, `shipment_id`, `customer_id`
- `invoice_date`(청구일), `due_date`(지불기한), `paid_date`(실제 지불일, 비면 미지급)
- 금액: `invoice_amount`(현지통화), `currency`(통화), `invoice_amount_usd`(USD로 환산), `tax`(세금)
- `writeoff_flag`(못 받는 돈으로 처리했는가)

## 왜 중요할까?
- **DSO(매출채권 회전일)** = 돈을 받기까지 걸린 평균 일수
- **미수/연체** 파악 → 영업/재무 리스크 관리
