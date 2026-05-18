# Demo 03 — Loyalty Tier & Customer Journey

**Persona**: CRM manager phân tích khách
**Module**: `rosada_crm`
**Duration**: 6'

## Mục tiêu demo

- Auto-tier dựa trên 12 tháng spend (Gold/Diamond/Elite)
- Privilege matrix per tier (% giảm, hệ số điểm, free ship, benefit)
- Funnel hành trình 5 stage (Awareness → Advocacy)

## Happy Path

### Step 1 — Tier privilege overview

1. **Liên hệ** → **Cấu hình** → **Rosada Customer 360** → **Hạng thành viên**
2. List 3 hạng: Gold / Diamond / Elite với cột:
   - Sequence, Code, Min/Max spend (₫)
   - **Auto giảm giá %**: 0/0/15
   - **Hệ số tích điểm**: 1.0/1.5/2.0
   - **Birthday discount %**: 5/8/10
   - **Free shipping**: ❌/HN+HCM/Toàn quốc
   - **Số khách**: 13/12/27

![Tier list privileges](assets/03_tier_list.png)

### Step 2 — Drill vào Elite

1. Click row **Elite**
2. Form mở 3 tab:

#### Tab "Ưu đãi giá & điểm"
- Auto giảm 15%
- Hệ số tích điểm 2.0×
- HSD 12 tháng (n+1)
- Bonus đăng ký 500đ, profile 200đ, giới thiệu 1000đ
- Free ship: ✓ Toàn quốc

#### Tab "Sinh nhật"
- Giảm 10%
- Cap 50,000,000 ₫/năm
- Hệ số điểm sinh nhật 3.0×

#### Tab "Quyền lợi"
- Tags m2m: VIP Concierge, Priority Pre-order, Mời sự kiện, Personal Shopper, Bảo hành mở rộng, Hỗ trợ ưu tiên, Quà sinh nhật, Gói quà cao cấp (8 benefits)
- Tóm tắt text

### Step 3 — Customer trong Elite tier

1. Quay về **Liên hệ**
2. Group by **Hạng thành viên** → expand **Elite**
3. Thấy 27 khách, sort theo `Chi tiêu 12 tháng` desc
4. Top: "Nam Xuân Lê" 300M ₫, "Tú Hải Dương" 294M, ...

### Step 4 — Xem journey 1 customer

1. Click "Nam Xuân Lê"
2. Tab Customer 360 → group **Hành trình**: `Stage hiện tại = Advocacy`
3. Smart button **🛣️ Hành trình** → action mở list logs
4. Thấy 5 logs theo timeline:
   - Awareness (vd. 280 ngày trước, kênh Facebook)
   - Consideration (Zalo)
   - Purchase (SO/seed-001-3)
   - Loyalty
   - Advocacy

### Step 5 — Funnel toàn doanh nghiệp

1. **Rosada Customer 360 → Hành trình → Nhật ký hành trình**
2. List 216 logs
3. Switch sang **Pivot** view → ma trận tháng × stage
4. Switch sang **Graph** (bar) → funnel visualization:
   - Awareness 50
   - Consideration 50
   - Purchase 50
   - Loyalty 39
   - Advocacy 27
5. Group by **Kênh** → distribution kênh tiếp xúc

![Journey logs list](assets/03_journey_logs.png)

![Journey funnel chart](assets/03_journey_funnel.png)

### Step 6 — Tạo log mới live

1. Mới → Stage=Loyalty, Partner=1 customer Diamond, Channel=Zalo, Notes="Khách phản hồi tốt sau đơn S00150"
2. Save → quay lại partner → `current_journey_stage_id = Loyalty` (auto cập nhật)

## Expected Outcome

- Tier 3 hạng + privilege rõ ràng
- Mỗi khách có funnel cá nhân
- Aggregate funnel cho marketing planning

## Verify (psql)

```sql
-- Tier distribution
SELECT t.name->>'en_US' as tier, COUNT(p.id), 
  ROUND(AVG(p.total_spend_12mo)::numeric, 0) as avg_spend
FROM rosada_loyalty_tier t
LEFT JOIN res_partner p ON p.loyalty_tier_id=t.id
GROUP BY t.id, t.name, t.sequence ORDER BY t.sequence;

-- Funnel
SELECT s.name->>'en_US' as stage, COUNT(l.id) as events
FROM rosada_journey_stage s
LEFT JOIN rosada_journey_log l ON l.stage_id=s.id
GROUP BY s.id, s.name, s.sequence ORDER BY s.sequence;
```

## Talking points

- Tier auto-compute trigger trên `sale_order_ids.amount_total/state/date_order` → realtime
- Stage hiện tại = log mới nhất của partner (sort by `occurred_on desc`)
- Pivot/Graph view native Odoo, export CSV/PDF được
- 8 benefit catalog admin tự thêm/xoá (Cấu hình → Quyền lợi tier)
