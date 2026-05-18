# Walkthrough 01 — Customer 360 Onboarding

**Audience**: CRM staff thêm khách mới + dev kiểm chứng auto-tier/auto-wallet

**Time**: 5 phút (5 bước, 5 screenshots)

**Pre-condition**:
- Server up
- Login admin/admin

---

## Step 1 — Login

Mở `http://localhost:8069/web/login` → admin/admin → **Đăng nhập**.

![Login screen](assets/wt_01_step01_login.png)

---

## Step 2 — Apps Home

Sau login. Click **Liên hệ** (icon avatar xanh).

![Apps home](assets/wt_01_step02_apps.png)

---

## Step 3 — Contacts list — quan sát layout

Trang Liên hệ list:

![Contacts list with tier badges](assets/wt_01_step03_contacts_list.png)

**Cột mới do Rosada thêm vào**:
- **Hạng thành viên** (badge Gold/Diamond/Elite) — m2o tới `rosada.loyalty.tier`
- **Chi tiêu 12 tháng** (₫) — Monetary stored compute từ `sale.order.amount_total`

> Mỗi row badge "$" cuối là `sale_order_count` icon (native Odoo).

Click button **Mới** (góc trái trên).

---

## Step 4 — Form mới + nhập tên

Form trống ra. Gõ tên: `Bà Nguyễn Thị Hoa`. Tab `Customer 360` chưa visible vì chưa save.

![New partner with name only](assets/wt_01_step04_new_partner_name.png)

**Quan sát**:
- Header smart buttons: Cơ hội 0, Bán hàng 0, Đã xuất hoá đơn 0 đ, Cuộc họp 0, Số lô/sê-ri, **Hành trình 0**, **★ Điểm 0** ← 2 cái cuối là Rosada custom
- Tab "Customer 360" hiện ngay cả khi chưa save (XML inherit base form)
- Cloud icon (góc trái cạnh tên) = Save

---

## Step 5 — Tab Customer 360 (chưa save, default values)

Click tab **Customer 360**:

![Customer 360 tab default values](assets/wt_01_step05_360_empty.png)

**Quan sát 6 group**:

| Group | Field default |
|---|---|
| **Hạng thành viên** | `Gold` (auto vì spend = 0 ≥ 0 < 50M) + Chi tiêu 12 tháng `0,00` |
| **Hành trình** | Stage hiện tại trống, Journey Log Count 0 |
| **Ví điểm** | Balance/Earned/Expired = 0 |
| **Cơ bản** | Birthday, Gender, Marital, Children, Anniversary, Contact Channel |
| **Phân khúc & Giá trị** | Customer segment, Upsell potential, Loyalty score |
| **Sở thích & Lối sống** + **Cảm xúc & Mối quan hệ** | (scroll xuống) |

> **Lưu ý**: Hạng thành viên = Gold ngay cả khi partner chưa có SO — vì compute `_compute_loyalty_tier_id` chạy với `total_spend_12mo = 0`, match Gold tier (min=0). Wallet chưa tạo (lazy, đợi đến có signup bonus / SO).

### Continued steps (capture sau)

Sau khi save:
1. Header thêm: Cơ hội/Bán hàng count tracked
2. Wallet tự tạo nếu `customer_rank > 0` → grant signup bonus theo Gold (100 pts)
3. Tạo SO → confirm → spend tăng → tier auto promote nếu ≥ 50M

> Để demo full flow, xem [Walkthrough 02 — Sale Discount Stack](walkthrough_02_sale_discount_stack.md) với customer Elite có sẵn.

---

## Talking points

### Cho khách hàng
- Customer 360 không phải "form rỗng" — auto compute ngay khi pick partner
- Tier tự cập nhật khi customer có SO mới
- Wallet auto tạo, không cần thao tác extra
- 6 lookup taxonomy (Kênh / Phong cách / Thói quen / Mục tiêu / Phân khúc / Hôn nhân) admin tự thêm option

### Cho dev
- `_compute_loyalty_tier_id` depends `total_spend_12mo` → trigger khi confirm SO
- Wallet creation idempotent (search trước create) trong `_ensure_wallet`
- Smart buttons custom thông qua `<xpath position="inside">` vào `div[@name='button_box']`
- Tab Customer 360 là page mới trong notebook (xem `addons/rosada_crm/views/res_partner_views.xml`)
