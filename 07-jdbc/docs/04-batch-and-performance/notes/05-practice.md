# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.jdbc.performance`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
├── statement/
├── prepared/
├── transaction/
└── performance/
    ├── theory/
    │   ├── BatchDemo.java
    │   ├── BatchTcp.java
    │   ├── FetchTcp.java
    │   ├── Paging.java
    │   └── Pitfalls.java
    └── exercises/
        ├── Ex01InsertBenchmark.java
        ├── Ex02CsvImport.java
        ├── Ex03BatchErrors.java
        ├── Ex04OrdersWithCustomers.java
        ├── Ex05LoadByIds.java
        ├── Ex06CsvExport.java
        ├── Ex07FetchSizeBenchmark.java
        ├── Ex08KeysetPager.java
        ├── Ex09QueryTimeout.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `BatchDemo.java` | Ghi chú 1 và 2 | Bốn cách thêm 20 000 dòng với H2 nhúng, `BatchUpdateException`, mảng kết quả của batch `UPDATE` |
| `BatchTcp.java` | Ghi chú 1 và 3 | Khởi động H2 TCP server, so sánh autocommit, một giao dịch, batch, đo N+1 và `JOIN` |
| `FetchTcp.java` | Ghi chú 4 | Đọc 200 000 dòng qua TCP với các `fetchSize` khác nhau |
| `Paging.java` | Ghi chú 4 | `OFFSET` so với phân trang theo khóa trên bảng 1 000 000 dòng |
| `Pitfalls.java` | Ghi chú 4 | `setQueryTimeout`, đọc từng dòng, `LIMIT` và `OFFSET` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Nhập dữ liệu rất chậm | Autocommit, mỗi dòng một commit | Một giao dịch cho cả lô |
| Vẫn chậm khi đã có giao dịch | Mỗi dòng một round-trip | Batch |
| Mất vài dòng cuối khi nhập | Quên `executeBatch` sau vòng lặp | Gọi `executeBatch` lần cuối |
| `OutOfMemoryError` khi nhập | Một batch quá lớn | Chia lô 500 tới 1000 dòng |
| Trang danh sách chậm dần theo dữ liệu | N+1 | `JOIN` hoặc `IN` |
| `OutOfMemoryError` khi xuất | Gom toàn bộ kết quả vào `List` | Xử lý từng dòng |
| Trang sâu rất chậm | `OFFSET` lớn | Phân trang theo khóa |
| Trang trùng hoặc sót dòng | Phân trang không có `ORDER BY` | Luôn `ORDER BY` một cột duy nhất |
| Request treo vì một truy vấn | Không có timeout | `setQueryTimeout` |
| Kết luận sai về hiệu năng | Đo trên H2 nhúng | Đo trên môi trường có mạng |

---

## 5.4 Thử nhanh với dòng lệnh

Các file có `TCP` trong tên tự khởi động H2 TCP server bên trong chương trình, cần thư mục `data` tồn tại sẵn:

```text
mkdir data
java -cp h2-2.4.240.jar BatchDemo.java
java -cp h2-2.4.240.jar BatchTcp.java
java -cp h2-2.4.240.jar FetchTcp.java
java -cp h2-2.4.240.jar Paging.java
```

---

## 5.5 Bài tập

1. **Đo thêm dòng**: thêm 50 000 dòng theo bốn cách ở ghi chú 1, qua H2 TCP server, in bảng so sánh thời gian.

2. **Nhập CSV**: đọc file CSV 100 000 dòng, thêm vào bảng bằng batch lô 1000 trong một giao dịch, in số dòng đã nhập.

3. **Lỗi trong batch**: nhập dữ liệu có vài dòng trùng khóa. Bắt `BatchUpdateException`, dùng `getUpdateCounts` in vị trí các dòng lỗi.

4. **Đơn hàng kèm khách hàng**: viết bản N+1 và bản `JOIN`, đo cả hai với 5000 đơn hàng qua TCP.

5. **Nạp theo danh sách id**: viết `Map<Long, String> loadNames(Set<Long> ids)` dùng `IN`, chia nhỏ khi danh sách quá 500 phần tử.

6. **Xuất CSV**: xuất 200 000 dòng ra file, xử lý từng dòng, in bộ nhớ đã dùng trước và sau.

7. **Đo fetchSize**: lặp lại thí nghiệm `fetchSize` với 1, 50, 500, 2000, vẽ bảng thời gian.

8. **Phân trang theo khóa**: viết class `KeysetPager` có method `next()` trả về trang kế tiếp, dừng khi hết dữ liệu.

9. **Timeout**: cho người dùng chọn timeout, chạy truy vấn nặng, bắt lỗi và in thông báo thân thiện.

10. **Tìm bug**: đoạn code sau nhập danh sách sản phẩm. Tìm năm vấn đề:

```java
void importProducts(Connection c, List<Product> products) throws SQLException {
    for (Product p : products) {
        try (PreparedStatement ps = c.prepareStatement("INSERT INTO product (sku, name, price) VALUES (?, ?, ?)")) {
            ps.setString(1, p.sku()); ps.setString(2, p.name()); ps.setBigDecimal(3, p.price());
            ps.addBatch();
            if (products.indexOf(p) % 1000 == 999) ps.executeBatch();
        }
        try (Statement st = c.createStatement();
             ResultSet rs = st.executeQuery("SELECT * FROM category WHERE id = " + p.categoryId())) {
            rs.next();
        }
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Chi phí của một câu lệnh, vì sao commit và round-trip chiếm phần lớn, khác biệt giữa H2 nhúng và qua mạng.
- `addBatch`, `executeBatch`, chia lô, giá trị trả về, `BatchUpdateException`.
- Truy vấn N+1, cách đo, sửa bằng `JOIN` và `IN`.
- Xử lý từng dòng, `fetchSize`, phân trang với `OFFSET` và theo khóa, timeout truy vấn.
