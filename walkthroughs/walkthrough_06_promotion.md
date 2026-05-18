# Walkthrough 06 — Promotion Engine Full Flow

**Audience**: Marketing manager + Sales staff + Cashier + Dev

**Time**: 8 phút (9 bước, 9 screenshots)

**Module**: `rosada_promotion`

**Pre-condition**:
- Server up, login admin
- Đã cài `rosada_promotion` addon
- 3 demo campaign seed có sẵn: SUMMER25, WELCOMEELITE, COMBO3
- Admin được add vào group `Marketing/Manager (quản lý chiến dịch)`

---

## Tổng quan tính năng (theo yêu cầu PO Rosada)

> Slide PO "HỆ THỐNG KHUYẾN MÃI ĐA TẦNG":
> - Giảm giá theo từng sản phẩm
> - Giảm giá theo Combo
> - Giảm giá trên tổng giá trị đơn hàng
> - Thiết lập theo từng chiến dịch Marketing cụ thể

`rosada_promotion` triển khai 4 yêu cầu này dưới dạng 3 model + engine + REST API + POS frontend.

---

## Step 1 — Apps home → Khuyến mãi

Sau khi login, click app **Khuyến mãi** (icon tag).

![Apps home](assets/wt_06_step01_apps_home.png)

URL trực tiếp: `/odoo/action-688` (action ID có thể khác).

---

## Step 2 — Campaign Kanban — 3 demo campaign

Click menu "Chiến dịch" trên top nav. Kanban view nhóm theo state:

![Kanban view với 3 campaigns: SUMMER25/WELCOMEELITE active + COMBO3 draft](assets/wt_06_step01_campaign_kanban.png)

**Quan sát**:
- **Đang chạy (2)**: SUMMER25 (badge "Cần mã" + đã giảm 1.000.000 đ) + WELCOMEELITE (badge "Auto" + Elite tag + đã giảm 600.000 đ)
- **Nháp (1)**: COMBO3 (Cần mã)
- Mỗi card hiện: code, ngày, mục tiêu tier, lượt sử dụng, tổng đã giảm
- Có thể switch sang List view (icon top-right) hoặc tạo Mới

---

## Step 3 — Mở SUMMER25 form

Click vào card SUMMER25:

![SUMMER25 campaign form với rule order_total 10% cap 1M](assets/wt_06_step02_campaign_form.png)

**Quan sát**:
- Header: state machine **Nháp → Đang chạy → Hết hạn** + button "Huỷ"
- General info: code, date_start/end, max_usage_per_customer
- Tab **Quy tắc**: list rule (rule_type, discount_type, value, max cap)
- Tab **Lịch sử áp dụng**: usage log immutable
- Tab **Mô tả & Banner**: rich HTML + banner_image

> SUMMER25 có 1 rule: `order_total` 10% đơn ≥ 5M, cap 1M. Khách dùng tối đa 2 lần.

---

## Step 4 — Tạo SO + apply promotion

Vào Bán hàng → tạo SO mới với An Dương (Elite, partner_id=17), 2 line:
- Bình rượu Waterford x1 @ 6M ₫
- Bình rượu Lismore x2 @ 3M ₫
- Subtotal: 12M ₫

![SO trước apply: subtotal 12M](assets/wt_06_step03_so_before.png)

Header có button mới **"Áp khuyến mãi"** (do `rosada_promotion` inherit `view_order_form`).

---

## Step 5 — Click "Áp khuyến mãi" → Wizard

![Wizard popup nhập code](assets/wt_06_step04_wizard.png)

**Quan sát**:
- Modal "Áp khuyến mãi" với 2 field: Order (readonly) + Code (input)
- Placeholder "VD: SUMMER25"
- 2 button: Áp dụng / Huỷ

Nhập code `WELCOMEELITE` → click **Áp dụng**.

---

## Step 6 — Discount line tự xuất hiện

![SO sau apply: line DISC_PROMO -600.000 ₫](assets/wt_06_step05_so_after_apply.png)

**Quan sát**:
- Line mới `[DISC_PROMO] Giảm giá khuyến mãi`
- Description: "Khuyến mãi: 5% mọi đơn Elite [WELCOMEELITE]"
- Price: **−600.000 ₫** (5% × 12M)
- Subtotal mới: 11.400.000 ₫
- Tổng sau tax 10%: 12.540.000 ₫
- Chatter log thay đổi total: 13.2M → 12.54M

**Code tracking**: line được tag `promotion_rule_id` → engine quản lý riêng, không bị xoá khi user edit line khác.

---

## Step 7 — Tab "Khuyến mãi" — usage log

Click tab **Khuyến mãi** trong notebook:

![Tab Khuyến mãi với usage row WELCOMEELITE 600K](assets/wt_06_step06_promo_tab.png)

**Quan sát**:
- **Mã khuyến mãi đã áp**: WELCOMEELITE
- **Tổng giảm khuyến mãi**: 600.000 đ
- List usage: applied_at, campaign, rule, discount_amount, code_entered
- Immutable log (create only, không edit/delete)

> Per yêu cầu audit trail: mỗi lần áp đều ghi 1 record để track + budget cap.

---

## Step 8 — POS frontend: button "Áp khuyến mãi"

Mở POS → cart screen → click icon **3 chấm** (more) → modal "Tác vụ":

![POS control buttons modal với button Áp khuyến mãi](assets/wt_06_step07_pos_button.png)

**Quan sát**:
- Button **"Áp khuyến mãi"** (icon tag) xuất hiện ở góc dưới phải, cạnh "Huỷ đơn hàng"
- Được render bởi OWL template extension `rosada_promotion.ControlButtonsExtend` (xpath insert vào `point_of_sale.ControlButtons`)

Click → popup nhập code:

![POS popup nhập mã khuyến mãi với placeholder SUMMER25](assets/wt_06_step08_pos_popup.png)

**Quan sát**:
- Title "Nhập mã khuyến mãi"
- Input placeholder "VD: SUMMER25"
- 2 button: Áp dụng / Huỷ bỏ

> Popup dùng `TextInputPopup` native của POS, tận dụng `makeAwaitable(dialog, ...)` để async/await pattern.

---

## Step 9 — POS apply flow (sau khi nhập code)

Khi nhập code + Áp dụng → JS frontend gọi RPC `pos.order.rosada_compute_promotion` với snapshot lines + partner_id. Backend:
1. Validate eligibility (date/tier/max_usage)
2. Tính discount với pure-Python evaluator
3. Trả về `{ok, amount, discount_product_id, campaign_name, campaign_code}`

Frontend `addLineToCurrentOrder()` thêm line `DISC_PROMO` với `price_unit=-amount`, tag campaign code vào `full_product_name`.

Sau payment validate, hook `pos.order._process_saved_order` → `_rosada_log_promotion_usage()` quét lines `DISC_PROMO*` parse code từ `full_product_name` → tạo `rosada.promotion.usage` record (server-authoritative).

---

## API testing (cho FE team)

### `GET /api/promotions`
```bash
curl http://localhost:8069/api/promotions -b cookies.txt | jq
```

### `POST /api/promotions/preview`
```bash
curl -X POST http://localhost:8069/api/promotions/preview \
  -H "Content-Type: application/json" \
  -d '{
    "partner_id": 17,
    "lines": [{"product_id": 205, "quantity": 2, "price_unit": 5000000}],
    "codes": ["SUMMER25", "WELCOMEELITE"]
  }' -b cookies.txt | jq
```

### `POST /api/sale-orders` (extend với promotion_codes)
```bash
curl -X POST http://localhost:8069/api/sale-orders \
  -H "Content-Type: application/json" \
  -d '{
    "partner_id": 17,
    "lines": [{"product_id": 205, "quantity": 2, "price_unit": 5000000}],
    "promotion_codes": ["SUMMER25"],
    "auto_confirm": false
  }' -b cookies.txt | jq
```

Postman collection: `docs/postman/rosada-promotion-api.postman_collection.json`

---

## DoD checklist

| # | Item | Status |
|---|---|---|
| 1 | Backend: 3 model (campaign/rule/usage) + 4 rule_type | ✅ |
| 2 | Engine: per_product / order_total / combo / campaign | ✅ (xem test smoke) |
| 3 | Wizard SO: button + popup nhập code | ✅ (step 4-6) |
| 4 | API REST: list / preview / SO extend | ✅ (xem Postman) |
| 5 | POS data load: 3 model (tier + campaign + rule) | ✅ |
| 6 | POS frontend: button "Áp khuyến mãi" trong control modal | ✅ (step 8) |
| 7 | POS RPC backend: `rosada_compute_promotion` | ✅ |
| 8 | POS apply line: tag campaign code vào line | ✅ |
| 9 | Server-authoritative usage log on POS paid | ✅ |
| 10 | Daily cron state transition (draft→active→expired) | ✅ |
| 11 | Demo seed 3 campaigns | ✅ |

---

## Notes & known limitations

### Khi đổi `available_in_pos` trên product DISC_PROMO

Nếu set qua XML `noupdate=1` thì lần upgrade thứ 2 KHÔNG ghi đè. Trên DB cũ phải `UPDATE product_template SET available_in_pos=true WHERE default_code LIKE 'DISC_PROMO%';` + reload POS session để products được fetch lại.

### POS frontend cần POS session fresh

Nếu sửa code JS, browser cache + POS session indexedDB có thể giữ state cũ. Để reset:
1. Backend: close POS session
2. Browser DevTools: `await window.indexedDB.databases().then(dbs => Promise.all(dbs.map(d => window.indexedDB.deleteDatabase(d.name))))`
3. Reload `/pos/ui?config_id=1`

### Combo rule + free_gift discount_type

Trong v1, free_gift tính discount = `gift.lst_price × bundles` (lump sum, không tạo line free gift product). Iter sau có thể split thành 2 line: `+gift qty bundles @ 0₫` + line discount âm để track tồn kho gift.

### Stack với tier + birthday + redeem

Engine filter base = `sum(price_subtotal where not display, not promotion_rule_id, default_code not in DISC_TIER/BDAY/POINT)`. Stack với existing rosada_sale discount theo thứ tự áp.

### Race condition max_usage_total

`FOR UPDATE` lock trong `_apply_promotion_code` đảm bảo 2 user apply cùng code không vượt cap.

---

## Tham khảo

- Model code: `addons/rosada_promotion/models/promotion_campaign.py`, `promotion_rule.py`, `promotion_usage.py`
- Engine: `addons/rosada_promotion/models/sale_order.py` (per_product/order_total/combo)
- POS hook: `addons/rosada_promotion/models/pos_order.py`
- Frontend: `addons/rosada_promotion/static/src/overrides/components/promotion_button/`
- API: `addons/rosada_promotion/controllers/promotion_api.py`
- API schema: `fe-api-schema.md` (section N)
- Postman: `docs/postman/rosada-promotion-api.postman_collection.json`
