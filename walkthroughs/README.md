# Rosada Walkthroughs — Hands-on Step-by-Step

Tài liệu **làm-theo-từng-bước** cho cả khách hàng (xem demo) và developer (kiểm chứng tính năng + biết click ở đâu để extend).

> **Khác với `docs/demos/`**: demos là tổng quan tính năng, summary outcomes. Walkthrough là **EVERY click** với screenshot + giải thích "tại sao bước này".

> **Khác với `docs/dev-guide/`**: dev-guide tập trung code/architecture. Walkthrough tập trung **UI flow**.

## Pre-flight

```bash
cd /Users/truongtang/Projects/rosada
./run-dev.sh -d rosada_dev    # http://localhost:8069 admin/admin
```

## Walkthroughs

| # | File | Audience | Steps | Time |
|---|------|----------|------:|------:|
| 01 | [Customer 360 Onboarding](walkthrough_01_customer_onboarding.md) | CRM staff | 5 | 5' |
| 02 | [Sale Discount Stack — Full Flow](walkthrough_02_sale_discount_stack.md) | Sales counter / Dev | 10 | 10' |
| 03 | [POS Checkout End-to-End](walkthrough_03_pos_checkout.md) | Cashier / Dev | 12 | 7' |
| 04 | [Tier Admin: Add Platinum](walkthrough_04_tier_admin.md) | Admin | 4 | 5' |
| 05 | [Cron Expire: Manual Run](walkthrough_05_cron_expire.md) | Admin / IT | 5 | 4' |
| 06 | [Promotion Engine Full Flow](walkthrough_06_promotion.md) | Marketing / Sales / Cashier / Dev | 9 | 8' |
| 07 | [Survey + Customer Portrait on Contact](walkthrough_07_contact_survey_portrait.md) | CRM staff | 6 | 4' |

## Để demo cho khách

Chạy theo thứ tự:
1. Walkthrough 02 — đỉnh cao tính năng (4 layer giảm giá + auto accrual)
2. Walkthrough 01 — onboarding flow
3. Walkthrough 03 — POS

40 phút phủ luồng end-to-end.
