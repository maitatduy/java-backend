# 3. Batch update

## Mục lục

1. [Vì sao batch](#31-vì-sao-batch)
2. [batchUpdate với danh sách mảng](#32-batchupdate-với-danh-sách-mảng)
3. [Chia batch theo kích thước](#33-chia-batch-theo-kích-thước)
4. [Batch với tham số đặt tên](#34-batch-với-tham-số-đặt-tên)
5. [Đo thời gian](#35-đo-thời-gian)
6. [Một dòng lỗi giữa batch](#36-một-dòng-lỗi-giữa-batch)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao batch

Chèn 2000 khách hàng bằng vòng lặp `update` là 2000 lần gửi câu lệnh tới CSDL và chờ trả lời. Batch gom nhiều bộ tham số cho **cùng một câu SQL** rồi gửi cùng lúc. Module JDBC phần 04 đã đo điều này với `addBatch` và `executeBatch`. `JdbcTemplate` bọc đúng cơ chế đó.

---

## 3.2 batchUpdate với danh sách mảng

```java
List<Object[]> rows = new ArrayList<>();
for (int i = 0; i < 5; i++) {
    rows.add(new Object[]{"b" + i + "@example.com", "Batch " + i});
}
int[] counts = jdbc.batchUpdate("insert into customers (email, full_name) values (?, ?)", rows);
```

Kết quả thật: `counts = [1, 1, 1, 1, 1]`, mỗi phần tử là số dòng bị ảnh hưởng của một bộ tham số.

Theo tài liệu JDBC, driver được phép trả `Statement.SUCCESS_NO_INFO`, giá trị `-2`, khi nó chạy thành công mà không biết số dòng. Một số driver làm vậy khi gộp batch thành một câu lệnh lớn. Code kiểm tra `counts[i] == 1` có thể sai trên các driver đó.

---

## 3.3 Chia batch theo kích thước

Một batch 1 triệu dòng giữ mọi tham số trong bộ nhớ và tạo một gói tin khổng lồ. Dạng có kích thước tự chia:

```java
int[][] counts = jdbc.batchUpdate(
        "insert into customers (email, full_name) values (?, ?)",
        rows, 2,
        (ps, row) -> {
            ps.setString(1, (String) row[0]);
            ps.setString(2, (String) row[1]);
        });
```

Kết quả thật với 5 dòng, kích thước 2:

```text
[[1, 1], [1, 1], [1]]
```

Ba lần gửi: 2 dòng, 2 dòng, 1 dòng. Mảng hai chiều cho biết kết quả theo từng lần gửi. Kích thước hay dùng là vài trăm tới vài nghìn, nên đo với CSDL thật.

Dạng `batchUpdate(sql, BatchPreparedStatementSetter)` cho toàn quyền gán tham số theo chỉ số, nhưng bạn phải tự báo tổng số dòng qua `getBatchSize()`.

---

## 3.4 Batch với tham số đặt tên

```java
named.batchUpdate(
        "insert into products (name, price, stock) values (:name, :price, :stock)",
        SqlParameterSourceUtils.createBatch(List.of(
                new NewProduct("A", BigDecimal.ONE, 1),
                new NewProduct("B", BigDecimal.TEN, 2))));
```

Kết quả thật: `[1, 1]`.

`SqlParameterSourceUtils.createBatch` nhận một danh sách đối tượng hoặc Map và tạo mảng `SqlParameterSource`, mỗi phần tử một dòng.

---

## 3.5 Đo thời gian

2000 dòng, H2 trong bộ nhớ, cùng câu `INSERT`. Kết quả thật:

| Cách | Thời gian |
|---|---|
| Vòng lặp `update` | 743 ms |
| Một `batchUpdate` | 109 ms |

Nhanh gần 7 lần **ngay cả khi CSDL nằm trong cùng tiến trình**, không có mạng. Với CSDL qua mạng, mỗi lần đi về tốn từ vài phần mười tới vài mili giây nên khoảng cách còn lớn hơn nhiều. Module JDBC phần 04 có số đo chi tiết hơn.

Hai lưu ý theo tài liệu của từng driver:

- MySQL Connector/J chỉ thật sự gộp batch khi bật `rewriteBatchedStatements=true` trong URL.
- PostgreSQL có `reWriteBatchedInserts=true` với tác dụng tương tự cho câu `INSERT`.

Thiếu các tùy chọn này, batch vẫn đúng nhưng có thể không nhanh hơn bao nhiêu.

---

## 3.6 Một dòng lỗi giữa batch

Batch 4 dòng, dòng thứ 3 trùng email đã có. **Không** có giao dịch, auto-commit bật. Kết quả thật:

```text
DuplicateKeyException: PreparedStatementCallback; SQL [insert into customers ...];
Unique index or primary key violation ... VALUES ( /* 1 */ 'an@example.com' )
   cause JdbcBatchUpdateException: Unique index or primary key violation ...

Email bắt đầu bằng x còn trong bảng: [x1@example.com, x2@example.com, x4@example.com]
```

Ngoại lệ được ném ra, nhưng **3 dòng hợp lệ đã được lưu**, kể cả dòng thứ 4 nằm **sau** dòng lỗi. H2 chạy tiếp phần còn lại của batch rồi mới báo lỗi. Theo tài liệu JDBC, việc dừng hay chạy tiếp sau dòng lỗi là do driver quyết định, nên không được dựa vào hành vi này.

Cùng batch, chạy trong giao dịch:

```java
tx.executeWithoutResult(s -> jdbc.batchUpdate(sql, rows));
```

Kết quả thật: ngoại lệ `DuplicateKeyException`, và **không còn dòng nào** trong bảng. Giao dịch rollback mọi thứ.

Quy tắc: batch ghi dữ liệu nên chạy trong một giao dịch, để kết quả là tất cả hoặc không có gì. Phần 04 nói về `@Transactional` và `TransactionTemplate`.

---

## 3.7 Câu hỏi ôn tập

1. Batch giảm được chi phí nào so với vòng lặp `update`?
2. `int[]` trả về từ `batchUpdate` nghĩa là gì? Vì sao không nên tin tuyệt đối vào giá trị `1`?
3. Dạng có kích thước trả `int[][]`. Giải thích kết quả `[[1, 1], [1, 1], [1]]`.
4. Nêu tùy chọn cần bật để MySQL thật sự gộp batch.
5. Batch 4 dòng, dòng 3 lỗi, không có giao dịch. Trên H2 còn lại những dòng nào? Có nên dựa vào điều đó không?
6. Làm sao để batch có kết quả tất cả hoặc không có gì?
