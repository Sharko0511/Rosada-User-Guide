# Walkthrough 05 — Cron Expire: Run point expiration manually

**Audience**: Admin/IT debug điểm hết hạn + dev kiểm chứng cron logic

**Time**: 4 phút (5 bước, 5 screenshots)

**Pre-condition**:
- Server up, login admin
- Wallet có ít nhất 1 txn `earn` với `expires_on` quá khứ → để demo cron flip flag

---

## Step 1 — Tìm cron Rosada

Navigate: **Cài đặt → Kỹ thuật → Tác vụ đã lên lịch**

URL trực tiếp: `/odoo/crons` (hoặc action-base.ir_cron_act).

Search box gõ "Rosada" + Enter:

![Cron list filtered by Rosada](assets/wt_05_step01_cron_filtered.png)

**Quan sát**:
- 1-1/1 → chỉ 1 cron khớp
- Tên: **Rosada: hết hạn điểm**
- Mô hình: **Rosada Point Transaction**
- Ngày thực hiện tiếp theo: 16:07 4 thg 5
- Interval: 1 / Ngày
- Active: ✓

Click row.

---

## Step 2 — Mở cron form

![Cron form detail](assets/wt_05_step02_cron_form.png)

**Quan sát**:
- Tên: Rosada: hết hạn điểm
- Mô hình: Rosada Point Transaction
- Người lập kế hoạch: OdooBot (system user)
- Thực thi Mỗi: 1 Ngày (interval daily)
- Đang hoạt động: ✓ (toggle bật)
- Mức độ ưu tiên: 5 (default)
- Tab **Mã**: 1 dòng `model._cron_expire()`
- Top button: **Chạy thủ công** (purple)

> **Code logic** (xem `addons/rosada_loyalty/models/point_txn.py:50-58`):
> ```python
> @api.model
> def _cron_expire(self):
>     today = fields.Date.context_today(self)
>     due = self.search([
>         ("txn_type", "=", "earn"),
>         ("is_expired", "=", False),
>         ("expires_on", "<", today),
>     ])
>     due._compute_is_expired()
>     return len(due)
> ```
> Idempotent: filter `is_expired = False` → chạy lần 2 không double.

---

## Step 3 — Setup test txn (demo only)

Tạo 1 txn earn với `expires_on` quá khứ để cron có gì để flip:

```python
# Shell hoặc API call_kw
env["rosada.point.txn"].sudo().create({
    "wallet_id": 53,  # An Dương wallet
    "txn_type": "earn",
    "points": 5000,
    "reason": "manual",
    "source_ref": "demo-walkthrough-05",
    "expires_on": "2025-12-31",  # đã quá!
    "notes": "Test expired txn for cron demo",
})
env.cr.commit()
```

> Trong production, txn earn HSD đã qua hôm qua sẽ tự xuất hiện. Đây chỉ là setup cho demo.

**Trước khi chạy cron** — txn vừa tạo:
- `txn_type = earn`
- `expires_on = 2025-12-31` (quá rồi)
- `is_expired = ?` (compute store, hiện tại là `False`)

---

## Step 4 — Click "Chạy thủ công"

Click button **Chạy thủ công** trên header cron form:

![Cron executed (no error notification)](assets/wt_05_step04_cron_executed.png)

**Backend hoạt động**:
1. Cron call `model._cron_expire()`
2. Search `txn_type=earn, is_expired=False, expires_on < today`
3. Match: 1 txn (id=258)
4. Call `due._compute_is_expired()` → re-evaluate compute
5. `is_expired` flip từ `False` → `True` (expires_on=2025-12-31 < today=2026-05-04)
6. Wallet.balance recompute cascade vì depends `txn_ids.is_expired`

> Cron silent — không có notification nếu chạy OK. Chỉ error mới popup.

---

## Step 5 — Verify ledger update

Mở wallet An Dương: `/odoo/rosada.point.wallet/53`

![Wallet ledger với expired row](assets/wt_05_step05_wallet_with_expired.png)

**Quan sát thay đổi**:
- Header (compute store cập nhật):
  - Balance: **30.964** (giữ nguyên — expired không tính vào active)
  - Earned Total: **37.964** (was 32.964 → +5.000 manual)
  - Redeemed Total: 2.000 (giữ nguyên)
  - **Expired Total: 5.000** (was 0 → +5.000)
- Top row (mới, RED + muted decoration):
  - `13:05 4 thg 5 | An Dương | Cộng điểm | Thủ công | 5.000 | demo-walkthrough-05 | 31 thg 12, 2025 | Is Expired ✓`
- HSD column hiển thị `31 thg 12, 2025` (text màu đỏ)
- **Is Expired** column: checkbox ✓

> List view decoration:
> - **green** = `txn_type=earn` AND not expired
> - **red** = `txn_type=redeem` OR `is_expired`
> - **muted** = `is_expired` (alpha lower)

**Math validation**:
| Field | Computation |
|---|---|
| earn_active | sum earn (not expired) = 32.964 |
| earn_expired | sum earn (expired) = 5.000 |
| redeem | sum redeem = 2.000 |
| adjust | sum adjust = 0 |
| **Earned Total** | earn_active + earn_expired = **37.964** |
| **Expired Total** | earn_expired = **5.000** |
| **Redeemed Total** | redeem = **2.000** |
| **Balance** | earn_active + adjust - redeem = 32.964 + 0 - 2.000 = **30.964** |

---

## Tổng kết flow

```
Cron schedule: daily 16:07
  └─► model._cron_expire()
      └─► search earn txns where expires_on < today AND not is_expired
          └─► _compute_is_expired() flip flag
              └─► trigger wallet.balance recompute
                  └─► trigger partner.point_balance recompute
                      └─► UI refresh
```

---

## Talking points

### Cho admin/IT
- Cron daily auto, không cần thao tác hàng ngày
- "Chạy thủ công" button cho phép trigger ngay (vd cuối năm)
- Audit trail: txn không bị xoá, chỉ flip flag — traceability đầy đủ
- Có thể disable cron tạm (toggle Đang hoạt động) nếu cần đông cứng

### Cho dev
- `is_expired` là store=True compute từ `(expires_on, txn_type)`
- Manually call `_compute_is_expired()` re-evaluate flag — Odoo trigger cascade
- Cron action `model._cron_expire()` chạy 1 dòng code → simple, easy to test
- Idempotent: filter `is_expired=False` → multiple runs cùng kết quả

### Common debug tasks

#### A. Tại sao balance sai?

```sql
SELECT 
  SUM(CASE WHEN txn_type='earn' AND NOT is_expired THEN points ELSE 0 END) as earn_active,
  SUM(CASE WHEN txn_type='earn' AND is_expired THEN points ELSE 0 END) as earn_expired,
  SUM(CASE WHEN txn_type='redeem' THEN points ELSE 0 END) as redeemed,
  SUM(CASE WHEN txn_type='adjust' THEN points ELSE 0 END) as adjusted
FROM rosada_point_txn t
JOIN rosada_point_wallet w ON w.id=t.wallet_id
WHERE w.partner_id = <id>;
```

Compare with wallet.balance — nếu khác → cache stale → recompute:
```python
env['rosada.point.wallet'].search([])._compute_balance()
env.cr.commit()
```

#### B. Cron không chạy auto (production)

Check:
```sql
SELECT name, active, nextcall, lastcall FROM ir_cron WHERE name LIKE 'Rosada%';
```

- Nếu `active=false` → toggle UI
- Nếu `nextcall` cũ → chạy thủ công 1 lần để bump
- Check Odoo log: `grep "_cron_expire" /tmp/odoo.log`

#### C. Thấy txn expires_on tương lai nhưng is_expired=True

Bug? Không, có thể là:
- User write thủ công is_expired (admin)
- Compute trigger lỗi → phải `_compute_is_expired()` lại

```python
env['rosada.point.txn'].search([])._compute_is_expired()
```

---

## Edge cases

| Tình huống | Behavior |
|---|---|
| Chạy cron 2 lần liên tiếp | Lần 2 không match (is_expired=True đã set) → 0 txns processed |
| Restore txn (write expires_on tương lai) | Recompute trigger → is_expired flip về False → balance auto cộng lại |
| Delete expired txn | Cascade trigger wallet recompute → balance + earned_total + expired_total update |
| Server timezone khác | `fields.Date.context_today(self)` dùng user TZ → consistent |
| Customer có 1000 txns | Cron vẫn nhanh — search có index trên `expires_on` |
