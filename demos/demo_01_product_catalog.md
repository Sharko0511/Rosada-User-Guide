# Demo 01 — Product Catalog (Bohemia/Waterford)

**Persona**: Sales staff cửa hàng tra cứu sản phẩm
**Module**: `rosada_product`
**Duration**: 5'
**Pre-condition**: Server up, login admin, 196 SP đã import từ `_ref/danh_sach_san_pham_20.04.2026.xlsx`

## Mục tiêu demo

- Brand → SP → multi-warehouse stock → multi-pricelist
- Hình ảnh từ Sapo CDN đã được fetch về filestore
- Bảo hành policy hiển thị đúng từng SP

![Home Apps](assets/00_home.png)

## Happy Path

### Step 1 — Vào catalog

1. Click app **Hàng tồn kho** (hoặc **Inventory**)
2. Menu **Sản phẩm** → **Sản phẩm**
3. Thấy list 196 SP với cột: ảnh thumbnail, Tên, SKU, Brand, Giá

### Step 2 — Filter theo brand

1. Bên trái sidebar **Brand** → click "Bohemia Crystal"
2. Kết quả ~120 SP filter
3. Switch sang Kanban view → thấy ảnh chính của từng SP rõ nét (đã fetch về filestore)

![Products Kanban](assets/01_products_kanban.png)

### Step 3 — Mở 1 SP chi tiết

1. Click vào SP "Bình rượu pha lê Waterford Lismore" (SKU `B/1058297/360`)
2. Form mở:
   - Tab **General**: brand=Waterford, type=Hàng hoá, list_price=12,363,000 ₫, ảnh chính
   - Tab **Inventory**: warranty_applied=True, warranty_policy hiển thị nội dung
   - Tab **Sales**: pricelist rules nếu có

![Product Form Waterford](assets/01_product_form.png)

### Step 4 — Multi-warehouse stock

1. Trên SP form, click smart button **Tồn kho** (Stock)
2. Thấy quants ở 2 warehouse:
   - **LC_CN1** (CN1) — kho miền Bắc
   - **LC_CN2** (CN2) — kho miền Nam
3. Tổng tồn = LC_CN1 + LC_CN2

### Step 5 — Multi-pricelist

1. **Bán hàng** → **Cấu hình** → **Bảng giá**
2. Thấy 3 pricelist VND:
   - **Giá bán lẻ** (`pricelist_retail`)
   - **Giá bán buôn** (`pricelist_wholesale`)
   - **Giá niêm yết** (`pricelist_list`)
3. Mở 1 pricelist → thấy rules áp dụng

## Expected Outcome

- 196 SP hiện đầy đủ với ảnh
- Brand filter trả về đúng nhóm
- Mỗi SP có quant ở 2 warehouse
- 3 pricelist VND sẵn sàng cho POS/Sale

## Verify (psql)

```sql
-- Tổng SP
SELECT COUNT(*) FROM product_template WHERE active;
-- Brand distribution
SELECT b.name->>'en_US' as brand, COUNT(t.id) FROM product_brand b
  LEFT JOIN product_template t ON t.brand_id=b.id GROUP BY b.id, b.name;
-- Filestore size
SELECT pg_size_pretty(SUM(LENGTH(datas))) FROM ir_attachment WHERE res_model='product.template';
-- Pricelist count
SELECT COUNT(*) FROM product_pricelist;
```

## Talking points

- Import wizard: `Inventory > Products > Import Rosada Catalog` → upload xlsx, có option fetch ảnh + tạo stock + load pricelist
- Concurrent fetch (10 thread) → 196 ảnh trong < 60s
- Filestore dedupe theo SHA1 → ảnh trùng chỉ lưu 1 lần
