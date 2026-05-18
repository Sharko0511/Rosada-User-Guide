# Demo 02 — Customer 360 Onboarding

**Persona**: CRM staff thêm khách mới + cập nhật thông tin
**Module**: `rosada_crm`
**Duration**: 8'

## Mục tiêu demo

- 5 nhóm dữ liệu Insight khách hàng (Cơ bản / Sở thích / Cảm xúc / Phân khúc / Loyalty)
- Tất cả taxonomy field là m2o → mở rộng được không cần code
- Auto-tier theo spend 12mo

## Happy Path

### Step 1 — Tạo khách mới

1. **Liên hệ** → button **Mới**
2. Nhập: `Name: Bà Nguyễn Thị Hoa`, `Phone: 0901234567`, `Email: hoa@example.com`
3. Set **Customer rank**: 1 (mark là customer — auto bằng Sales menu)
4. **Save**

![Contacts list with tier badges + Chi tiêu 12 tháng](assets/02_contacts_list.png)

### Step 2 — Mở tab Customer 360

1. Trên form contact → notebook tab **Customer 360**
2. Thấy 6 group nội dung:

![Partner form smart buttons](assets/02_partner_form.png)

![Customer 360 tab](assets/02_customer_360_tab.png)

#### 2.1. Hạng thành viên (auto compute)
- `Hạng thành viên`: chưa có (chưa có SO) — sẽ auto Gold sau khi có SO
- `Chi tiêu 12 tháng`: 0 ₫
- Click smart button **★ Điểm**: 0 (ví chưa tạo)

#### 2.2. Hành trình
- `Stage hiện tại`: chưa có
- Smart button **🛣️ Hành trình**: 0

#### 2.3. Cơ bản
- `Birthday`: 1985-03-12
- `Gender`: Nữ
- `Tình trạng hôn nhân`: Đã kết hôn (m2o → list 5 option)
- `Số con`: 2
- `Ngày kỷ niệm`: 2008-11-22
- `Kênh liên hệ ưu tiên`: Zalo

#### 2.4. Sở thích & Lối sống
- `Phong cách yêu thích`: Classic
- `Màu sắc yêu thích`: Vàng champagne
- `Thói quen sử dụng`: Trưng bày + Dùng hàng ngày
- `Thức uống yêu thích`: Champagne
- `Sở thích cá nhân`: Yoga, sưu tầm pha lê

#### 2.5. Cảm xúc
- `Mục tiêu mua sắm`: Cho bản thân
- `Người ảnh hưởng quyết định`: Chồng
- `Người mua cùng`: Chị gái
- `Dịp mua hàng`: Sinh nhật, kỷ niệm cưới
- `Kỳ vọng khi mua`: Chất lượng cao + dịch vụ tận tâm
- `Pain points`: Sợ hàng giả

#### 2.6. Phân khúc
- `Phân khúc khách hàng`: Customer
- `Khả năng upsell/cross-sell`: Cao
- `Điểm trung thành`: 75

3. **Save**

### Step 3 — Tạo SO test

1. **Bán hàng** → **Đơn hàng** → **Mới**
2. Customer = "Bà Nguyễn Thị Hoa"
3. Add 1 line: `Bình rượu Waterford Lismore × 2` = 24.7M ₫
4. **Xác nhận**

### Step 4 — Quay lại contact

1. Mở contact "Bà Nguyễn Thị Hoa"
2. Tab Customer 360 → group **Hạng thành viên**:
   - `Chi tiêu 12 tháng`: 24,7M ₫ (auto compute)
   - `Hạng thành viên`: **Gold** badge (vì < 50M)
3. Smart button **★ Điểm**: ~2470 (= floor(24.7M/10K) × 1.0× Gold) + signup 100 = 2570

### Step 5 — Filter & Group by

1. Quay về **Liên hệ** list
2. Search bar → click filter **"Có sinh nhật"** → filter khách có birthday
3. Group by **Hạng thành viên** → 4 nhóm: Gold, Diamond, Elite, Chưa hạng
4. Group by **Phong cách yêu thích** → 5 nhóm Classic/Modern/Art Deco/Minimalist/Eclectic
5. Search field "Phong cách yêu thích" = "Classic" → filter đúng

## Expected Outcome

- Customer 360 ghi đầy đủ 5 nhóm
- Tier auto Gold ngay sau SO 24.7M
- Wallet auto tạo + signup bonus + purchase points
- Filter/group hoạt động trên cả m2o lookup

## Verify (psql)

```sql
SELECT name, total_spend_12mo, point_balance,
  (SELECT name FROM rosada_loyalty_tier WHERE id=p.loyalty_tier_id) as tier
FROM res_partner p WHERE name LIKE '%Nguyễn Thị Hoa%';
```

## Talking points

- 6 lookup model (kênh liên hệ, phong cách, thói quen, mục tiêu, phân khúc, hôn nhân) admin tự thêm option mới mà không cần dev (Liên hệ → Cấu hình → Rosada Customer 360)
- Smart button cho phép drill-down nhanh (ví điểm, journey logs)
- Tier auto compute trigger bởi `sale_order_ids.amount_total/state/date_order` — confirm SO là tier cập nhật ngay
