# Walkthrough 04 — Tier Admin: Add new "Platinum" tier

**Audience**: Admin / CRM manager mở rộng tier matrix mà không cần dev

**Time**: 5 phút (4 bước, 4 screenshots)

**Pre-condition**:
- Server up, login admin
- Có quyền `sales_team.group_sale_manager`

---

## Step 1 — Mở Hạng thành viên list

Navigate: **Liên hệ → Cấu hình → Rosada Customer 360 → Hạng thành viên**

Hoặc URL trực tiếp: `/odoo/action-rosada_crm.loyalty_tier_action`

![Tier list 3 default tiers](assets/wt_04_step01_tier_list.png)

**Quan sát default**:

| Tier | Min spend | Max spend | Auto % | Multiplier | Partners |
|---|---:|---:|---:|---:|---:|
| Gold | 0 | 50M | 0 | 1.00 | 14 |
| Diamond | 50M | 100M | 0 | 1.50 | 12 |
| Elite | 100M | 0 (∞) | 15 | 2.00 | 27 |

> `max_spend = 0` nghĩa là tier cao nhất không giới hạn.

Click **Mới** (góc trái trên).

---

## Step 2 — Form mới với 3 tabs

Form trống ra:

![New tier form with 3 tabs](assets/wt_04_step02_new_inline.png)

**Quan sát layout**:
- Header fields: **Code, Sequence, Color, Active** (left) + **Chi tiêu tối thiểu/đa, Partner Count** (right)
- Tab **Ưu đãi giá & điểm** (đang chọn) — 4 sub-section:
  - Tự động giảm giá: Auto giảm giá %
  - Tích điểm: Hệ số tích điểm + HSD điểm (tháng)
  - Bonus điểm: signup / profile / referral
  - Vận chuyển: Free ship + zone
- Tab **Sinh nhật** (chưa click) — % giảm + cap + multiplier điểm
- Tab **Quyền lợi** — m2m benefits + perks_summary text

**Default values**:
- Hệ số tích điểm: 1.00
- HSD điểm: 12 tháng
- Auto/bonus/birthday: 0

---

## Step 3 — Fill Platinum values + Save

Fill tất cả fields theo chiến lược Platinum (>= 500M chi tiêu):

| Field | Value |
|---|---|
| Name | Platinum |
| Code | platinum |
| Sequence | 40 |
| Color | 7 |
| Min spend | 500.000.000 |
| Max spend | 0 (không giới hạn) |
| Auto giảm % | 20 |
| Hệ số điểm | 3.00 |
| HSD điểm | 12 tháng |
| Signup bonus | 1.000 pts |
| Profile bonus | 500 pts |
| Referral bonus | 2.000 pts |
| Birthday % | 15 |
| Birthday cap | 100.000.000 |
| Birthday multiplier | 5.00 |
| Free ship | ✓ |
| Free ship zone | Toàn quốc |

Click cloud icon (Save) → list view tự refresh:

![Tier list with Platinum (4 tiers, 1-4/4)](assets/wt_04_step03_platinum_form.png)

**Quan sát**:
- Row 4 mới: **Platinum** code `platinum`, 500M / 0 / 20% / 3.00 / 0 partners
- Tổng `1-4/4`

> **Quan trọng**: Khi `Platinum.min_spend = 500M`, tier compute logic sẽ check **min_spend desc** order. Nhưng `Elite.max_spend = 0` (vô hạn) sẽ vẫn capture mọi spend ≥ 100M. Cần sửa Elite max ở step tiếp.

---

## Step 4 — Update Elite max_spend + recompute

Để Platinum thực sự "ăn" partners ≥ 500M, cần đổi `Elite.max_spend` từ 0 → 500.000.000.

Click row Elite (hoặc dùng API):

```python
# Shell
elite = env.ref('rosada_crm.tier_elite')
elite.max_spend = 500_000_000
env['res.partner'].search([('customer_rank','>',0)])._compute_loyalty_tier_id()
env.cr.commit()
```

Hoặc UI: Mở Elite → field "Chi tiêu tối đa" đổi `0` → `500.000.000` → Save.

List sau update:

![Elite max=500M, Platinum 500M+](assets/wt_04_step04_elite_updated.png)

**Quan sát final**:

| Tier | Min | Max | Partners (sau recompute) |
|---|---:|---:|---:|
| Gold | 0 | 50M | 14 |
| Diamond | 50M | 100M | 12 |
| **Elite** | 100M | **500M** | 27 |
| **Platinum** | **500M** | 0 (∞) | 0 (chưa có khách >= 500M) |

> **Recompute partners**: bắt buộc sau khi đổi tier ranges, vì `_compute_loyalty_tier_id` depends `total_spend_12mo`, không depends tier.min/max. Nếu chỉ tier ranges đổi (spend giữ nguyên) → compute không tự fire. Phải gọi explicit hoặc dùng cron daily reload.

---

## Edge cases

### Tạo Platinum nhưng Elite max vẫn 0

Customer 100M-500M sẽ vẫn match **Elite** (vì min_spend desc → Platinum 500M kiểm tra trước, fail; Elite 100M check, match). OK với business — không bug.

Customer ≥ 500M sẽ match **Platinum** (Platinum 500M ≤ spend, max=0 → no upper limit → match đầu).

→ Tự động "tier nào có min_spend cao nhất mà spend ≥ min" thắng.

### Recompute không fire

Symptom: tạo tier mới nhưng partner vẫn giữ tier cũ.

Fix: shell `env['res.partner'].search([])._compute_loyalty_tier_id()` + commit.

### Form view không mở (KeyError 'color')

Đã ghi nhận, dùng:
- **List inline edit** (click vào cell text)
- **API write** qua `/web/dataset/call_kw`
- TODO fix: re-upgrade rosada_crm registry

---

## Talking points

### Cho admin
- Tạo tier mới hoàn toàn qua UI, không cần dev
- Privilege matrix có 14+ field → đủ cho hầu hết business rule
- Có **3 tab** cho gọn: pricing/birthday/perks

### Cho dev
- Tier model: `addons/rosada_crm/models/loyalty_tier.py`
- Compute logic: `_compute_loyalty_tier_id` ở `res_partner.py:90-103`
- Sort `min_spend desc` → tier cao nhất hit trước
- Khi sửa tier ranges → phải recompute manual hoặc cron

### Auto-extend cho POS

Nếu thêm Platinum, POS partner list sẽ tự hiện badge cho Platinum partners — nhưng **màu** chưa custom (vì OWL template hardcode 3 tier code). Sửa `addons/rosada_pos/static/src/overrides/components/partner_line/partner_line.xml` để add Platinum case:

```xml
t-attf-style="background-color: #{
  props.partner.loyalty_tier_id.code === 'platinum' ? '#34495e' :
  props.partner.loyalty_tier_id.code === 'elite' ? '#9b59b6' :
  (props.partner.loyalty_tier_id.code === 'diamond' ? '#3498db' : '#f39c12')
}; color: white;"
```
