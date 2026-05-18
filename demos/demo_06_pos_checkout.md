# Demo 06 — POS Checkout với Tier & Auto-accrual

**Persona**: Cashier showroom Rosada
**Module**: `rosada_pos`
**Duration**: 7'

## Mục tiêu demo

- POS load tier + point_balance vào partner data
- Badge tier hiển thị trong customer list
- Sau validate, backend tự cộng điểm theo tier multiplier
- Cashier áp tier % bằng built-in discount

## Pre-condition

- POS config "Rosada Showroom" đã setup (id=1)
- Cashier user đã add vào group POS user
- Có ít nhất 1 product loại "Hàng hoá" hoặc "Service" có sẵn để bán

## Happy Path

### Step 1 — Mở POS session

1. Top menu **Point of Sale** (POS app)
2. Card "Rosada Showroom" → button **New Session** → **Open**
3. POS UI loaded → cart screen rỗng

![POS landing — Mở máy tính tiền](assets/06_pos_login.png)

### Step 2 — Pick customer Elite

1. Click button **Customer** (top-right) hoặc icon người
2. Modal customer list mở
3. **Mỗi row** hiện:
   - Tên khách
   - Phone, email
   - Badge **Tier**: 🎖️ Gold (cam) / 🏆 Diamond (xanh) / 👑 Elite (tím)
   - Badge **⚡ Số dư điểm** (vd "28094 đ")
4. Search "An Dương" → click row → cart screen
5. Top header cart: tên customer + tier hiển thị

![POS partner list with tier + balance badges](assets/06_pos_partner_list.png)

### Step 3 — Thêm sản phẩm

1. Browse sản phẩm bên trái (hoặc scan barcode)
2. Click 1 SP → quantity = 1
3. Cart hiện: 1 line × 12,363,000 ₫

### Step 4 — Áp tier discount thủ công

1. Trong cart line → button **% (Discount)**
2. Nhập **15** (= tier Elite auto pct)
3. Discount % apply vào line
4. Subtotal cart: 12,363,000 × 0.85 = 10,508,550 ₫

> Note: Hiện tại POS chưa có button "Auto tier" → cashier nhập tay theo tier badge. Iter sau sẽ có button OWL tự động.

### Step 5 — Payment

1. Click **Pay**
2. Chọn payment method **Tiền mặt** (hoặc **Chuyển khoản**)
3. Cashier nhập số tiền nhận
4. Click **Validate**

### Step 6 — Receipt + backend

1. POS hiện receipt screen
2. Click **New Order** quay về home

### Step 7 — Verify backend accrual

1. Backend → **Liên hệ** → mở "An Dương"
2. Smart button **★ Điểm** → ledger có txn mới:
   - Type: `earn`
   - Reason: `purchase`
   - Points: ~2102 (= floor(10508550 / 10000) × 2.0×)
   - Source: tên POS order (vd `POS/0001`)
   - Expires: 31/12 năm sau
3. Balance updated: 28094 + 2102 = 30196

### Step 8 — Close session (optional)

1. POS → menu → **Close Session**
2. Backend tạo journal entries cho cash + bank
3. Inventory pickings được tạo nếu config bật

## Expected Outcome

- Tier badge visible ngay khi pick customer
- Sau validate, backend tự cộng điểm với multiplier
- Không cần cashier action cho accrual

## Verify

```sql
-- Latest POS order
SELECT name, partner_id, amount_total, state FROM pos_order
ORDER BY id DESC LIMIT 1;

-- Verify accrual txn
SELECT t.points, t.reason, t.source_ref, t.expires_on
FROM rosada_point_txn t
JOIN rosada_point_wallet w ON w.id=t.wallet_id
WHERE w.partner_id=(SELECT id FROM res_partner WHERE name='An Dương')
ORDER BY t.id DESC LIMIT 3;
```

## Edge case demo (optional)

- Pick Gold customer → badge **cam** + multiplier 1.0× → ít điểm hơn
- Pick guest (không có partner) → không có badge, không cộng điểm

## Talking points

- POS data load thêm 1 model `rosada.loyalty.tier` (53 model thay vì 52)
- 3 field mới trên partner data: `loyalty_tier_id`, `point_balance`, `birthday`
- Frontend extend qua **OWL template inheritance** (`partner_line.xml`) — không sửa code core
- Backend hook `_process_saved_order` để dedupe theo `source_ref` → safe nếu sync lại
- **Pending iter**: button "Auto tier discount" + birthday alert popup + redeem widget OWL
