# 3. Đọc kế hoạch thực thi

## Mục lục

1. [Câu SQL nói gì, kế hoạch nói làm thế nào](#31-câu-sql-nói-gì-kế-hoạch-nói-làm-thế-nào)
2. [EXPLAIN trên H2](#32-explain-trên-h2)
3. [EXPLAIN ANALYZE: chạy thật và đếm](#33-explain-analyze-chạy-thật-và-đếm)
4. [Sắp xếp nhờ chỉ mục](#34-sắp-xếp-nhờ-chỉ-mục)
5. [Kế hoạch của phép nối](#35-kế-hoạch-của-phép-nối)
6. [EXPLAIN trên các hệ khác](#36-explain-trên-các-hệ-khác)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Câu SQL nói gì, kế hoạch nói làm thế nào

SQL là ngôn ngữ **khai báo**: bạn nói muốn kết quả gì, không nói cách lấy. **Bộ tối ưu**, query optimizer, chọn cách lấy: quét bảng hay dùng chỉ mục nào, nối bảng theo thứ tự nào, nối bằng thuật toán gì. Kết quả lựa chọn đó gọi là **kế hoạch thực thi**, execution plan.

Bộ tối ưu dựa trên **thống kê** về dữ liệu: bảng bao nhiêu dòng, cột có bao nhiêu giá trị khác nhau. Thống kê cũ hoặc sai thì kế hoạch có thể tệ. PostgreSQL cập nhật bằng `ANALYZE`, MySQL bằng `ANALYZE TABLE`, H2 bằng `ANALYZE`.

---

## 3.2 EXPLAIN trên H2

Thêm `EXPLAIN` trước câu truy vấn để xem kế hoạch **mà không chạy**. H2 in lại câu truy vấn đã được chuẩn hóa, kèm chú thích `/* ... */` ở mỗi bảng cho biết cách truy cập:

| Chú thích | Nghĩa |
|---|---|
| `/* PUBLIC.BIG_ORDER.tableScan */` | Quét cả bảng |
| `/* PUBLIC.IDX_X: CUSTOMER_ID = 4242 */` | Dùng chỉ mục `IDX_X`, tìm thẳng theo điều kiện sau dấu hai chấm |
| `/* PUBLIC.IDX_X */` không có điều kiện | Đọc **toàn bộ** chỉ mục theo thứ tự, không tìm theo điều kiện |
| `/* index sorted */` | Dùng thứ tự của chỉ mục, không cần sắp xếp riêng |
| `/* scanCount: n */` | Số dòng đã đọc, chỉ có với `EXPLAIN ANALYZE` |

Dòng thứ ba hay bị đọc nhầm: tên chỉ mục xuất hiện nhưng không có điều kiện, nghĩa là quét hết chỉ mục. Ghi chú 4 có nhiều ví dụ.

---

## 3.3 EXPLAIN ANALYZE: chạy thật và đếm

`EXPLAIN ANALYZE` **chạy thật** câu lệnh rồi in kế hoạch kèm số dòng đã đọc. Kết quả thật trước khi có chỉ mục:

```text
> EXPLAIN ANALYZE SELECT id, amount FROM big_order WHERE customer_id = 4242
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.BIG_ORDER.tableScan */
    /* scanCount: 1000001 */
WHERE "CUSTOMER_ID" = 4242
time: 301 ms
```

Sau khi tạo chỉ mục trên `customer_id`:

```text
> EXPLAIN ANALYZE SELECT id, amount FROM big_order WHERE customer_id = 4242
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.IDX_ORDER_CUSTOMER: CUSTOMER_ID = 4242 */
    /* scanCount: 11 */
WHERE "CUSTOMER_ID" = 4242
time: 2 ms
```

Đọc một triệu dòng để lấy 10, so với đọc 11. Con số `scanCount` không phụ thuộc máy nhanh hay chậm, nên so sánh đáng tin hơn thời gian.

Vì `EXPLAIN ANALYZE` chạy thật, **đừng** dùng nó với `UPDATE` hay `DELETE` trên dữ liệu thật, trừ khi bọc trong giao dịch rồi `ROLLBACK`.

Dấu hiệu cần chú ý khi đọc kế hoạch:

- `tableScan` trên bảng lớn trong câu chỉ cần vài dòng.
- `scanCount` lớn hơn rất nhiều so với số dòng trả về.
- Tên chỉ mục không kèm điều kiện.

---

## 3.4 Sắp xếp nhờ chỉ mục

Chỉ mục đã sắp xếp nên `ORDER BY` theo cột của chỉ mục không cần sắp lại. Kết quả thật:

```text
> EXPLAIN SELECT id, amount FROM big_order ORDER BY id FETCH FIRST 5 ROWS ONLY
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.PRIMARY_KEY_2 */
ORDER BY 1
FETCH FIRST 5 ROWS ONLY
/* index sorted */
> EXPLAIN SELECT id FROM big_order ORDER BY amount FETCH FIRST 5 ROWS ONLY
FROM "PUBLIC"."BIG_ORDER"
    /* PUBLIC.BIG_ORDER.tableScan */
ORDER BY "AMOUNT"
FETCH FIRST 5 ROWS ONLY
```

Câu đầu đọc 5 lá đầu tiên của khóa chính rồi dừng. Câu sau phải đọc cả một triệu dòng để biết 5 giá trị `amount` nhỏ nhất, vì `amount` không có chỉ mục. Đây là lý do phân trang keyset ở phần 04 nhanh: `WHERE id > ? ORDER BY id` đi thẳng vào chỉ mục và đọc đúng số dòng cần.

---

## 3.5 Kế hoạch của phép nối

Kết quả thật trên bộ dữ liệu mẫu:

```text
> EXPLAIN ANALYZE SELECT c.name, o.id FROM customer c JOIN orders o ON o.customer_id = c.id WHERE c.city = 'Hà Nội'
FROM "PUBLIC"."CUSTOMER" "C"
    /* PUBLIC.CUSTOMER.tableScan */
    /* WHERE C.CITY = U&'H\00e0 N\1ed9i'
    */
    /* scanCount: 6 */
INNER JOIN "PUBLIC"."ORDERS" "O"
    /* PUBLIC.CONSTRAINT_INDEX_8: CUSTOMER_ID = C.ID */
    ON 1=1
    /* scanCount: 6 */
WHERE ("C"."CITY" = U&'H\00e0 N\1ed9i')
    AND ("O"."CUSTOMER_ID" = "C"."ID")
```

Đọc từ trên xuống:

1. Quét bảng `customer`, lọc khách ở Hà Nội. Bảng 5 dòng, quét là hợp lý.
2. Với **mỗi** khách tìm được, dùng chỉ mục khóa ngoại `CONSTRAINT_INDEX_8` trên `orders.customer_id` để tìm đơn của khách đó.

Cách nối này gọi là **nested loop**: vòng ngoài duyệt bảng thứ nhất, vòng trong tra chỉ mục bảng thứ hai. Nó nhanh khi vòng ngoài ít dòng **và** bảng trong có chỉ mục trên cột nối. Không có chỉ mục đó, mỗi vòng ngoài phải quét cả bảng trong. Đó là lý do mọi khóa ngoại nên có chỉ mục.

H2 viết lại `ON` thành `ON 1=1` và chuyển điều kiện nối xuống `WHERE`, cách trình bày riêng của H2, ý nghĩa không đổi. Tên tiếng Việt được hiện dưới dạng mã Unicode `U&'H\00e0 N\1ed9i'`.

PostgreSQL và MySQL còn có **hash join**: dựng bảng băm từ một bảng rồi dò bảng kia, hợp với hai bảng lớn không có chỉ mục phù hợp. PostgreSQL có thêm **merge join** trên hai đầu vào đã sắp xếp.

---

## 3.6 EXPLAIN trên các hệ khác

| Hệ | Xem kế hoạch | Chạy thật và đo |
|---|---|---|
| H2 | `EXPLAIN` | `EXPLAIN ANALYZE`, có `scanCount` |
| PostgreSQL | `EXPLAIN` | `EXPLAIN ANALYZE`, có thời gian và số dòng thật mỗi bước |
| MySQL 8 | `EXPLAIN`, `EXPLAIN FORMAT=TREE` | `EXPLAIN ANALYZE` từ 8.0.18 |

Từ khóa chung trong kế hoạch của PostgreSQL: `Seq Scan` là quét cả bảng, `Index Scan` dùng chỉ mục, `Index Only Scan` chỉ đọc chỉ mục không cần vào bảng. Của MySQL: cột `type` là `ALL` nghĩa là quét cả bảng, `ref` hoặc `range` là dùng chỉ mục.

---

## 3.7 Câu hỏi ôn tập

1. Bộ tối ưu dựa vào đâu để chọn kế hoạch? Điều gì xảy ra khi thống kê cũ?
2. `EXPLAIN` khác `EXPLAIN ANALYZE` thế nào? Vì sao cẩn thận khi dùng `EXPLAIN ANALYZE` với `DELETE`?
3. Trong kế hoạch của H2, `/* PUBLIC.IDX_X */` không kèm điều kiện nghĩa là gì?
4. Vì sao `scanCount` đáng tin hơn thời gian khi so sánh hai kế hoạch?
5. Giải thích nested loop. Khi nào nó nhanh?
6. Vì sao `ORDER BY id FETCH FIRST 5` nhanh còn `ORDER BY amount FETCH FIRST 5` chậm?
