# Demo 08 — Point Expiry Cron (n+1 Year)

**Persona**: Admin/IT chứng minh điểm hết hạn đúng theo policy
**Module**: `rosada_loyalty`
**Duration**: 3'

## Mục tiêu demo

- Cron daily auto-mark txn hết hạn
- Balance tự giảm khi điểm expire
- Manual run cron để demo

## Pre-condition

- Server up
- Có txn `earn` với `expires_on < CURRENT_DATE`

Nếu chưa có (vì seed dùng năm n+1), tạo nhanh test data.

## Happy Path

### Step 1 — Setup test txn (1 lần)

Mục đích: tạo 1 txn earn HSD đã qua để demo.

```python
# /tmp/expire_demo.py
from datetime import date, timedelta
partner = env["res.partner"].search([("name", "ilike", "An Dương")], limit=1)
wallet = partner._ensure_wallet()
yesterday = date.today() - timedelta(days=1)
txn = wallet.grant(
    points=5000,
    reason="manual",
    source_ref="demo-expire",
    expires_on=yesterday,
)
print(f"Created txn id={txn.id} expires_on={txn.expires_on}")
print(f"Wallet balance before cron: {wallet.balance}")
env.cr.commit()
```

Run:
```bash
~/odoo/19/setup/odoo shell --config odoo.conf -d rosada_dev --no-http < /tmp/expire_demo.py
```

### Step 2 — Xem txn UI

1. **Rosada Customer 360 → Loyalty → Lịch sử điểm**
2. Filter `Khách hàng = An Dương`
3. Thấy txn mới: `+5000 pts`, `manual`, `expires_on = hôm qua`, `is_expired = ❌` (chưa cron)
4. Wallet balance: 28094 + 5000 = 33094

### Step 3 — Manual run cron

1. **Setting → Technical → Scheduled Actions**
2. Search "Rosada: hết hạn điểm"
3. Click → form mở, info:
   - `Model: rosada.point.txn`
   - `Code: model._cron_expire()`
   - `Interval: 1 days`
4. Click button **Run Manually**
5. Notification "Successfully run"

![Cron filter by Rosada](assets/08_cron_list.png)

### Step 4 — Verify expired

1. Quay về **Lịch sử điểm**
2. Refresh → row vừa tạo:
   - `is_expired = ✅`
   - List decoration: muted (xám)
3. Mở wallet "An Dương" → balance trở về 28094 (5000 đã bị trừ khỏi active)
4. Tab `Lịch sử giao dịch`:
   - Earn: tổng cũ + 5000
   - Expired: 5000

### Step 5 — Filter expired txns

1. Trên list, click filter **"Đã hết hạn"**
2. Chỉ hiện txn với `is_expired=True`
3. Group by **Khách hàng** → biết tổng điểm hết hạn từng khách

## Expected Outcome

| Trước cron | Sau cron |
|---|---|
| Balance: 33094 | Balance: 28094 |
| txn earn 5000 (expires hôm qua, not_expired) | Same txn marked expired |
| earned_total: 33094 + cũ | earned_total: same |
| expired_total: cũ | expired_total: +5000 |

## Verify (psql)

```sql
-- Status all txns Đã quá hạn nhưng chưa mark
SELECT COUNT(*) FROM rosada_point_txn
WHERE txn_type='earn' AND expires_on < CURRENT_DATE AND NOT is_expired;
-- → kỳ vọng = 0 sau cron run

-- Tổng điểm hết hạn theo customer
SELECT p.name, SUM(t.points) as expired
FROM rosada_point_txn t
JOIN rosada_point_wallet w ON w.id=t.wallet_id
JOIN res_partner p ON p.id=w.partner_id
WHERE t.is_expired AND t.txn_type='earn'
GROUP BY p.name ORDER BY expired DESC LIMIT 10;
```

## Talking points

- Policy "n+1 year" = HSD đến cuối năm n+1 (vd: điểm phát sinh 04/2026 → expire 31/12/2027)
- Configurable per tier qua field `point_expiry_months` (default 12)
- Cron daily, đảm bảo không có gap > 1 ngày
- Compute `is_expired` store=True → balance recompute auto
- Backfill: txn cũ HSD đã qua sẽ được mark trong lần cron đầu sau update
- Audit trail: txn không bị xoá, chỉ flip flag → traceability đầy đủ
