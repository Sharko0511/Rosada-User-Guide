# Rosada Demo Scenarios

Tập hợp các luồng happy-path để demo cho stakeholder/PO/QA. Mỗi file là 1 scenario độc lập, chạy được end-to-end trên DB `rosada_dev`.

## Pre-flight

- Server up: `cd /Users/truongtang/Projects/rosada && ./run-dev.sh -d rosada_dev`
- URL: <http://localhost:8069>
- Login: `admin` / `admin`
- Default DB: `rosada_dev`
- Seed data có sẵn: 50 customers, 196 SP, 151 SOs, 216 journey logs, 50 ví điểm

![Rosada apps home](assets/00_home.png)

## Scenarios

| # | File | Persona | Time |
|---|------|---------|------|
| 01 | [Product Catalog](demo_01_product_catalog.md) | Sales staff | 5' |
| 02 | [Customer 360 Onboarding](demo_02_customer_360.md) | CRM staff | 8' |
| 03 | [Loyalty Tier & Journey](demo_03_loyalty_tier_journey.md) | CRM manager | 6' |
| 04 | [KPI Dashboard](demo_04_kpi_dashboard.md) | C-level | 4' |
| 05 | [Sale Order Discount Stack](demo_05_sale_order_full_stack.md) | Sales counter | 10' |
| 06 | [POS Checkout](demo_06_pos_checkout.md) | Cashier | 7' |
| 07 | [Tier Privilege Config](demo_07_tier_config.md) | Admin | 5' |
| 08 | [Point Expiry Cron](demo_08_point_expire.md) | Admin | 3' |
| 09 | [Promotion Wizards — Quick-create + Multi-code](demo_09_promotion_wizards.md) | Marketing + Sales | 6' |

## Khuyến nghị thứ tự demo cho khách

1. **#04 KPI Dashboard** — overview big picture (4')
2. **#02 Customer 360** — chiều sâu data per khách (8')
3. **#03 Loyalty + Journey** — auto-compute logic (6')
4. **#05 Sale Order full stack** — luồng business critical (10')
5. **#06 POS** — touchpoint store (7')
6. **#07 #08 #01** — admin/config (tuỳ thời gian)

Total ~40 phút.
