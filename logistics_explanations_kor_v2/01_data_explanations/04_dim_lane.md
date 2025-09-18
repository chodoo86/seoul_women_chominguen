# dim_lane.csv — 노선(라우트) 사전
출발지/도착지와 운송방식이 묶인 **노선 정보**입니다.

## 주요 컬럼
- `lane_id` : 노선 ID (예: 싱가포르항 → 로테르담항 / SEA)
- 출발/도착 코드: `origin_locode`, `dest_locode`
- `mode`(SEA/AIR/ROAD/RAIL), `distance_km`(대략 거리), `base_leadtime_days`(기본 리드타임)
- 지도 표시용: 출발/도착 도시/국가, 위도/경도

## 왜 중요할까?
- **Top 노선**(물량/매출/마진 상위) 파악
- **지도/네트워크 시각화**에 사용
