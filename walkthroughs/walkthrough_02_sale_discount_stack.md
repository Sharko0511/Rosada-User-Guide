# Walkthrough 02 — Sale Discount Stack End-to-End

**Audience**: Sales counter làm đơn cho khách, hoặc dev muốn kiểm chứng tính năng

**Time**: 10 phút (10 bước, 10 screenshots)

**Pre-condition**:
- Server up: `./run-dev.sh -d rosada_dev`
- Login admin/admin
- Có ít nhất 1 customer Elite có:
  - `loyalty_tier_id = Elite`
  - `birthday` thuộc tháng hiện tại
  - `point_balance > 1000`
  - Đã có sale_order_count > 0

> Demo này dùng **An Dương** (id=17) — Elite, balance 28,094 pts, birthday set tháng 5.

---

## Step 1 — Login

Mở browser → `http://localhost:8069/web/login` → nhập `admin` / `admin` → click **Đăng nhập**.

![Login screen](assets/wt_01_step01_login.png)

---

## Step 2 — Apps Home

Sau khi login → màn hình apps. Có 14 ứng dụng — chú ý **Bán hàng**, **Liên hệ**, **POS**, **Rosada Customer 360**.

![Apps grid](assets/wt_01_step02_apps.png)

---

## Step 3 — Tạo SO mới

Click app **Bán hàng** → menu **Đơn hàng** → button **Mới**. Form trống hiện ra.

> URL trực tiếp: `/odoo/sales/new`

![New SO empty form](assets/wt_02_step01_new_so.png)

**Quan sát**: chưa có Hạng thành viên, chưa có Balance — vì chưa pick customer.

---

## Step 4 — Pick customer Elite

Click ô **Khách hàng** → gõ "An Dương" → chọn customer Elite (có 142M chi tiêu) trong dropdown.

![SO with Elite partner picked](assets/wt_02_step02_picked_partner.png)

**Quan sát ngay sau pick partner**:
- **Hạng thành viên**: badge **Elite**
- **Auto giảm giá %**: **15,00**
- **Balance**: **28.094** điểm
- Header buttons mới xuất hiện: **Áp tier giảm giá** + **Đổi điểm** (birthday button hiện sau khi add line)

> **Tại sao 3 field này?** Field `tier_id` là related store từ `partner.loyalty_tier_id`. Khi `partner_id` đổi → field cascade. Xem `addons/rosada_sale/models/sale_order.py:11-15`.

---

## Step 5 — Thêm sản phẩm

Click **Thêm sản phẩm** → search/pick 1 SP → set quantity = 5, price unit = 5,000,000.

![Line added: 5 × 5M](assets/wt_02_step03_added_line.png)

**Quan sát**:
- 1 line: 5 x 5,000,000 = 25,000,000 ₫
- Tổng: 25M ₫
- 3 buttons giờ visible: **Áp tier giảm giá**, **Áp ưu đãi sinh nhật**, **Đổi điểm**

---

## Step 6 — Click "Áp tier giảm giá" (Layer 1)

Click button **Áp tier giảm giá** trên header.

![After tier 15% applied](assets/wt_02_step04_tier_applied.png)

**Quan sát**:
- Line mới `[DISC_TIER] Auto giảm giá theo Tier` với description "Auto giảm 15.0% (Elite)" và price **−3,750,000 đ**
- Subtotal: 21,250,000 ₫
- Tổng: 20,875,000 ₫ (sau tax 10%)
- Button **Áp tier giảm giá** ẩn (chống double-apply)
- Chatter side panel ghi: `25,000,000 đ → 20,875,000 đ (Tổng)`

> **Code path**: `action_apply_tier_discount()` tạo `sale.order.line` với product `DISC_TIER` (service), `price_unit=-amount`. Set flag `tier_discount_applied=True`.

---

## Step 7 — Click "Áp ưu đãi sinh nhật" (Layer 2)

Click button **Áp ưu đãi sinh nhật**.

![After birthday 10% applied](assets/wt_02_step05_birthday_applied.png)

**Quan sát**:
- Line mới `[DISC_BDAY] Ưu đãi sinh nhật` với description "Ưu đãi sinh nhật 10.0% (cap 50.000.000 đ/năm)" và price **−2,125,000 đ**
- Tính toán: 21.25M × 10% = 2.125M (nhỏ hơn cap còn lại 50M → áp đủ)
- Subtotal: 19,125,000 ₫
- Tổng: 18,537,500 ₫
- Button **Áp ưu đãi sinh nhật** ẩn

> **Cap logic**: query SO confirmed cùng năm + `birthday_discount_applied=True` → sum đã dùng → cap còn lại = `tier.cap - used`. Xem `_birthday_cap_remaining` ở `addons/rosada_sale/models/sale_order.py:67-83`.

---

## Step 8 — Click "Đổi điểm" → wizard popup

Click button **Đổi điểm** → wizard hiện ra.

![Redeem wizard popup](assets/wt_02_step06_redeem_wizard.png)

**Quan sát**:
- Order: S00155
- Customer: An Dương
- Balance: 28.094 (số điểm sẵn có)
- Point Value Vnd: 1.000 (1 điểm = 1,000 ₫)
- Số điểm muốn đổi: 0 (input)
- Redeem Value: 0 đ (computed live khi gõ)

---

## Step 9 — Nhập 1000 điểm + áp dụng (Layer 3)

Click ô **Số điểm muốn đổi** → gõ `1000` → quan sát `Redeem Value` tự update thành **1,000,000 đ** → click **Áp dụng**.

![1000 points filled](assets/wt_02_step07_redeem_filled.png)

Sau click Áp dụng:

![Full discount stack — 4 lines](assets/wt_02_step08_full_stack.png)

**Quan sát**:
- Line mới `[DISC_POINT] Đổi điểm` với description "Đổi 1000 điểm (= 1000000 đ)" và price **−1,000,000 đ**
- Subtotal: **18,125,000 ₫**
- Tổng: 17,437,500 ₫ (chưa confirm nên balance đã giảm 1000: 28094 → 27094)

> **2 effects atomic**: line tạo + wallet redeem ghi vào ledger. Nếu transaction fail → rollback cả 2.

---

## Step 10 — Xác nhận đơn → trigger accrual

Click button **Xác nhận** trên header.

![SO confirmed — Đơn bán hàng](assets/wt_02_step09_confirmed.png)

**Quan sát**:
- Trạng thái: **Đơn bán hàng** (highlighted xanh)
- Balance: **30.580** (tăng 3.486 từ accrual)
- Math: floor(amount_total / 10K) × multiplier = floor(17,437,500 / 10,000) × 2.0 = 1,743 × 2 = **3,486** pts
- Button changed: **Tạo hoá đơn** xuất hiện
- Smart button **Gift Cards 5** (số lượng tracked)

> **Auto-accrual hook**: `sale.order.action_confirm` override → `_rosada_grant_purchase_points()`. Multiplier 2.0× từ tier Elite. HSD 31/12/2027 (n+1 năm).

---

## Step 11 — Verify ledger update

Mở wallet An Dương: URL `/odoo/rosada.point.wallet/53` (hoặc click smart button **★ Điểm** trên partner form).

![Wallet ledger after walkthrough](assets/wt_02_step10_wallet_after.png)

**Quan sát**:
- Header: Balance **30.580** / Earned **32.580** / Redeemed **2.000** / Expired **0**
- Top 2 rows mới (4 thg 5):
  - `+3.486 S00155 Mua hàng` (cộng điểm xanh)
  - `−1.000 S00155 Đổi giảm giá` (đỏ)
- Rows cũ S00153 (cũng đỏ + xanh từ test trước)
- HSD tất cả: **31 thg 12, 2027**

---

## Tổng kết math

| Step | Action | Subtotal | Sau tax 10% |
|---|---|---:|---:|
| 5 | 5 × 5M Gift Card | 25,000,000 | 27,500,000 |
| 6 | − Tier 15% Elite | −3,750,000 | |
| | = | 21,250,000 | 23,375,000 |
| 7 | − Birthday 10% (cap 50M) | −2,125,000 | |
| | = | 19,125,000 | 21,037,500 |
| 9 | − Redeem 1000 pts × 1000 ₫ | −1,000,000 | |
| | **= Subtotal** | **18,125,000** | **19,937,500** |
| 10 | Confirm → +3,486 pts (Elite 2×) | | |

**Wallet flow**: 28,094 → 27,094 (redeem -1000) → 30,580 (earn +3,486) ✓

---

## Talking points

### Cho khách hàng
- 4 layer giảm giá độc lập, có thể bật/tắt riêng
- Tự động: tier (per partner) + accrual (per confirm)
- Manual: birthday + redeem (cashier kiểm soát)
- Cap birthday tính per-customer-per-year — không bị lạm dụng

### Cho dev
- 3 service products (`DISC_TIER`/`DISC_BDAY`/`DISC_POINT`) seed sẵn — không tốn stock
- Flag `tier_discount_applied`/`birthday_discount_applied` chống double
- Redeem rate cấu hình `ir.config_parameter.rosada_sale.point_value_vnd`
- Hook `action_confirm` của `rosada_loyalty` chạy sau `rosada_sale` auto tier (do MRO)

---

## Edge cases

| Tình huống | Kết quả mong đợi |
|---|---|
| Click Áp tier 2 lần | Lần 2 không tạo thêm line (idempotent flag) |
| Birthday discount với cap đã hết | UserError "Đã hết hạn mức sinh nhật năm X" |
| Redeem nhiều hơn balance | UserError "Không đủ điểm" |
| Confirm SO mà chưa Áp tier | Auto apply tier discount trong `action_confirm` (xem `rosada_sale/models/sale_order.py:130-138`) |
| Customer Gold (auto_discount_pct = 0) | Button "Áp tier" không hiện (invisible khi pct = 0) |
