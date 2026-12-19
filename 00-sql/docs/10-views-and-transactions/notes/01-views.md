# 1. View

## Mục lục

1. [View là gì](#11-view-là-gì)
2. [Tạo và dùng view](#12-tạo-và-dùng-view)
3. [View luôn mới](#13-view-luôn-mới)
4. [Sửa dữ liệu qua view](#14-sửa-dữ-liệu-qua-view)
5. [Phụ thuộc giữa view và bảng](#15-phụ-thuộc-giữa-view-và-bảng)
6. [View và hiệu năng](#16-view-và-hiệu-năng)
7. [Khi nào dùng view](#17-khi-nào-dùng-view)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 View là gì

**View** là một câu `SELECT` được đặt tên và lưu trong cơ sở dữ liệu. Dùng view giống dùng bảng: `SELECT` từ nó, nối nó với bảng khác. Nhưng view **không lưu dữ liệu**, mỗi lần truy vấn view, hệ quản trị chạy lại câu `SELECT` bên trong.

Có thể hình dung view là CTE ở phần 07 được lưu lại để mọi câu truy vấn và mọi người đều dùng chung.

---

## 1.2 Tạo và dùng view

Tổng tiền mỗi đơn được tính ở rất nhiều câu truy vấn từ phần 05. Đặt nó vào view một lần. Kết quả thật:

```text
> CREATE VIEW v_order_total AS SELECT o.id, o.customer_id, o.status, SUM(oi.quantity * oi.unit_price) AS total FROM orders o JOIN order_item oi ON oi.order_id = o.id GROUP BY o.id, o.customer_id, o.status
ok
> SELECT * FROM v_order_total ORDER BY id
ID  | CUSTOMER_ID | STATUS    | TOTAL
----+-------------+-----------+-----------
101 | 1           | PAID      | 810000.00
102 | 1           | SHIPPED   | 3200000.00
103 | 2           | PAID      | 620000.00
104 | 3           | CANCELLED | 750000.00
105 | 4           | PAID      | 4180000.00
106 | 1           | NEW       | 525000.00
(6 rows)
```

Câu truy vấn doanh thu theo khách giờ ngắn và dễ đọc:

```text
> SELECT c.name, SUM(v.total) AS revenue FROM customer c JOIN v_order_total v ON v.customer_id = c.id WHERE v.status <> 'CANCELLED' GROUP BY c.name ORDER BY revenue DESC
NAME | REVENUE
-----+-----------
An   | 4535000.00
Dũng | 4180000.00
Bình | 620000.00
(3 rows)
```

Các lệnh quản lý view:

| Lệnh | Tác dụng |
|---|---|
| `CREATE VIEW v AS SELECT ...` | Tạo view |
| `CREATE OR REPLACE VIEW v AS ...` | Tạo hoặc thay định nghĩa |
| `DROP VIEW v` | Xóa view, dữ liệu trong bảng không bị ảnh hưởng |

Quy ước đặt tên thường gặp là tiền tố `v_` để phân biệt view với bảng.

---

## 1.3 View luôn mới

Vì view chạy lại câu `SELECT` mỗi lần, nó luôn phản ánh dữ liệu hiện tại. Đổi số lượng một dòng trong đơn 101 rồi đọc lại view. Kết quả thật:

```text
> UPDATE order_item SET quantity = 3 WHERE order_id = 101 AND product_id = 2
rows affected: 1
> SELECT * FROM v_order_total WHERE id = 101
ID  | CUSTOMER_ID | STATUS | TOTAL
----+-------------+--------+----------
101 | 1           | PAID   | 990000.00
(1 row)
```

Tổng tăng từ 810 nghìn lên 990 nghìn, không cần làm gì với view.

**Materialized view** thì khác: kết quả được lưu lại như một bảng và phải làm mới bằng lệnh riêng. PostgreSQL có `CREATE MATERIALIZED VIEW` và `REFRESH MATERIALIZED VIEW`. MySQL và H2 không có, thường thay bằng một bảng tổng hợp được cập nhật định kỳ. Materialized view đọc nhanh nhưng có thể cũ.

---

## 1.4 Sửa dữ liệu qua view

Chuẩn SQL cho phép sửa dữ liệu qua view **đơn giản**: một bảng, không gộp nhóm, không `DISTINCT`. PostgreSQL và MySQL hỗ trợ việc này. H2 2.4.240 thì không, kể cả view đơn giản. Kết quả thật:

```text
> UPDATE v_order_total SET status = 'PAID' WHERE id = 106
ERROR HYC00: Feature not supported: "TableView.removeRow"
> CREATE VIEW v_active_product AS SELECT id, name, price, stock FROM product WHERE stock > 0
ok
> UPDATE v_active_product SET price = 460000 WHERE id = 1
ERROR HYC00: Feature not supported: "TableView.removeRow"
> INSERT INTO v_active_product (id, name, price, stock) VALUES (7, 'Loa', 300000, 0)
ERROR HYC00: Feature not supported: "TableView.addRow"
```

View `v_order_total` có `GROUP BY`, trên hệ nào cũng không sửa được: một dòng của view ứng với nhiều dòng của bảng, hệ quản trị không biết phải sửa dòng nào.

Câu `INSERT` cuối chèn một sản phẩm có `stock = 0` qua view chỉ chứa sản phẩm còn hàng. Trên hệ cho phép sửa qua view, dòng đó sẽ vào bảng rồi "biến mất" khỏi view. Chuẩn SQL có mệnh đề `WITH CHECK OPTION` khi tạo view để chặn điều này: mọi dòng chèn hoặc sửa qua view phải thỏa `WHERE` của view. PostgreSQL và MySQL hỗ trợ mệnh đề này. H2 2.4.240 báo lỗi cú pháp `42000` vì không sửa được dữ liệu qua view ngay từ đầu.

Thực tế, ứng dụng backend gần như luôn ghi thẳng vào bảng. View chủ yếu dùng để **đọc**.

---

## 1.5 Phụ thuộc giữa view và bảng

View phụ thuộc vào bảng nó đọc. Kết quả thật:

```text
> DROP TABLE order_item
ERROR 90107: Cannot drop "ORDER_ITEM" because "V_ORDER_TOTAL" depends on it
> ALTER TABLE product ADD COLUMN note VARCHAR(50)
ok
> SELECT * FROM v_active_product WHERE id = 1
ID | NAME     | PRICE     | STOCK
---+----------+-----------+------
1  | Bàn phím | 450000.00 | 30
(1 row)
```

- Không xóa được bảng khi còn view dùng nó. Phải xóa view trước, hoặc dùng `DROP TABLE ... CASCADE` để xóa luôn view, một lệnh nguy hiểm.
- Thêm cột vào bảng không làm view đổi: view vẫn chỉ có bốn cột đã liệt kê.

Kể cả view viết `SELECT *`, danh sách cột được **chốt lúc tạo view**. Kết quả thật:

```text
> CREATE VIEW v_star AS SELECT * FROM t
ok
> ALTER TABLE t ADD COLUMN c INT
ok
> SELECT * FROM v_star
A | B
--+--
1 | 2
(1 row)
```

Cột `c` mới không xuất hiện. PostgreSQL và MySQL cũng mở rộng `*` thành danh sách cột lúc tạo view. Người đọc định nghĩa `SELECT *` dễ tưởng view luôn có mọi cột, nên hãy liệt kê cột rõ ràng.

---

## 1.6 View và hiệu năng

View không làm truy vấn nhanh hơn, nó chỉ là câu `SELECT` được đặt tên. Hệ quản trị thường **gộp** điều kiện bên ngoài vào trong view. Kết quả thật, rút gọn:

```text
> EXPLAIN SELECT * FROM v_active_product WHERE id = 1
FROM "PUBLIC"."V_ACTIVE_PRODUCT"
    /* SELECT ... FROM PUBLIC.PRODUCT
        /* PUBLIC.PRIMARY_KEY_18: ID IS NOT DISTINCT FROM ?1 */
    WHERE (STOCK > 0)
     */
WHERE "ID" = 1
```

Điều kiện `id = 1` bên ngoài được đẩy vào trong, nên vẫn dùng chỉ mục khóa chính. Với view phức tạp có gộp nhóm hay hàm cửa sổ, việc đẩy điều kiện không phải lúc nào cũng làm được. Khi view chậm, `EXPLAIN` câu truy vấn trên view như với câu bình thường.

Một bẫy hay gặp là **view chồng view**: view A dùng view B, B dùng C. Mỗi tầng trông đơn giản nhưng câu cuối cùng có thể nối cùng một bảng nhiều lần.

---

## 1.7 Khi nào dùng view

| Dùng view | Tránh |
|---|---|
| Tên gọi chung cho phép tính lặp lại: tổng tiền đơn, doanh thu | Chồng nhiều tầng view |
| Giấu cột nhạy cảm: view không có cột mật khẩu, cấp quyền trên view | Dùng view để ghi dữ liệu |
| Ổn định giao diện cho công cụ báo cáo khi bảng đổi cấu trúc | Hy vọng view làm truy vấn nhanh hơn |

Với cấp quyền: `GRANT SELECT ON v_customer_public TO report_user` cho phép người dùng báo cáo đọc view mà không đọc được bảng gốc.

---

## 1.8 Câu hỏi ôn tập

1. View có lưu dữ liệu không? Khác gì materialized view?
2. Sửa dữ liệu bảng gốc thì view có thấy ngay không? Vì sao?
3. Vì sao view có `GROUP BY` không sửa được dữ liệu qua nó?
4. `WITH CHECK OPTION` dùng để làm gì?
5. Vì sao nên liệt kê cột rõ ràng thay vì `SELECT *` trong view?
6. View có làm truy vấn nhanh hơn không? Nêu hai trường hợp nên dùng view.
