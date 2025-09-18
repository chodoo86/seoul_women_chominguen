# fact_shipment.csv — 운송 기록(한 줄 = 운송 1건)
고객이 맡긴 화물이 실제로 이동한 **거래의 본문 데이터**입니다. 대시보드 대부분이 이 파일을 바탕으로 계산됩니다.

## 주요 컬럼(쉽게 설명)
- `shipment_id` : 운송 건 번호(주문서 같은 고유 ID)
- `customer_id` : 어느 고객의 화물인지 연결키
- 날짜들: `booked_at`(예약일) → `pickup_date`(수거) → `depart_date`(출발) → `arrival_date`(도착) → `delivered_date`(배송완료)
- 출발/도착 정보: 나라/도시/코드(`origin_*`, `dest_*`), `lane_id`(노선 ID)
- 운송 방식: `mode`(SEA/AIR/ROAD/RAIL), `service_level`(Economy/Standard/Express), `incoterms`(무역조건)
- 물량: `weight_kg`(무게), `volume_cbm`(부피), `chargeable_weight`(항공 과금 기준 무게), `container_type`(해상 컨테이너), `pieces`(박스 수)
- 돈 관련: `total_revenue`(매출), `total_cost`(원가), `gross_margin`(마진 = 매출-원가)
- 품질/리스크: `promised_transit_days`(약속 리드타임), `actual_transit_days`(실제), `on_time_flag`(제시간 도착 여부), `delay_reason_code`(지연사유), `damage_claim_flag`/`claim_amount`(파손·클레임)

## 왜 중요할까?
- **월별 물동량, 매출, 마진**을 바로 계산할 수 있음
- **온타임율, 지연 사유**로 서비스 품질을 볼 수 있음
- **모드/노선/국가별**로 성과 비교가 가능함
