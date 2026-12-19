# 4. SQL động an toàn

## Mục lục

1. [Mệnh đề IN với số phần tử thay đổi](#41-mệnh-đề-in-với-số-phần-tử-thay-đổi)
2. [LIKE và ký tự đại diện](#42-like-và-ký-tự-đại-diện)
3. [Tên bảng và tên cột không phải tham số](#43-tên-bảng-và-tên-cột-không-phải-tham-số)
4. [Sắp xếp theo lựa chọn của người dùng](#44-sắp-xếp-theo-lựa-chọn-của-người-dùng)
5. [Quy tắc tổng quát](#45-quy-tắc-tổng-quát)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Mệnh đề IN với số phần tử thay đổi

Một dấu `?` chỉ nhận **một** giá trị, không nhận cả danh sách. Sinh đúng số dấu `?` theo kích thước danh sách, rồi đặt từng giá trị:

```java
List<Integer> ids = List.of(1, 3, 4);
String in = String.join(", ", Collections.nCopies(ids.size(), "?"));
try (PreparedStatement ps = c.prepareStatement(
        "SELECT username FROM app_user WHERE id IN (" + in + ") ORDER BY id")) {
    for (int i = 0; i < ids.size(); i++) ps.setInt(i + 1, ids.get(i));
    ...
}
```

Kết quả thật:

```text
IN (?, ?, ?) -> [admin, binh, chi]
```

Phần ghép vào câu SQL chỉ là các dấu `?` do code sinh ra, không có dữ liệu người dùng, nên vẫn an toàn. Danh sách rỗng sinh ra `IN ()` là câu SQL sai: kiểm tra và trả kết quả rỗng ngay từ đầu.

---

## 4.2 LIKE và ký tự đại diện

Trong `LIKE`, `%` khớp chuỗi bất kỳ, `_` khớp đúng một ký tự. Người dùng gõ `an_` để tìm tên bắt đầu bằng `an_` thì `_` lại bị hiểu là ký tự đại diện. Kết quả thật với dữ liệu `an_le`, `anXle`:

```text
LIKE 'an_%' (user typed an_, no escape) -> [anXle, an_le]
LIKE 'an!_%' (escaped with !) -> [an_le]
```

Cách sửa: chọn một ký tự thoát, thoát `%`, `_` và chính ký tự thoát trong dữ liệu người dùng, rồi khai báo `ESCAPE`:

```java
String escaped = input.replace("!", "!!").replace("%", "!%").replace("_", "!_");
PreparedStatement ps = c.prepareStatement(
        "SELECT username FROM app_user WHERE username LIKE ? ESCAPE '!'");
ps.setString(1, escaped + "%");
```

Kết quả thật khi bọc đoạn trên thành method `search(input)` tìm theo tiền tố, dữ liệu gồm `an_le`, `anXle`, `100%_real`, `1000_x`, `wow!x`:

```text
search("an_") -> [an_le]
search("100%") -> [100%_real]
search("wow!") -> [wow!x]
search("") -> [100%_real, 1000_x, anXle, an_le, wow!x]
```

Chuỗi rỗng trả về toàn bộ bảng. Với bảng lớn, nên yêu cầu độ dài tối thiểu và giới hạn số dòng.

`PreparedStatement` chống SQL injection, nhưng **không** biến `%` và `_` thành ký tự thường. Đó là hai vấn đề khác nhau.

---

## 4.3 Tên bảng và tên cột không phải tham số

Dấu `?` chỉ thay được **giá trị**, không thay được tên bảng, tên cột, từ khóa như `ASC`, `DESC`. Kết quả thật:

```text
table name as ?: JdbcSQLSyntaxErrorException SQLState=42001
```

Khi buộc phải đưa tên vào câu SQL, không bao giờ lấy thẳng từ dữ liệu người dùng.

---

## 4.4 Sắp xếp theo lựa chọn của người dùng

API danh sách sản phẩm thường cho chọn `sort=price`. Dùng **danh sách cho phép** ánh xạ từ khóa người dùng sang đoạn SQL do lập trình viên viết sẵn:

```java
static final Map<String, String> SORT = Map.of(
        "price", "price", "name", "name", "newest", "id DESC");

static String orderBy(String userInput) {
    String col = SORT.get(userInput);
    if (col == null) throw new IllegalArgumentException("unsupported sort: " + userInput);
    return " ORDER BY " + col;
}
```

Kết quả thật:

```text
sort=price -> [Mouse, Keyboard, Monitor]
sort=newest -> [Monitor, Mouse, Keyboard]
sort=price; DROP TABLE product -> rejected: unsupported sort: price; DROP TABLE product
```

Chuỗi đi vào câu SQL luôn là một trong các giá trị của `SORT`, không bao giờ là dữ liệu người dùng.

---

## 4.5 Quy tắc tổng quát

| Phần của câu SQL | Cách đưa vào |
|---|---|
| Giá trị: số, chuỗi, ngày | Dấu `?` và setter |
| Danh sách giá trị cho `IN` | Sinh đúng số dấu `?` |
| Mẫu `LIKE` | Dấu `?`, thoát `%` và `_` |
| Tên cột, chiều sắp xếp | Danh sách cho phép |
| Tên bảng | Hằng số trong code |

---

## 4.6 Câu hỏi ôn tập

1. Một dấu `?` có nhận cả danh sách không? Viết mệnh đề `IN` cho danh sách thay đổi thế nào?
2. Danh sách rỗng cần xử lý gì?
3. Vì sao tìm `an_` lại khớp cả `anXle`? Sửa thế nào?
4. `PreparedStatement` có xử lý `%` và `_` không?
5. Dấu `?` có thay được tên cột không?
6. Viết hàm nhận tham số sắp xếp từ người dùng một cách an toàn.
