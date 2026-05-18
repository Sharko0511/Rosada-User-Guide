# Demo 05 — Sale Order Discount Stack (Tier + Birthday + Redeem)

**Persona**: Sales counter tạo đơn cho khách Elite
**Module**: `rosada_sale` (+ rosada_loyalty backend)
**Duration**: 10'

## Mục tiêu demo

- Tier auto-discount Elite 15%
- Birthday discount 10% với cap 50M/năm
- Đổi điểm (1pt = 1000 ₫)
- Auto-grant điểm sau confirm
- Toàn bộ stack trong 1 SO

## Pre-condition

Pick 1 customer Elite có:
- `loyalty_tier_id = Elite`
- `birthday` thuộc tháng hiện tại
- `point_balance > 1000`

Hoặc dùng "An Dương" sau khi set `birthday=1990-{this_month}-15` (đã setup từ test trước).

## Happy Path

### Step 1 — Tạo SO

1. **Bán hàng** → **Đơn hàng** → **Mới**
2. Customer = "An Dương"
3. Sau khi pick → header form xuất hiện:
   - Badge **Tier: Elite**
   - Field **Tier auto pct: 15%**
   - Field **Điểm sẵn có: 28,094**
   - 3 button mới: **Áp tier giảm giá** / **Áp ưu đãi sinh nhật** / **Đổi điểm**

### Step 2 — Add line

1. Click "Add a line" → search "Bình rượu Waterford Lismore"
2. Quantity = 5, Price unit = 5,000,000 ₫ (override)
3. Subtotal = 25,000,000 ₫ (untaxed)

### Step 3 — Áp tier discount 15%

1. Click button **Áp tier giảm giá**
2. Line mới xuất hiện:
   - Product: `[DISC_TIER] Auto giảm giá theo Tier`
   - Description: "Auto giảm 15.0% (Elite)"
   - Price: **−3,750,000 ₫**
3. Subtotal mới: 21,250,000 ₫
4. Button "Áp tier giảm giá" tự ẩn (chống double-apply)

### Step 4 — Áp birthday discount

1. Click **Áp ưu đãi sinh nhật**
2. Line mới:
   - `[DISC_BDAY] Ưu đãi sinh nhật`
   - Description: "Ưu đãi sinh nhật 10.0% (cap 50.000.000 ₫/năm)"
   - Price: **−2,125,000 ₫** (= 21.25M × 10%)
3. Subtotal: 19,125,000 ₫
4. Button cũng tự ẩn

### Step 5 — Đổi điểm

1. Click button **Đổi điểm**
2. Wizard popup:
   - `Khách hàng: An Dương`
   - `Điểm sẵn có: 28,094`
   - `Giá trị mỗi điểm: 1,000 ₫`
   - Input **Số điểm muốn đổi**: gõ `1000`
   - `Giá trị đổi: 1,000,000 ₫` (auto compute live)
3. Click **Áp dụng**
4. Line mới: `[DISC_POINT] Đổi 1000 điểm (= 1000000 ₫)` price `−1,000,000 ₫`
5. Subtotal: 18,125,000 ₫

### Step 6 — Xác nhận đơn

1. Click **Xác nhận**
2. Total tax 10%: 1,812,500 ₫
3. **Total: 19,937,500 ₫**
4. State → Sale Order

![SO with full discount stack: tier 15% + birthday 10% + redeem 1000 pts](assets/05_so_discount_stack.png)

### Step 7 — Kiểm chứng wallet update

1. Click partner "An Dương" trên SO
2. Smart button **★ Điểm**: balance đã giảm 1000 (redeem) + tăng theo accrual
3. Click **★ Điểm** → ledger:
   - Txn `redeem` -1000 pts (source S00xxx)
   - Txn `earn` +XXXX pts (source S00xxx, multiplier 2.0× Elite, hsd 31/12/n+1)
   - Tổng balance mới = 28094 − 1000 + earn

![Wallet list 50 customers](assets/05_wallet_list.png)

![Point ledger txns](assets/05_ledger_list.png)

## Expected Outcome

| Step | Subtotal | Action |
|------|---------:|--------|
| Initial | 25M | 5 × 5M |
| Tier 15% | 21.25M | −3.75M |
| Birthday 10% | 19.125M | −2.125M |
| Redeem 1000pts | 18.125M | −1M |
| Tax 10% | +1.81M | |
| **Total** | **19.94M** | |
| Earn (auto) | +3,986 pts | floor(19.94M/10K)×2.0 |

## Verify (psql)

```sql
-- SO breakdown
SELECT name, amount_untaxed, amount_total, tier_discount_applied, birthday_discount_applied
FROM sale_order WHERE partner_id=(SELECT id FROM res_partner WHERE name='An Dương' LIMIT 1)
ORDER BY id DESC LIMIT 1;

-- Wallet ledger
SELECT t.txn_type, t.reason, t.points, t.source_ref, t.expires_on
FROM rosada_point_txn t
JOIN rosada_point_wallet w ON w.id=t.wallet_id
JOIN res_partner p ON p.id=w.partner_id
WHERE p.name='An Dương'
ORDER BY t.id DESC LIMIT 5;
```

## Edge case demo (optional)

- Tạo SO 2 cho cùng An Dương trong cùng năm → áp birthday lần 2 → mã giảm chỉ tính phần còn lại trong cap 50M/năm
- Redeem nhiều hơn balance → wizard error UserError "Không đủ điểm"
- Confirm SO không qua button (auto): nếu tier auto pct > 0 và chưa applied, `action_confirm` tự áp

## Talking points

- 3 product giảm giá (`DISC_TIER`, `DISC_BDAY`, `DISC_POINT`) là service product → không ảnh hưởng tồn kho
- Cap birthday tính lại mỗi lần dùng button → query SO confirmed cùng năm với `birthday_discount_applied=True`
- Redeem rate cấu hình ở `Setting → Technical → Parameters → System Parameters → rosada_sale.point_value_vnd`
- Auto-grant điểm dùng Elite multiplier 2.0× → gấp đôi Gold
