# Demo 04 — KPI Dashboard

**Persona**: C-level/Marketing manager xem big picture
**Module**: `rosada_crm`
**Duration**: 4'

## Mục tiêu demo

- Pivot KPI tier × segment với measure spend
- Graph distribution by tier
- Drill-down từ KPI vào partner list

## Happy Path

### Step 1 — Mở KPI Dashboard

1. Top menu **Rosada Customer 360** → **KPI Dashboard** → **KPI khách hàng**
2. Default view = **Pivot**:
   - Rows: Hạng thành viên (Gold / Diamond / Elite / Total)
   - Cols: Phân khúc khách hàng (Lead / Customer / Loyalty / Total)
   - Measure: **Chi tiêu 12 tháng** (sum)

![KPI Pivot tier × segment](assets/04_kpi_pivot.png)

### Step 2 — Đọc bảng pivot

| | Lead | Customer | Loyalty | **Total** |
|---|---:|---:|---:|---:|
| Gold | — | 383M | — | **383M** |
| Diamond | — | 865M | — | **865M** |
| Elite | — | 4.5B | — | **4.5B** |
| **Total** | — | **5.7B** | — | **5.7B** |

(Số phụ thuộc seed; chỉ Customer segment có data vì chưa phân Lead/Loyalty)

### Step 3 — Drill-down

1. Click vào ô **Elite × Customer** → mở list 27 partners
2. Click 1 partner → form Customer 360 đầy đủ

### Step 4 — Switch Graph

1. Trên KPI dashboard → click icon **Graph**
2. Bar chart: cột x = Hạng tier, cột y = sum spend
3. Toggle giữa Bar / Line / Pie
4. Switch measure → **Số bản ghi** (count) thay vì spend

![KPI Graph by tier](assets/04_kpi_graph.png)

### Step 5 — Custom group

1. Click search → group by **Phong cách yêu thích**
2. Pivot tự re-render: rows = Classic/Modern/Art Deco/...
3. Insight: phong cách nào dominant trong Elite tier

### Step 6 — Export

1. Trên pivot → menu Action → **Insert in spreadsheet** (Odoo Documents Spreadsheet) HOẶC export Excel
2. File `KPI khach hang.xlsx` download

## Expected Outcome

- 1 view duy nhất tóm tắt:
  - Tier distribution
  - Segment breakdown
  - Total revenue 12mo
- Drill-down 1 click ra partner

## Verify (psql)

```sql
-- Match pivot total
SELECT
  t.name->>'en_US' as tier,
  s.name->>'en_US' as segment,
  COUNT(p.id) as partners,
  ROUND(SUM(p.total_spend_12mo)::numeric, 0) as spend_vnd
FROM res_partner p
LEFT JOIN rosada_loyalty_tier t ON t.id=p.loyalty_tier_id
LEFT JOIN rosada_customer_segment s ON s.id=p.customer_segment_id
WHERE p.customer_rank > 0
GROUP BY t.name, s.name, t.sequence, s.sequence
ORDER BY t.sequence, s.sequence;
```

## Talking points

- Pivot/Graph là native Odoo → free, không cần BI tool ngoài
- Measure cộng dồn: count, sum spend, avg spend, sum loyalty_score
- Spreadsheet export → live link, refresh được
- Mở rộng: thêm field `loyalty_score`, `point_balance` vào measure
