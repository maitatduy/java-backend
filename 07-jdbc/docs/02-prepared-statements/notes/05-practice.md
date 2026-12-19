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

Đặt code của phần này trong package `com.backend.jdbc.prepared`:

```text
src/main/java/com/backend/jdbc/
├── introduction/
├── statement/
└── prepared/
    ├── theory/
    │   ├── PreparedDemo.java
    │   ├── KeepParams.java
    │   ├── LikeEscape.java
    │   └── SortWhitelist.java
    └── exercises/
        ├── Ex01SafeLogin.java
        ├── Ex02FindByEmail.java
        ├── Ex03InsertReturningId.java
        ├── Ex04OptionalFilter.java
        ├── Ex05FindByIds.java
        ├── Ex06PrefixSearch.java
        ├── Ex07SortAndPage.java
        ├── Ex08SearchBuilder.java
        ├── Ex09OrderWithLines.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PreparedDemo.java` | Ghi chú 1 đến 4 | Đăng nhập ghép chuỗi bị vượt qua, bản an toàn, `O'Brien`, khóa tự sinh, `= NULL` và `IS NULL`, `IN`, tên bảng làm tham số, thiếu tham số |
| `KeepParams.java` | Ghi chú 2 | Tham số được giữ lại giữa các lần chạy, `clearParameters` |
| `LikeEscape.java` | Ghi chú 4 | Thoát `%`, `_` và ký tự thoát, `ESCAPE '!'` |
| `SortWhitelist.java` | Ghi chú 4 | Ánh xạ từ khóa sắp xếp sang đoạn SQL cho phép, từ chối giá trị lạ |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Đăng nhập được với mật khẩu lạ | Ghép chuỗi SQL | `PreparedStatement` |
| Lỗi cú pháp với tên có dấu nháy | Ghép chuỗi SQL | `PreparedStatement` |
| `Parameter "#1" is not set` | Quên đặt tham số | Đếm dấu `?` và lệnh `set` |
| Dữ liệu cũ lọt vào dòng mới | Tham số giữ giá trị từ lần chạy trước | Đặt đủ mọi tham số mỗi lần |
| Không tìm được dòng `NULL` | `WHERE cột = ?` với `null` | `IS NULL` |
| Lấy nhầm id của request khác | `SELECT MAX(id)` | `RETURN_GENERATED_KEYS` |
| Tìm `an_` ra cả `anXle` | `_` là ký tự đại diện | Thoát và `ESCAPE` |
| Lỗi cú pháp khi truyền tên bảng | `?` chỉ thay giá trị | Danh sách cho phép, hằng số |
| `IN ()` lỗi cú pháp | Danh sách rỗng | Trả rỗng ngay từ đầu |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java -cp h2-2.4.240.jar PreparedDemo.java
java -cp h2-2.4.240.jar KeepParams.java
java -cp h2-2.4.240.jar LikeEscape.java
```

---

## 5.5 Bài tập

1. **Đăng nhập an toàn**: viết lại hàm đăng nhập bằng `PreparedStatement`, thử với năm chuỗi tấn công khác nhau và với tên `O'Brien`.

2. **Tìm theo email**: tìm khách hàng theo email, không phân biệt hoa thường, dùng `LOWER(email) = LOWER(?)`.

3. **Thêm và trả id**: thêm khách hàng, trả về id tự sinh. Thêm 3 khách hàng liên tiếp, in ba id.

4. **Bộ lọc tùy chọn**: hàm `findByNote(String note)` chọn `IS NULL` khi `note` là `null`, `= ?` khi khác.

5. **Tìm theo danh sách id**: hàm `findByIds(List<Long> ids)` sinh đúng số dấu `?`, trả rỗng khi danh sách rỗng.

6. **Tìm theo tiền tố**: hàm `searchByPrefix(String prefix)` thoát `%`, `_`, `!`, từ chối chuỗi ngắn hơn 2 ký tự.

7. **Sắp xếp và phân trang**: hàm `list(String sort, int page, int size)` dùng danh sách cho phép cho `sort`, dấu `?` cho `LIMIT` và `OFFSET`.

8. **Bộ dựng truy vấn tìm kiếm**: lọc sản phẩm theo tên, giá tối thiểu, giá tối đa, mỗi điều kiện tùy chọn. Gom điều kiện vào `List<String>` và tham số vào `List<Object>`, rồi đặt bằng `setObject`.

9. **Đơn hàng và chi tiết**: thêm một đơn hàng, lấy id tự sinh, rồi thêm ba dòng chi tiết trỏ tới id đó.

10. **Tìm bug**: đoạn code sau tìm sản phẩm theo từ khóa và sắp xếp theo lựa chọn của người dùng. Tìm năm vấn đề:

```java
List<String> search(Connection c, String keyword, String sortColumn, Integer maxPrice) throws SQLException {
    String sql = "SELECT name FROM product WHERE name LIKE '%" + keyword + "%'"
               + " AND price <= ? ORDER BY " + sortColumn;
    PreparedStatement ps = c.prepareStatement(sql);
    ps.setInt(1, maxPrice);
    ResultSet rs = ps.executeQuery();
    List<String> out = new ArrayList<>();
    while (rs.next()) out.add(rs.getString("name"));
    return out;
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- SQL injection xảy ra thế nào, ba ví dụ tấn công, vì sao tự thay dấu nháy không đủ.
- Nguyên lý tách câu lệnh khỏi dữ liệu, các setter, tham số được giữ lại, lỗi thiếu tham số.
- `RETURN_GENERATED_KEYS`, `setNull`, `= NULL` khác `IS NULL`.
- `IN` với danh sách thay đổi, thoát ký tự trong `LIKE`, danh sách cho phép cho tên cột.
