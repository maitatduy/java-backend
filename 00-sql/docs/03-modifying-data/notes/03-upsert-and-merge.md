# 3. Upsert và MERGE

## Mục lục

1. [Bài toán upsert](#31-bài-toán-upsert)
2. [Vì sao không kiểm tra rồi mới ghi](#32-vì-sao-không-kiểm-tra-rồi-mới-ghi)
3. [MERGE chuẩn SQL](#33-merge-chuẩn-sql)
4. [MERGE có xóa](#34-merge-có-xóa)
5. [Dòng nguồn trùng khóa](#35-dòng-nguồn-trùng-khóa)
6. [MERGE KEY của H2](#36-merge-key-của-h2)
7. [Cú pháp riêng của PostgreSQL và MySQL](#37-cú-pháp-riêng-của-postgresql-và-mysql)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Bài toán upsert

Kho nhận một lô hàng giao tới. Với mỗi mã hàng:

- Đã có trong kho: cộng thêm số lượng.
- Chưa có: thêm dòng mới.

"Sửa nếu có, thêm nếu chưa" gọi là **upsert**, ghép từ update và insert. Dữ liệu ban đầu:

```text
inventory: A1 qty 10, B2 qty 5
delivery:  A1 qty 7,  C3 qty 20
```

---

## 3.2 Vì sao không kiểm tra rồi mới ghi

Cách nghĩ đầu tiên trong Java:

```text
1. SELECT ... WHERE sku = 'C3'
2. Nếu không có: INSERT, nếu có: UPDATE
```

Hai request cùng giao mã `C3` chạy song song: cả hai đều thấy "chưa có" ở bước 1, cả hai cùng `INSERT` ở bước 2, một request lỗi trùng khóa. Đây là lỗi **kiểm tra rồi hành động**, check then act. Một câu lệnh upsert duy nhất để hệ quản trị xử lý nguyên tử, tránh được khoảng hở giữa hai bước.

---

## 3.3 MERGE chuẩn SQL

```sql
MERGE INTO inventory i
USING delivery d ON i.sku = d.sku
WHEN MATCHED THEN
  UPDATE SET qty = i.qty + d.qty, updated_on = DATE '2024-06-02'
WHEN NOT MATCHED THEN
  INSERT (sku, qty, updated_on) VALUES (d.sku, d.qty, DATE '2024-06-02');
```

Kết quả thật:

```text
rows affected: 2
> SELECT * FROM inventory ORDER BY sku
SKU | QTY | UPDATED_ON
----+-----+-----------
A1  | 17  | 2024-06-02
B2  | 5   | 2024-06-01
C3  | 20  | 2024-06-02
(3 rows)
```

| Phần | Vai trò |
|---|---|
| `MERGE INTO inventory i` | Bảng đích, bảng bị sửa |
| `USING delivery d` | Nguồn: bảng, truy vấn con, hoặc danh sách `VALUES` |
| `ON i.sku = d.sku` | Cách ghép dòng nguồn với dòng đích |
| `WHEN MATCHED` | Dòng nguồn có dòng đích tương ứng |
| `WHEN NOT MATCHED` | Dòng nguồn không có dòng đích |

`B2` không có trong nguồn nên không bị đụng tới. `MERGE` có trên H2, PostgreSQL bản 15 trở lên, Oracle, SQL Server. MySQL không có `MERGE`.

---

## 3.4 MERGE có xóa

Nguồn có thể là danh sách `VALUES` viết ngay trong câu lệnh. `WHEN MATCHED` có thể kèm thêm điều kiện, và hành động có thể là `DELETE`. Xóa mã hàng khi số lượng mới bằng 0:

```sql
MERGE INTO inventory i
USING (VALUES ('B2', 0)) AS s(sku, qty) ON i.sku = s.sku
WHEN MATCHED AND s.qty = 0 THEN DELETE
WHEN MATCHED THEN UPDATE SET qty = s.qty;
```

Kết quả thật: `rows affected: 1`, bảng còn `A1` và `C3`. Các nhánh `WHEN` được xét theo thứ tự, dòng khớp nhánh nào trước thì theo nhánh đó.

---

## 3.5 Dòng nguồn trùng khóa

Bảng `delivery` có thêm dòng `A1 qty 3`, tức hai dòng nguồn cùng khớp một dòng đích. Kết quả thật:

```text
> MERGE INTO inventory i USING delivery d ON i.sku = d.sku WHEN MATCHED THEN UPDATE SET qty = i.qty + d.qty
ERROR 23505: Unique index or primary key violation: "Merge using ON column expression, duplicate _ROWID_ target record already processed:_ROWID_=1:in:PUBLIC.INVENTORY"
```

Chuẩn SQL không cho một dòng đích bị sửa hai lần trong một câu `MERGE`, vì kết quả sẽ phụ thuộc thứ tự xử lý. Cách sửa: gộp nguồn trước, mỗi khóa một dòng:

```sql
MERGE INTO inventory i
USING (SELECT sku, SUM(qty) AS qty FROM delivery GROUP BY sku) d ON i.sku = d.sku
WHEN MATCHED THEN UPDATE SET qty = i.qty + d.qty
WHEN NOT MATCHED THEN INSERT (sku, qty) VALUES (d.sku, d.qty);
```

Kết quả thật với kho có `A1 qty 10`, nguồn có hai dòng `A1` số lượng 7 và 3 cùng một dòng `D4` mới:

```text
> SELECT sku, qty FROM inventory ORDER BY sku
SKU | QTY
----+----
A1  | 20
C3  | 20
D4  | 2
(3 rows)
```

`GROUP BY` học ở phần 05.

---

## 3.6 MERGE KEY của H2

H2 có thêm cú pháp gọn, không chuẩn: thay thế cả dòng theo khóa:

```sql
MERGE INTO inventory KEY (sku) VALUES ('A1', 1, DATE '2024-06-03');
```

Kết quả thật:

```text
> SELECT * FROM inventory WHERE sku = 'A1'
SKU | QTY | UPDATED_ON
----+-----+-----------
A1  | 1   | 2024-06-03
(1 row)
```

Số lượng **bị ghi đè** thành 1, không cộng dồn. Cú pháp này chỉ chạy trên H2, đừng dùng trong code phải chạy trên hệ khác.

---

## 3.7 Cú pháp riêng của PostgreSQL và MySQL

PostgreSQL dùng `ON CONFLICT`:

```sql
INSERT INTO inventory VALUES ('A1', 7)
ON CONFLICT (sku) DO UPDATE SET qty = inventory.qty + EXCLUDED.qty;

INSERT INTO inventory VALUES ('A1', 7)
ON CONFLICT DO NOTHING;
```

`EXCLUDED` là dòng vừa định thêm. H2 ở chế độ `MODE=PostgreSQL` chỉ hỗ trợ một phần. Kết quả thật:

```text
> INSERT INTO inventory VALUES ('A1', 7) ON CONFLICT (sku) DO UPDATE SET qty = inventory.qty + EXCLUDED.qty
ERROR 42000: Syntax error in SQL statement "INSERT INTO inventory VALUES ('A1', 7) [*]ON CONFLICT (sku) DO UPDATE SET qty = inventory.qty + EXCLUDED.qty"
> INSERT INTO inventory VALUES ('A1', 7) ON CONFLICT DO NOTHING
rows affected: 0
```

MySQL dùng `ON DUPLICATE KEY UPDATE`. H2 ở chế độ `MODE=MySQL` chạy được. Kết quả thật:

```text
> INSERT INTO inventory VALUES ('A1', 7) ON DUPLICATE KEY UPDATE qty = qty + VALUES(qty)
rows affected: 2
> SELECT * FROM inventory
SKU | QTY
----+----
A1  | 17
(1 row)
```

`rows affected: 2` theo quy ước của MySQL nghĩa là dòng cũ đã được sửa, `1` là dòng mới được thêm.

| Hệ | Upsert |
|---|---|
| Chuẩn SQL, H2, PostgreSQL 15+, Oracle, SQL Server | `MERGE INTO ... USING ... ON ...` |
| PostgreSQL | `INSERT ... ON CONFLICT ... DO UPDATE` hoặc `DO NOTHING` |
| MySQL | `INSERT ... ON DUPLICATE KEY UPDATE` |

Đây là ví dụ rõ nhất cho thấy chế độ tương thích của H2 không thay được hệ thật: test upsert trên chính hệ bạn dùng.

---

## 3.8 Câu hỏi ôn tập

1. Upsert là gì? Cho một ví dụ nghiệp vụ.
2. Vì sao "`SELECT` kiểm tra rồi `INSERT` hoặc `UPDATE`" có thể lỗi khi chạy đồng thời?
3. Giải thích các phần `INTO`, `USING`, `ON`, `WHEN MATCHED`, `WHEN NOT MATCHED`.
4. Vì sao `MERGE` báo lỗi khi hai dòng nguồn cùng khớp một dòng đích? Sửa thế nào?
5. `MERGE INTO t KEY (k) VALUES (...)` của H2 cộng dồn hay ghi đè?
6. Viết upsert cho PostgreSQL và cho MySQL.
