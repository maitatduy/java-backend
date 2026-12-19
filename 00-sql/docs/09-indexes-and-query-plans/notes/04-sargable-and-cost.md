# 4. Truy vấn dùng được chỉ mục và cái giá

## Mục lục

1. [Điều kiện dùng được chỉ mục](#41-điều-kiện-dùng-được-chỉ-mục)
2. [Hàm và phép tính trên cột](#42-hàm-và-phép-tính-trên-cột)
3. [LIKE bắt đầu bằng ký tự đại diện](#43-like-bắt-đầu-bằng-ký-tự-đại-diện)
4. [Chuyển kiểu](#44-chuyển-kiểu)
5. [Độ chọn lọc thấp](#45-độ-chọn-lọc-thấp)
6. [Cái giá khi ghi](#46-cái-giá-khi-ghi)
7. [Khi nào nên tạo chỉ mục](#47-khi-nào-nên-tạo-chỉ-mục)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Điều kiện dùng được chỉ mục

Có chỉ mục chưa đủ, điều kiện phải được viết sao cho hệ quản trị **tìm thẳng** trong chỉ mục được. Điều kiện như vậy gọi là **sargable**, viết tắt của search argument able. Quy tắc gần đúng: **cột đứng một mình** ở một vế của phép so sánh.

| Không dùng được chỉ mục | Viết lại dùng được |
|---|---|
| `LOWER(email) = 'x'` | Lưu email chữ thường, hoặc chỉ mục trên biểu thức |
| `customer_id + 0 = 4242` | `customer_id = 4242` |
| `EXTRACT(YEAR FROM created) = 2023` | `created >= DATE '2023-01-01' AND created < DATE '2024-01-01'` |
| `email LIKE '%abc'` | Tìm kiếm toàn văn, hoặc thiết kế lại |
| `price * 1.1 > 1000` | `price > 1000 / 1.1` |

---

## 4.2 Hàm và phép tính trên cột

Có chỉ mục trên `email`. Kết quả thật:

```text
> EXPLAIN SELECT id FROM big_order WHERE email = 'user777@example.com'
    /* PUBLIC.IDX_EMAIL: EMAIL = 'user777@example.com' */
> EXPLAIN SELECT id FROM big_order WHERE LOWER(email) = 'user777@example.com'
    /* PUBLIC.IDX_EMAIL */
```

Câu thứ hai có tên chỉ mục nhưng **không có điều kiện**: H2 đọc toàn bộ chỉ mục rồi tính `LOWER` trên từng giá trị. Chỉ mục lưu `email` đã sắp xếp, không lưu `LOWER(email)`, nên không tìm thẳng được. Thời gian thật:

| Điều kiện | Thời gian |
|---|---|
| `email = '...'` | 1 ms |
| `LOWER(email) = '...'`, lần 1 | 680 ms |
| `LOWER(email) = '...'`, lần 2 | 369 ms |

Phép tính đơn giản cũng vậy. Kết quả thật:

```text
> EXPLAIN SELECT id FROM big_order WHERE customer_id + 0 = 4242
    /* PUBLIC.IDX_CUST_CREATED */
WHERE ("CUSTOMER_ID" + 0) = 4242
```

Lọc theo năm bằng `EXTRACT` không dùng được chỉ mục cho phần ngày. Kết quả thật khi kết hợp với điều kiện khác:

```text
> EXPLAIN SELECT id FROM big_order WHERE EXTRACT(YEAR FROM created) = 2023 AND customer_id = 5
    /* PUBLIC.IDX_CUST_CREATED: CUSTOMER_ID = 5 */
WHERE ("CUSTOMER_ID" = 5)
    AND (EXTRACT(YEAR FROM "CREATED") = 2023)
```

Chỉ `CUSTOMER_ID = 5` được dùng để tìm, điều kiện năm phải kiểm tra trên từng dòng. Viết thành khoảng `created >= DATE '2023-01-01' AND created < DATE '2024-01-01'` thì cả hai cột của chỉ mục ghép đều được dùng.

PostgreSQL và MySQL 8 hỗ trợ **chỉ mục trên biểu thức**: `CREATE INDEX ... ON customer (LOWER(email))`. Khi đó `WHERE LOWER(email) = ?` dùng được chỉ mục, miễn là viết đúng y biểu thức đã đánh chỉ mục.

---

## 4.3 LIKE bắt đầu bằng ký tự đại diện

Kết quả thật:

```text
> EXPLAIN SELECT id FROM big_order WHERE email LIKE 'user781%'
    /* PUBLIC.IDX_EMAIL: EMAIL >= 'user781'
        AND EMAIL < 'user782'
     */
> EXPLAIN SELECT id FROM big_order WHERE email LIKE '%781@example.com'
    /* PUBLIC.IDX_EMAIL */
```

`LIKE 'user781%'` được H2 đổi thành một **khoảng** `>= 'user781' AND < 'user782'`, tìm thẳng trong chỉ mục như tra từ điển theo mấy chữ cái đầu. `LIKE '%781...'` không biết chữ cái đầu nên phải đọc hết. Thời gian thật:

| Điều kiện | Số dòng khớp | Thời gian |
|---|---|---|
| `LIKE 'user7821%'` | 111 | 9 ms |
| `LIKE '%7822@example.com'`, lần 1 | 100 | 513 ms |
| `LIKE '%7823@example.com'`, lần 2 | 100 | 197 ms |

Ô tìm kiếm "chứa từ khóa" trên bảng lớn cần công cụ khác: tìm kiếm toàn văn của PostgreSQL, chỉ mục `FULLTEXT` của MySQL, hoặc hệ thống tìm kiếm riêng như Elasticsearch.

---

## 4.4 Chuyển kiểu

So sánh cột số với chuỗi. Kết quả thật trên H2:

```text
> EXPLAIN SELECT id FROM big_order WHERE customer_id = '4242'
    /* PUBLIC.IDX_CUST_CREATED: CUSTOMER_ID = 4242 */
WHERE "CUSTOMER_ID" = 4242
```

H2 chuyển **hằng số** `'4242'` thành số rồi vẫn dùng chỉ mục. Trường hợp ngược lại nguy hiểm hơn: cột kiểu chuỗi so với hằng số, như `WHERE phone = 912345678` khi `phone` là `VARCHAR`. MySQL khi đó chuyển **cột** sang số trên từng dòng và không dùng được chỉ mục. Quy tắc từ phần 04 vẫn đúng: viết hằng số đúng kiểu của cột. Với Java, dùng `PreparedStatement` với đúng `setInt` hay `setString`.

---

## 4.5 Độ chọn lọc thấp

**Độ chọn lọc**, selectivity, là tỷ lệ dòng thỏa điều kiện. Chỉ mục có lợi khi điều kiện lọc ra **ít** dòng. Bảng 300 nghìn đơn, 80 phần trăm là `PAID`, 10 phần trăm là `NEW`. Thời gian thật:

| Điều kiện | Số dòng | Không chỉ mục `status` | Có chỉ mục `status` |
|---|---|---|---|
| `status = 'PAID' AND ...` | Khoảng 240 nghìn | 371, 168 ms | 517, 201 ms |
| `status = 'NEW' AND ...` | Khoảng 30 nghìn | | 48 ms |

Với `PAID`, H2 vẫn dùng chỉ mục nhưng không nhanh hơn, có lần còn chậm hơn: dùng chỉ mục để lấy 80 phần trăm số dòng nghĩa là nhảy qua lại giữa chỉ mục và bảng 240 nghìn lần, tốn hơn đọc tuần tự cả bảng. Với `NEW`, chỉ mục có ích.

Cột chỉ có vài giá trị như trạng thái, giới tính, cờ đúng sai thường không đáng đánh chỉ mục riêng. Chúng có ích khi làm cột **đầu** của chỉ mục ghép đi kèm cột khác, như `(status, created)`, hoặc khi chỉ truy vấn giá trị hiếm.

---

## 4.6 Cái giá khi ghi

Mỗi chỉ mục là một cây B riêng phải cập nhật khi `INSERT`, `UPDATE` cột được đánh chỉ mục, hoặc `DELETE`. Hai bảng cùng cấu trúc, `t0` chỉ có khóa chính, `t3` thêm ba chỉ mục. Thời gian thật trên 300 nghìn dòng:

| Thao tác | `t0`, 0 chỉ mục phụ | `t3`, 3 chỉ mục phụ |
|---|---|---|
| `INSERT` 300 nghìn dòng, lần 1 | 4555 ms | 13757 ms |
| `DELETE` 300 nghìn dòng | 2664 ms | 12270 ms |
| `INSERT` 300 nghìn dòng, lần 2 | 897 ms | 9980 ms |

Ghi chậm hơn nhiều lần. Ngoài ra:

- Chỉ mục **chiếm dung lượng** đĩa và bộ nhớ đệm, đôi khi gần bằng chính bảng.
- **Tạo** chỉ mục trên bảng lớn mất thời gian: trên bảng một triệu dòng, mỗi lần `CREATE INDEX` mất từ khoảng 7 tới 22 giây trên máy thử. Trên hệ thống đang chạy, cần cách tạo không khóa bảng như `CREATE INDEX CONCURRENTLY` của PostgreSQL.
- Chỉ mục thừa vẫn phải cập nhật mà không giúp gì. PostgreSQL có bảng thống kê `pg_stat_user_indexes` để tìm chỉ mục không bao giờ được dùng.

---

## 4.7 Khi nào nên tạo chỉ mục

| Nên | Không nên |
|---|---|
| Cột khóa ngoại | Bảng rất nhỏ, vài trăm dòng |
| Cột thường xuất hiện trong `WHERE`, `JOIN`, `ORDER BY` của câu chạy nhiều | Cột ít giá trị khác nhau, dùng riêng lẻ |
| Câu truy vấn chậm đã được đo bằng `EXPLAIN ANALYZE` | Bảng ghi rất nhiều, đọc rất ít, như bảng nhật ký |
| Cột cần duy nhất: chỉ mục unique | Đoán trước "có lẽ sẽ cần" |

Quy trình khi một câu chậm:

1. Tìm câu chậm từ nhật ký câu chậm của hệ quản trị hoặc công cụ giám sát.
2. Chạy `EXPLAIN ANALYZE`, tìm bước quét cả bảng hoặc `scanCount` lớn.
3. Kiểm tra điều kiện có sargable không. Sửa câu truy vấn trước khi thêm chỉ mục.
4. Thêm chỉ mục phù hợp, ưu tiên chỉ mục ghép phục vụ nhiều câu.
5. Đo lại, và nhớ đo cả tốc độ ghi.

---

## 4.8 Câu hỏi ôn tập

1. Điều kiện sargable là gì? Cho ba ví dụ không sargable và cách viết lại.
2. Vì sao `LOWER(email) = ?` không dùng được chỉ mục trên `email`? Có cách nào để dùng?
3. Vì sao `LIKE 'abc%'` dùng được chỉ mục còn `LIKE '%abc'` thì không?
4. Viết lại `WHERE EXTRACT(YEAR FROM created) = 2023` để dùng được chỉ mục.
5. Vì sao chỉ mục trên cột trạng thái 80 phần trăm `PAID` không giúp lọc `PAID`?
6. Nêu ba cái giá của chỉ mục. Trình bày quy trình xử lý một câu truy vấn chậm.
