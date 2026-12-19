# 2. Xóa mềm và lưu vết

## Mục lục

1. [Xóa mềm là gì](#21-xóa-mềm-là-gì)
2. [Mọi truy vấn phải nhớ lọc](#22-mọi-truy-vấn-phải-nhớ-lọc)
3. [Xung đột với UNIQUE](#23-xung-đột-với-unique)
4. [Bảng con không tự xóa theo](#24-bảng-con-không-tự-xóa-theo)
5. [Cột thời điểm tạo và sửa](#25-cột-thời-điểm-tạo-và-sửa)
6. [Bảng lịch sử](#26-bảng-lịch-sử)
7. [Khi nào dùng cách nào](#27-khi-nào-dùng-cách-nào)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Xóa mềm là gì

**Xóa mềm**, soft delete, không xóa dòng mà đánh dấu nó đã xóa:

```sql
ALTER TABLE app_user ADD COLUMN deleted_at TIMESTAMP;   -- NULL: còn hoạt động
UPDATE app_user SET deleted_at = CURRENT_TIMESTAMP WHERE id = 1;   -- thay cho DELETE
```

Dùng thời điểm `deleted_at` tốt hơn cờ `is_deleted` vì biết luôn **khi nào** xóa.

Lý do dùng: khôi phục khi xóa nhầm, giữ dữ liệu cho kế toán hoặc pháp lý, giữ toàn vẹn của các bảng khác đang trỏ tới. Ví dụ đơn hàng cũ vẫn trỏ tới khách đã "xóa" tài khoản.

Cái giá được trình bày ở ba mục tiếp theo.

---

## 2.2 Mọi truy vấn phải nhớ lọc

Kết quả thật sau khi xóa mềm An:

```text
> SELECT id, email FROM app_user ORDER BY id
ID | EMAIL
---+-----------------
1  | an@example.com
2  | binh@example.com
(2 rows)
> SELECT id, email FROM app_user WHERE deleted_at IS NULL ORDER BY id
ID | EMAIL
---+-----------------
2  | binh@example.com
(1 row)
```

Câu đầu quên điều kiện, An vẫn xuất hiện. **Mọi** truy vấn, mọi phép nối, mọi báo cáo đều phải thêm `deleted_at IS NULL`. Quên một chỗ là lộ dữ liệu đã xóa.

Giảm rủi ro bằng view như phần 10. Kết quả thật:

```text
> CREATE VIEW v_active_user AS SELECT id, email, name FROM app_user WHERE deleted_at IS NULL
ok
> SELECT * FROM v_active_user
ID | EMAIL          | NAME
---+----------------+----------
5  | an@example.com | An lần ba
(1 row)
```

Trong Hibernate, `@SQLRestriction("deleted_at IS NULL")` trên entity tự thêm điều kiện vào mọi truy vấn của entity đó. Nếu bảng có nhiều dòng đã xóa mềm, chỉ mục cũng nên chứa `deleted_at`.

---

## 2.3 Xung đột với UNIQUE

An xóa tài khoản rồi đăng ký lại cùng email. Kết quả thật:

```text
> INSERT INTO app_user VALUES (3, 'an@example.com', 'An mới', NULL)
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_76 INDEX PUBLIC.CONSTRAINT_INDEX_7 ON PUBLIC.APP_USER(EMAIL NULLS FIRST) VALUES ( /* 1 */ 'an@example.com' )"
```

Dòng đã xóa mềm vẫn giữ email. Cách sửa "hiển nhiên" là `UNIQUE (email, deleted_at)`. Kết quả thật:

```text
> INSERT INTO app_user VALUES (1, 'an@example.com', 'An', TIMESTAMP '2024-07-01 10:00:00')
rows affected: 1
> INSERT INTO app_user VALUES (3, 'an@example.com', 'An mới', NULL)
rows affected: 1
> INSERT INTO app_user VALUES (4, 'an@example.com', 'An trùng', NULL)
rows affected: 1
```

Hai tài khoản **đang hoạt động** cùng email lọt vào. Vì `NULL` không bằng `NULL`, như phần 02 đã thấy, hai cặp `('an@example.com', NULL)` được coi là khác nhau. Ràng buộc mất tác dụng đúng ở chỗ cần nó.

Cách đúng: chỉ ràng buộc các dòng **đang hoạt động**.

| Hệ | Cách làm |
|---|---|
| PostgreSQL | Chỉ mục một phần: `CREATE UNIQUE INDEX ... ON app_user (email) WHERE deleted_at IS NULL` |
| MySQL 8, H2 | Cột tính toán bằng `NULL` khi đã xóa, rồi `UNIQUE` trên cột đó |

Cách thứ hai trên H2. Kết quả thật:

```text
> CREATE TABLE app_user (id INT PRIMARY KEY, email VARCHAR(100) NOT NULL, name VARCHAR(50), deleted_at TIMESTAMP, active_email VARCHAR(100) GENERATED ALWAYS AS (CASE WHEN deleted_at IS NULL THEN email END), UNIQUE (active_email))
ok
> INSERT INTO app_user (id, email, name, deleted_at) VALUES (3, 'an@example.com', 'An mới', NULL)
rows affected: 1
> INSERT INTO app_user (id, email, name, deleted_at) VALUES (4, 'an@example.com', 'An trùng', NULL)
ERROR 23505: Unique index or primary key violation: "PUBLIC.CONSTRAINT_76 INDEX PUBLIC.CONSTRAINT_INDEX_7 ON PUBLIC.APP_USER(ACTIVE_EMAIL NULLS FIRST) VALUES ( /* 3 */ 'an@example.com' )"
> UPDATE app_user SET deleted_at = TIMESTAMP '2024-08-01 10:00:00' WHERE id = 3
rows affected: 1
> INSERT INTO app_user (id, email, name, deleted_at) VALUES (5, 'an@example.com', 'An lần ba', NULL)
rows affected: 1
> SELECT id, email, deleted_at, active_email FROM app_user ORDER BY id
ID | EMAIL          | DELETED_AT            | ACTIVE_EMAIL
---+----------------+-----------------------+---------------
1  | an@example.com | 2024-07-01 10:00:00.0 | NULL
3  | an@example.com | 2024-08-01 10:00:00.0 | NULL
5  | an@example.com | NULL                  | an@example.com
(3 rows)
```

Các dòng đã xóa có `active_email` là `NULL` nên không đụng nhau. Chỉ một dòng đang hoạt động được giữ email.

---

## 2.4 Bảng con không tự xóa theo

`ON DELETE CASCADE` chỉ chạy khi có `DELETE`. Xóa mềm là `UPDATE`. Kết quả thật:

```text
> UPDATE parent SET deleted_at = CURRENT_TIMESTAMP WHERE id = 1
rows affected: 1
> SELECT COUNT(*) AS children_still_there FROM child
CHILDREN_STILL_THERE
--------------------
2
(1 row)
```

Hai dòng con vẫn "sống", trỏ tới một cha đã xóa. Ứng dụng phải tự xóa mềm bảng con trong cùng giao dịch, hoặc mọi truy vấn trên bảng con phải nối với cha để kiểm tra.

---

## 2.5 Cột thời điểm tạo và sửa

Hầu hết bảng nên có hai cột lưu vết cơ bản. H2 và MySQL hỗ trợ `ON UPDATE` để tự cập nhật. Kết quả thật:

```text
> CREATE TABLE product_a (id INT PRIMARY KEY, name VARCHAR(50), price DECIMAL(12,2), created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP NOT NULL, updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP NOT NULL)
ok
> INSERT INTO product_a (id, name, price) VALUES (1, 'Bàn phím', 450000)
rows affected: 1
> SELECT id, created_at = updated_at AS same FROM product_a
ID | SAME
---+-----
1  | true
(1 row)
> UPDATE product_a SET price = 460000 WHERE id = 1
rows affected: 1
> SELECT id, created_at = updated_at AS same, updated_at > created_at AS updated_later FROM product_a
ID | SAME  | UPDATED_LATER
---+-------+--------------
1  | false | true
(1 row)
```

PostgreSQL không có `ON UPDATE` cho cột, cần trigger hoặc ứng dụng tự đặt. Trong Spring Data JPA, `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy` cùng `@EnableJpaAuditing` làm việc này ở phía ứng dụng, chạy giống nhau trên mọi hệ.

Hai cột này chỉ cho biết **lần sửa cuối**, không biết đã sửa gì, giá trị cũ là bao nhiêu.

---

## 2.6 Bảng lịch sử

Muốn biết giá đã thay đổi thế nào, ai đổi, cần **bảng lịch sử**. Ghi một dòng lịch sử trong cùng giao dịch với lần sửa. Kết quả thật:

```text
> INSERT INTO price_history (product_id, old_price, new_price, changed_by) SELECT id, price, 470000, 'admin' FROM product_a WHERE id = 1
rows affected: 1
> UPDATE product_a SET price = 470000 WHERE id = 1
rows affected: 1
> INSERT INTO price_history (product_id, old_price, new_price, changed_by) SELECT id, price, 480000, 'staff01' FROM product_a WHERE id = 1
rows affected: 1
> UPDATE product_a SET price = 480000 WHERE id = 1
rows affected: 1
> SELECT product_id, old_price, new_price, changed_by FROM price_history ORDER BY id
PRODUCT_ID | OLD_PRICE | NEW_PRICE | CHANGED_BY
-----------+-----------+-----------+-----------
1          | 460000.00 | 470000.00 | admin
1          | 470000.00 | 480000.00 | staff01
(2 rows)
```

Bảng lịch sử **chỉ thêm**, không sửa, không xóa. Các cách tạo:

| Cách | Ưu điểm | Nhược điểm |
|---|---|---|
| Ứng dụng ghi trong cùng giao dịch | Rõ ràng, biết người dùng là ai | Mọi đường sửa phải nhớ ghi |
| Trigger | Không bỏ sót | Không biết người dùng ứng dụng, logic ẩn |
| Hibernate Envers | Tự động cho mọi entity có `@Audited` | Thêm bảng `_AUD` cho mỗi entity |
| Đọc nhật ký giao dịch, change data capture | Không ảnh hưởng ứng dụng | Cần hạ tầng riêng như Debezium |

---

## 2.7 Khi nào dùng cách nào

| Nhu cầu | Giải pháp |
|---|---|
| Biết dòng được tạo, sửa lần cuối khi nào | `created_at`, `updated_at` |
| Khôi phục khi xóa nhầm, giữ tham chiếu | Xóa mềm |
| Biết mọi thay đổi, ai làm | Bảng lịch sử |
| Xóa thật theo yêu cầu bảo vệ dữ liệu cá nhân | `DELETE` thật, hoặc ẩn danh hóa dữ liệu |

Xóa mềm không phải mặc định cho mọi bảng. Bảng dòng đơn, bảng trung gian, dữ liệu tạm thường xóa thật là đủ. Cũng cân nhắc chuyển dữ liệu đã xóa sang **bảng lưu trữ** riêng thay vì để chung, tránh mọi vấn đề ở mục 2.2 đến 2.4.

---

## 2.8 Câu hỏi ôn tập

1. Xóa mềm là gì? Vì sao `deleted_at` tốt hơn `is_deleted`?
2. Nêu ba cái giá của xóa mềm.
3. Vì sao `UNIQUE (email, deleted_at)` không chặn được hai tài khoản đang hoạt động cùng email? Cách đúng trên PostgreSQL và trên H2?
4. Xóa mềm bảng cha có kích hoạt `ON DELETE CASCADE` không?
5. `updated_at` khác bảng lịch sử ở đâu?
6. So sánh bốn cách tạo bảng lịch sử.
