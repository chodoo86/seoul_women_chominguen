
# Logistics Minimal Dataset (Synthetic)

- Period: 2024-01-01 ~ 2025-08-31
- Volume: 5000 shipments, 320 customers, 15 lanes
- Currency: Mixed (USD/EUR/SGD/KRW) with monthly FX to USD
- All records are synthetic for analytics prototyping.

## Files
- fact_shipment.csv — 1 row per shipment
- fact_invoice_payment.csv — 1 row per invoice (mapped 1:1 to shipment here)
- dim_customer.csv — customer master (+ first_ship_date)
- dim_lane.csv — lane catalog with base leadtime and geocoordinates
- dim_geo.csv — location master (ports/airports/cities)
- dim_mode.csv — freight modes
- dim_service.csv — service levels
- dim_date.csv — date dimension
- dim_currency_fx.csv — monthly FX rates to USD
