# Demo 07 — Tier Privilege Config (No-code)

**Persona**: Admin/CRM manager mở rộng tier mới hoặc đổi quyền lợi
**Module**: `rosada_crm`
**Duration**: 5'

## Mục tiêu demo

- Admin tự thêm tier mới (vd "Platinum") không cần dev
- Sửa privilege (auto %, multiplier, free ship)
- Thêm/bỏ benefit catalog
- Thêm option mới cho lookup (kênh liên hệ, phong cách...)

## Happy Path

### Step 1 — Sửa tier hiện có

1. **Liên hệ → Cấu hình → Rosada Customer 360 → Hạng thành viên**
2. Click **Diamond**
3. Tab "Ưu đãi giá & điểm":
   - Đổi `Hệ số tích điểm` từ `1.5` → `1.8`
   - Bật `Free shipping`, `Vùng = HN, HCM, Đà Nẵng`
4. Tab "Sinh nhật": đổi cap từ 20M → 25M
5. **Save**

![Tier list with privilege columns](assets/07_tier_list.png)

### Step 2 — Test live

1. Vào partner Diamond bất kỳ → tạo SO
2. Confirm → ledger txn mới sẽ cộng điểm với multiplier 1.8×
3. (Cũ: 1.5×, mới: 1.8× → tăng 20% điểm)

### Step 3 — Thêm tier mới "Platinum"

1. Quay về list **Hạng thành viên** → button **Mới**
2. Form:
   - `Name`: Platinum
   - `Code`: platinum
   - `Sequence`: 40 (cao hơn Elite=30 → đẩy Elite xuống)
   - `Color`: 7 (chọn picker)
3. Tab "Ưu đãi giá & điểm":
   - Min spend: 500,000,000
   - Max spend: 0 (không giới hạn = hạng cao nhất)
   - Auto giảm: 20%
   - Hệ số điểm: 3.0×
   - Bonus đăng ký: 1000
4. Tab Sinh nhật: 15%, cap 100M, multiplier 5.0×
5. Tab Quyền lợi: thêm tags benefit có sẵn + thêm benefit mới...

### Step 4 — Đổi Elite max_spend

1. Mở **Elite** lại
2. Đổi `Max spend` từ `0` → `500,000,000` (vì Platinum bắt đầu từ 500M)
3. **Save**

### Step 5 — Recompute partners

1. Có thể recompute toàn bộ:
   - **Setting → Technical → Database Structure → Models → res.partner → Recompute fields → loyalty_tier_id**
2. Hoặc trigger 1 SO bất kỳ → cascade recompute

### Step 6 — Thêm benefit mới

1. **Liên hệ → Cấu hình → Rosada Customer 360 → Quyền lợi tier**
2. Click **Mới** ngay trên list (editable inline)
3. Nhập: `Name=Tham quan nhà máy`, `Code=factory_tour`, `Icon=fa-building`
4. **Save**
5. Quay về tier "Platinum" → tab Quyền lợi → thêm tag "Tham quan nhà máy"

### Step 7 — Thêm option lookup mới

Vd thêm phong cách "Bohemian Chic":

1. **Liên hệ → Cấu hình → Rosada Customer 360 → Phong cách yêu thích**
2. List editable → cuối list nhập:
   - `Name=Bohemian Chic`, `Code=boho`, `Sequence=60`
3. Save
4. Vào partner bất kỳ → field "Phong cách yêu thích" → dropdown đã có "Bohemian Chic"

### Step 8 — Thêm journey stage mới

1. **Rosada Customer 360 → Hành trình → Stage hành trình**
2. Mới: `Name=Reactivation`, `Code=reactivate`, `Sequence=60`, `is_won=False`
3. Save → trong journey log có thêm option Reactivation

## Expected Outcome

- 0 line code mới mà mở rộng được toàn bộ taxonomy
- Tier mới Platinum hoạt động ngay
- Recompute cascade tự động khi tier ranges thay đổi

## Verify (psql)

```sql
-- Đếm lookup options
SELECT 'channels' as model, COUNT(*) FROM rosada_contact_channel
UNION ALL SELECT 'styles', COUNT(*) FROM rosada_style_preference
UNION ALL SELECT 'usage', COUNT(*) FROM rosada_usage_habit
UNION ALL SELECT 'purposes', COUNT(*) FROM rosada_shopping_purpose
UNION ALL SELECT 'segments', COUNT(*) FROM rosada_customer_segment
UNION ALL SELECT 'marital', COUNT(*) FROM rosada_marital_status
UNION ALL SELECT 'benefits', COUNT(*) FROM rosada_tier_benefit
UNION ALL SELECT 'stages', COUNT(*) FROM rosada_journey_stage
UNION ALL SELECT 'tiers', COUNT(*) FROM rosada_loyalty_tier;
```

## Talking points

- Toàn bộ taxonomy là **m2o config model** (`rosada.lookup.base` AbstractModel) → admin thêm option qua UI
- Privilege per tier là field scalar — sửa giá trị runtime, không restart server
- ACL: `sales_team.group_sale_manager` được CRUD; user thường read-only
- Khi sửa `min_spend`/`max_spend` của tier → recompute manual hoặc đợi trigger từ SO
