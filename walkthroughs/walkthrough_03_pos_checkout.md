# Walkthrough 03 — POS Checkout End-to-End

**Audience**: Cashier showroom + dev kiểm chứng tier badge + auto-accrual

**Time**: 7 phút (12 bước, 12 screenshots)

**Pre-condition**:
- Server up, login admin/admin
- POS config "Rosada Showroom" tồn tại (id=1)
- Có sản phẩm với `available_in_pos=True` (>= 1 SP)

> **Setup nhanh** nếu chưa có POS products:
> ```sql
> psql -U odoo -d rosada_dev -c "UPDATE product_template SET available_in_pos=true WHERE active LIMIT 50;"
> ```

---

## Step 1 — Apps home

Sau login → Apps grid. Click icon **POS** (purple/yellow shop).

![Apps home](assets/wt_03_step01_apps.png)

---

## Step 2 — POS Dashboard

URL: `/odoo/point-of-sale`

![POS dashboard with Rosada Showroom config](assets/wt_03_step02_dashboard.png)

**Quan sát**:
- Card **Rosada Showroom** với badge **Cần đóng** (cam) — session đang mở
- Button **Tiếp tục bán**
- Top menu: Bảng điều khiển / Đơn hàng / Sàn phẩm / Báo cáo / Cấu hình

> Nếu lần đầu mở: badge sẽ là "Mở sẵn sàng" — click để mở session.

---

## Step 3 — POS landing screen

Click **Tiếp tục bán** (hoặc URL `/pos/ui?config_id=1`). Màn hình landing trống:

![POS landing — Mở máy tính tiền](assets/wt_03_step03_pos_landing.png)

**Quan sát**:
- Đồng hồ realtime + ngày
- Card lớn **Mở máy tính tiền** — click để vào UI bán
- Button **Back-end** ở dưới — quay về backend Odoo
- Logo placeholder ("Your logo")

Click card **Mở máy tính tiền**.

---

## Step 4 — Cash control (nếu mới mở session)

Modal "Kiểm soát mở phiên" hiện ra (chỉ lần đầu mỗi ca):

![Cash control modal — Tiền mặt khi mở](assets/wt_03_step04_cash_control.png)

**Quan sát**:
- Field **Tiền mặt khi mở**: 0 (cashier nhập số tiền đầu ca)
- Ghi chú mở phiên (optional)
- Button **Mở máy tính tiền** / **Huỷ bỏ**

> Nếu skip cash control (config tắt) → đi thẳng vào cart screen ở step 5.

Click **Mở máy tính tiền**.

---

## Step 5 — Empty cart + product browse

POS UI loaded với cart trống bên trái + product list bên phải:

![POS empty cart with search](assets/wt_03_step05_search.png)

**Quan sát layout**:
- Top bar: tab **Đăng ký** (cart) / **Đơn hàng** / + / 1001 (số phiếu) / search box / barcode icon / user / menu
- Left side: cart trống, "Khách hàng" / "Ghi chú" buttons
- Right side: product grid (thấy "Bình rượu pha lê Samba" sau search)

> Sản phẩm chỉ load khi user search hoặc khi POS đã có cache. Nếu đầu tiên search trả "Không tìm thấy" → click **Tìm kiếm thêm** (server-side search).

Search box gõ **"Bình"** → product card "Bình rượu pha lê Samba" hiện.

![Search result with product](assets/wt_03_step05_pos_cart_with_products.png)

---

## Step 6 — Click product → add to cart

Click **Bình rượu pha lê Samba**:

![Product added to cart](assets/wt_03_step06_product_added.png)

**Quan sát**:
- Cart left: 1 dòng "1 Bình rượu pha lê Samba" — 1.925.000 đ
- Tổng phía dưới: Thuế **175.000 đ**, Tổng **1.925.000 đ**
- Numpad keys (1-9, 0, +/-, comma, ⌫)
- Mode tabs: **SL** (số lượng, đang chọn) / **%** (discount) / **Giá** (override price)
- Button cart actions: **Khách hàng** / **Ghi chú** / **3 dots** / **Thanh toán** (purple, lớn)

> **Click product 2 lần** để +qty hoặc dùng SL=1, gõ số.

---

## Step 7 — Click "Khách hàng" → partner list

Click button **Khách hàng** (cạnh Ghi chú).

![POS partner list with tier badges](assets/wt_03_step07_partner_list.png)

**Quan sát Rosada custom**:
- Mỗi row có **2 badge** (do `rosada_pos` extend OWL template):
  - **Tier**: 🎖️ Gold (cam) / 🏆 Diamond (xanh) / 👑 Elite (tím)
  - **⚡ Số dư điểm** (xanh lá, vd "30580 đ")
- An Dương (id=17 Elite, tím) hiện balance **30.580 đ** — đã update từ Walkthrough 02
- Search box top right để filter
- Button **Tạo** để add new partner inline

Search "An Dương" → 2 kết quả → click row Elite (30580 đ).

---

## Step 8 — Customer picked → cart updated

![Cart with customer An Dương selected](assets/wt_03_step08_partner_picked.png)

**Quan sát**:
- Button "Khách hàng" → đổi thành **An Dương** (highlight teal)
- Tier badge không hiển thị inline cart (chỉ trong partner list — Rosada chưa extend cart header)
- Tổng vẫn 1.925.000 đ

> **Iter sau**: hiển thị tier badge trên cart header để cashier nhanh biết áp manual discount % bao nhiêu.

---

## Step 9 — Click "Thanh toán"

Click button **Thanh toán** (purple lớn). Payment screen:

![Payment screen with cash/bank](assets/wt_03_step09_payment_screen.png)

**Quan sát**:
- Top: **1.925.000 đ** (số tiền cần thu)
- Sidebar trái: 2 payment method icon — **Tiền mặt** + **Chuyển khoản** (do `pos.payment.method` config)
- Numpad full width: 0-9 + +10/+20/+50 (quick add) + comma + ⌫
- Bottom: Khách hàng "An Dương" / Hóa đơn checkbox (request invoice)
- **Quay lại** / **Xác nhận** (disabled — chưa pick payment method)

---

## Step 10 — Click "Tiền mặt"

Click sidebar **Tiền mặt**:

![Cash payment selected](assets/wt_03_step10_payment_cash.png)

**Quan sát**:
- Line "Tiền mặt 1.925.000 đ" trong panel chính (highlighted xanh nhạt)
- "Tiền thừa: 0 đ" (không nợ + không thừa)
- Button **Xác nhận** giờ enabled (purple)

> Nếu cashier nhận hơn (vd 2M) → dùng numpad gõ 2,000,000 → "Tiền thừa: 75.000 đ" hiện.

---

## Step 11 — Click "Xác nhận" → receipt screen

Click **Xác nhận**. Backend:
- Tạo `pos.order` với state=paid
- Hook `_process_saved_order` fire → `_rosada_grant_pos_points()`
- Wallet add txn earn

Frontend chuyển sang receipt:

![Receipt screen — Thanh toán thành công](assets/wt_03_step11_receipt.png)

**Quan sát**:
- Banner xanh **"Thanh toán thành công 1.925.000 đ"**
- Button **Chỉnh sửa thanh toán** (refund/adjust)
- **In biên lai đầy đủ** + email field + send icon (gửi receipt qua email)
- Receipt panel bên phải:
  - Logo "Your logo"
  - Vé 261-1-000001
  - 12:54 4/5/2026
  - Phục vụ bởi: Administrator
  - **An Dương** + địa chỉ
  - Line: 1 Bình rượu pha lê Samba 1.750.000 đ × 1
  - Thành tiền: 1.750.000 đ + Thuế 10%: 175.000 đ = Tổng **1.925.000 đ**
  - Tiền mặt: 1.925.000 đ
  - QR code link tới `/pos/ticket` (customer xem online)
  - Footer: Rosada Showroom

Button **Đơn hàng mới** (góc trái dưới) để tạo đơn tiếp theo.

---

## Step 12 — Verify backend wallet update

Mở backend wallet An Dương: `/odoo/rosada.point.wallet/53`.

![Wallet ledger after POS checkout](assets/wt_03_step12_wallet_after_pos.png)

**Quan sát**:
- Header: Balance **30.964** (was 30.580 → +384 pts từ POS)
- Earned Total: 32.964 (was 32.580 → +384)
- Top txn: `12:55 4 thg 5 — An Dương — Cộng điểm — Mua hàng — +384 — Rosada Showroom - 000001 — 31 thg 12 2027`
- **Source ref** = tên POS order: `Rosada Showroom - 000001`

**Math verify**:
- POS amount_total: 1,925,000 đ
- floor(1,925,000 / 10,000) = 192
- × multiplier 2.0 (Elite) = **384 pts** ✓
- Expires: 31/12/2027 (n+1 năm)

---

## Tổng kết flow

```
Apps → POS → Tiếp tục bán → Cash control
  → Search "Bình" → Click product → Cart 1.925.000 đ
  → Click "Khách hàng" → Pick An Dương Elite (badge tím + 30580 đ)
  → Click "Thanh toán" → Click "Tiền mặt" → Click "Xác nhận"
  → Receipt screen + backend hook fire
  → Wallet +384 pts (multiplier 2.0× Elite)
```

12 click thực tế, ~7 phút walk-through.

---

## Talking points

### Cho cashier
- Tier badge giúp nhận biết VIP customer ngay khi pick
- Cảnh báo thầm: customer Elite → tự dùng discount native 15% theo tier
- Sau Validate → backend tự cộng điểm, không cần thao tác extra

### Cho dev
- POS extension layered:
  - **Backend**: `pos.session._load_pos_data_models` thêm tier model + `res.partner._load_pos_data_fields` thêm 3 field
  - **Frontend**: OWL `t-inherit` template `point_of_sale.PartnerLine` + xpath insert badges
  - **Hook**: `pos.order._process_saved_order` override
- Idempotent: dedupe txn theo `source_ref` — sync lần 2 không tạo trùng
- Asset bundle: `point_of_sale._assets_pos` → glob `overrides/**/*` auto pick
- Mixin requirement: `_inherit = ["rosada.loyalty.tier", "pos.load.mixin"]` để model loadable

---

## Edge cases

| Tình huống | Kết quả |
|---|---|
| POS partner không có customer_rank | Vẫn hiện trong list nhưng không có balance badge |
| Customer chưa có wallet | Sau confirm, hook tự `_ensure_wallet` → tạo + grant |
| POS sync lại order paid | `search_count(source_ref=POS_NAME, reason=purchase)` skip duplicate |
| Customer đã có tier promote do SO | Multiplier dùng tier hiện tại lúc POS confirm |
| Walk-in (no partner) | Skip accrual hoàn toàn (filter `customer_rank > 0`) |

---

## What POS does NOT auto-do (manual cashier action)

- Auto Elite 15% discount — cashier tự dùng button **%** + nhập 15
- Birthday discount + cap check — không phát hiện auto
- Point redeem — không có wizard riêng trong POS
- Free shipping flag — không trigger trong POS

→ **Iter 2 roadmap** (chưa làm):
- Custom OWL button "Auto tier" trong control buttons
- Birthday alert popup khi pick partner birthday tháng này
- Redeem widget (input pts → preview redeem value → áp line)
