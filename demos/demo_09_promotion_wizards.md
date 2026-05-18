# Demo 09 — Promotion Wizards (Quick-create + Multi-code)

**Persona**: Marketing manager (Quick-create) + Sales counter (Multi-code)
**Module**: `rosada_promotion`
**Duration**: 6 phút (6 bước, 6 screenshots)

## Mục tiêu demo

- **Wizard 1 — Tạo nhanh chiến dịch**: marketing 1 click tạo flash sale với multi-select 10-50 SP, không cần edit từng field
- **Wizard 2 — Áp nhiều mã cùng lúc**: sales nhập nhiều code trong 1 popup, hệ thống tự apply hết + báo từng code status

## Pre-condition

- Server up: `./run-dev.sh -d rosada_dev`
- Login admin/admin
- Đã cài `rosada_promotion`
- Admin được add vào group **Marketing/Manager (quản lý chiến dịch)**

## Happy Path

### Step 1 — Apps home → Khuyến mãi

![Apps grid với app Khuyến mãi](assets/09_step01_apps.png)

Click app **Khuyến mãi** (icon tag).

---

### Step 2 — Campaign Kanban ra ngay (default view)

![Kanban view filter "Đang chạy" mặc định](assets/09_step02_campaign_kanban.png)

**Quan sát**:
- Click app Khuyến mãi → vào thẳng **Chiến dịch kanban** với filter "Đang chạy" mặc định
- Top menu 3 entries: **Chiến dịch** / **Lịch sử áp dụng** / **Tạo nhanh**
- Mỗi card: code badge + dates + tier tag + lượt + tổng đã giảm
- Cards hiển thị tuỳ DB của bạn — seed mặc định có SUMMER25 + WELCOMEELITE + COMBO3, còn các campaign khác (FLASH30, MULTI1...) là do user/dev test thêm

> **Note**: Bug menu auto-mở popup "Tạo nhanh" khi click app đã được fix (commit sau Quang feedback) bằng cách gán action campaign list lên root menu + chuyển sequence "Tạo nhanh" = 30.

---

### Step 3 — Click menu "Tạo nhanh" → Wizard

Click menu **Tạo nhanh** top-bar:

![Quick-create wizard empty form với 4 group](assets/09_step03_quick_wizard_empty.png)

**Quan sát layout 4 group**:
1. **Thông tin chiến dịch**: name (default "Flash Sale"), code, dates
2. **Cấu hình**: require_code, activate_immediately, max_usage_per_customer, target_tier_ids
3. **Sản phẩm áp dụng (chọn nhiều)**: 2 m2m field
   - `product_ids`: search box gõ tên rồi multi-select
   - `product_category_ids`: chọn cả danh mục
4. **Mức giảm giá**: discount_type (Phần trăm/Cố định), discount_value, discount_max (trần)

Info banner trên cùng: *"Wizard tạo nhanh: chọn nhiều sản phẩm + đặt % giảm + 1 click tạo campaign + rule."*

---

### Step 4 — Fill data + click "Tạo campaign"

Demo fill:
- Name: `Sale Bohemia 25%`
- Code: `BOHEMIA25`
- Date end: `31/12/2026 23:59`
- require_code: ✓, activate_immediately: ✓
- max_usage_per_customer: `3`
- Products: multi-select 10 SP đầu (Bohemia/Waterford)
- Discount type: Phần trăm
- Value: `25`%, Max cap: `5.000.000` ₫

Click **Tạo campaign** → wizard close, redirect tới campaign form vừa tạo:

![Campaign form sau khi tạo từ wizard](assets/09_step04_campaign_created.png)

**Quan sát**:
- Header status: **Nháp → Đang chạy → Hết hạn** (state đã active vì check activate_immediately)
- Buttons: Huỷ / Đặt nháp
- Người phụ trách: OdooBot (admin)
- Số lần/khách: 3
- SP giảm giá: `[DISC_PROMO] Giảm giá khuy...` (default discount product)
- Tab **Quy tắc**: 1 rule auto-generated tên "Giảm 25% cho 10 sản phẩm"
  - Type: "Giảm giá theo sản phẩm" (per_product)
  - 10 product tag chip
  - Phần trăm 25%, Áp dụng: "Toàn bộ dòng đủ đ..."
- Chatter: "Rosada Promotion Campaign created" (OdooBot)

→ **Toàn bộ campaign + rule + product list** tạo trong 1 click. So với manual: phải vào Chiến dịch → Mới → Tab Quy tắc → Add rule → chọn rule_type → chọn 10 SP từ m2m → set discount → save. **~15s vs ~3 phút**.

---

### Step 5 — Test Wizard 2: Multi-code apply

Vào Bán hàng → tạo SO mới với An Dương (Gold tier), 1 line: 2 × 4M ₫ = **8M ₫ subtotal**.

Click button **Áp khuyến mãi** trên SO header → popup hiện:

![Multi-code wizard với 4 codes filled](assets/09_step05_multi_filled.png)

**Quan sát**:
- Info banner: *"Nhập 1 hoặc nhiều mã. Mỗi mã 1 dòng, hoặc phân tách bằng dấu phẩy/chấm phẩy."*
- Field "Order": S00169 (readonly)
- Field textarea với placeholder multi-line: `VD: SUMMER25 / WELCOMEELITE / LISMORE3`

Demo nhập 4 codes (test mix valid + invalid + tier mismatch):
```
STACK_A
STACK_B
WELCOMEELITE
NOPE
```

Click **Áp dụng**.

---

### Step 6 — Notification với status từng code

![SO sau apply với notification từng code](assets/09_step06_multi_result.png)

**Notification top-right** hiển thị summary:
- ✓ **STACK_A**: giảm 400.000 đ
- ✓ **STACK_B**: giảm 800.000 đ
- ✗ **WELCOMEELITE**: Khách hàng không thuộc hạng được áp dụng. (An Dương = Gold, campaign target Elite)
- ✗ **NOPE**: Không tìm thấy mã.

**→ Đã áp 2/4 mã, tổng giảm 1.200.000 đ**

**SO 169 lines**:
- Bình rượu pha lê Waterford: 8.000.000 đ
- `[DISC_PROMO]` Giảm 5% mọi đơn [STACK_A]: −400.000 đ
- `[DISC_PROMO]` Giảm 10% mọi đơn [STACK_B]: −800.000 đ

**Tổng**: 8M → 6.8M (giảm 15% = STACK_A 5% + STACK_B 10%). Chatter chatter log thay đổi: 8.800.000 → 7.480.000 ₫.

---

## Expected Outcome

| Action | Result |
|---|---|
| Wizard quick-create với 10 SP | 1 campaign + 1 rule + product_ids m2m chính xác trong < 5s |
| Multi-code 4 mã | 2 apply (STACK_A + STACK_B), 2 reject (tier mismatch + not found) |
| Notification sticky | Status per code rõ ràng (✓/✗) + tổng giảm + tỷ lệ thành công |
| SO state | Subtotal trừ đúng tổng discount, 2 line DISC_PROMO tagged promotion_rule_id |

## Verify (psql)

```sql
-- Campaign + rule vừa tạo
SELECT c.code, c.name->>'en_US' as name, c.state, c.max_usage_per_customer,
       COUNT(rp.product_product_id) as product_count
FROM rosada_promotion_campaign c
JOIN rosada_promotion_rule r ON r.campaign_id=c.id
LEFT JOIN promo_rule_product_rel rp ON rp.rosada_promotion_rule_id=r.id
WHERE c.code='BOHEMIA25'
GROUP BY c.id, c.code, c.name, c.state, c.max_usage_per_customer;
-- → BOHEMIA25 | Sale Bohemia 25% | active | 3 | 10

-- Usage log từ multi-apply
SELECT campaign_id, c.code, partner_id, discount_amount, code_entered
FROM rosada_promotion_usage u
JOIN rosada_promotion_campaign c ON c.id=u.campaign_id
WHERE u.sale_order_id=169 ORDER BY u.applied_at;
-- → 2 rows: STACK_A 400K + STACK_B 800K
```

## Edge cases đã test (smoke shell)

| Tình huống | Kết quả |
|---|---|
| `STACK_A\nSTACK_B\nNOPE` (mix valid/invalid) | 2 apply success + 1 reject với reason rõ |
| `summer25, welcomeelite;multi1,FLASH30` (mixed separator) | Split đúng 4 mã, UPPER + dedupe |
| Apply lại STACK_A lần 2 trên cùng SO | Reject với reason `already_applied` |
| Wizard không chọn product nào | ValidationError "Phải chọn ít nhất 1 SP/danh mục" |
| Wizard date_end < date_start | ValidationError "Ngày kết thúc phải sau ngày bắt đầu" |
| Tất cả mã đều fail | UserError raise với summary đầy đủ (không tạo line nào) |

## Talking points

### Cho marketing team
- **Tạo flash sale 50 SP** trong < 30s thay vì 5 phút (mass-select m2m thay vì add từng SP)
- Có thể activate ngay (`activate_immediately=True`) → không cần admin duyệt
- Tier-targeted campaign: tích sẵn target_tier_ids m2m cho Elite-only / Diamond-only promo
- Cap discount/đơn để control budget (vd 25% nhưng max 5M/đơn)

### Cho sales counter
- 1 popup nhập tất cả mã KH có → engine tự apply mã nào valid, báo mã nào reject + lý do
- Không cần mở 3 popup nhập 3 lần
- Notification sticky để xem lại trước khi confirm SO
- Mix separator (`\n`, `,`, `;`) → KH paste từ email/SMS thoải mái

### Cho dev
- `rosada.quick.campaign.wizard` là TransientModel + form view + 1 action → menu
- Logic: 1 method `action_create_campaign` tạo campaign + rule trong 1 transaction
- `rosada.apply.promotion.wizard.codes` text field + `_parse_codes` method tách + normalize
- Notification dùng `ir.actions.client` tag `display_notification` với `sticky:true` + `next: act_window_close`

## Files reference

| File | Purpose |
|---|---|
| `addons/rosada_promotion/wizards/quick_campaign_wizard.py` | TransientModel quick-create |
| `addons/rosada_promotion/wizards/quick_campaign_wizard_views.xml` | Form + action + menu |
| `addons/rosada_promotion/wizards/apply_promotion_wizard.py` | Multi-code apply logic |
| `addons/rosada_promotion/wizards/apply_promotion_wizard_views.xml` | Updated form text field multiline |
| `addons/rosada_promotion/security/ir.model.access.csv` | ACL quick wizard cho manager |
