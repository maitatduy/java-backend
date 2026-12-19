# 3. URL kết nối và H2

## Mục lục

1. [Cấu trúc URL JDBC](#31-cấu-trúc-url-jdbc)
2. [Các chế độ của H2](#32-các-chế-độ-của-h2)
3. [Cơ sở dữ liệu trong bộ nhớ biến mất khi nào](#33-cơ-sở-dữ-liệu-trong-bộ-nhớ-biến-mất-khi-nào)
4. [Cơ sở dữ liệu dạng file](#34-cơ-sở-dữ-liệu-dạng-file)
5. [Không đặt mật khẩu trong code](#35-không-đặt-mật-khẩu-trong-code)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cấu trúc URL JDBC

```text
jdbc:<loại>:<chi tiết riêng của từng driver>

jdbc:h2:mem:shop                                  H2 trong bộ nhớ, tên shop
jdbc:h2:./data/shopdb                             H2 dạng file
jdbc:h2:tcp://localhost:9123/tcpdb                H2 qua mạng
jdbc:postgresql://db.example.com:5432/shop        PostgreSQL
jdbc:mysql://db.example.com:3306/shop             MySQL
```

Phần sau `jdbc:<loại>:` do từng driver tự quy định, kể cả cách truyền tùy chọn: H2 dùng dấu `;`, PostgreSQL và MySQL dùng `?key=value&...`.

---

## 3.2 Các chế độ của H2

| Chế độ | URL | Dữ liệu sống tới khi | Dùng cho |
|---|---|---|---|
| Trong bộ nhớ | `jdbc:h2:mem:tên` | Kết nối cuối cùng đóng | Test, ví dụ |
| Trong bộ nhớ, giữ lại | `jdbc:h2:mem:tên;DB_CLOSE_DELAY=-1` | JVM tắt | Test cần nhiều kết nối |
| File | `jdbc:h2:./đường/dẫn` | Xóa file | Ứng dụng nhỏ, thí nghiệm hiệu năng |
| Máy chủ TCP | `jdbc:h2:tcp://host:port/tên` | Như file | Mô phỏng cơ sở dữ liệu qua mạng, phần 04 và 05 |

---

## 3.3 Cơ sở dữ liệu trong bộ nhớ biến mất khi nào

Mỗi lần mở một kết nối mới, tạo bảng nếu chưa có, thêm một dòng, đếm số dòng, rồi đóng kết nối. Kết quả thật:

```text
mem, two connections: 1, 1
mem + DB_CLOSE_DELAY=-1: 1, 2
```

- `jdbc:h2:mem:demo`: kết nối thứ nhất đóng là cơ sở dữ liệu bị xóa, kết nối thứ hai thấy bảng mới tinh.
- Thêm `DB_CLOSE_DELAY=-1`: dữ liệu còn tới khi JVM tắt, kết nối thứ hai đếm được 2.

Đây là nguyên nhân hay gặp của lỗi "bảng không tồn tại" khi test với H2: bảng tạo bằng kết nối này, truy vấn bằng kết nối khác sau khi kết nối đầu đã đóng.

---

## 3.4 Cơ sở dữ liệu dạng file

Kết quả thật với `jdbc:h2:./data/shopdb`:

```text
file: 1, 2
  file created: data\shopdb.mv.db
```

Dữ liệu được ghi xuống file `shopdb.mv.db`, còn nguyên sau khi tắt chương trình. Đường dẫn `./` tính từ thư mục làm việc hiện tại. Nên thêm thư mục dữ liệu vào `.gitignore`.

---

## 3.5 Không đặt mật khẩu trong code

Ví dụ trong module dùng user `sa`, mật khẩu rỗng cho gọn. Ứng dụng thật lấy URL, user, mật khẩu từ biến môi trường hoặc file cấu hình không commit:

```java
String url  = System.getenv("DB_URL");
String user = System.getenv("DB_USER");
String pass = System.getenv("DB_PASSWORD");
```

Mật khẩu cơ sở dữ liệu lọt vào lịch sử Git rất khó xóa sạch. Lỡ commit thì phải đổi mật khẩu.

---

## 3.6 Câu hỏi ôn tập

1. Một URL JDBC gồm những phần nào? Phần nào do driver quy định?
2. Kể bốn chế độ của H2 và URL tương ứng.
3. Vì sao với `jdbc:h2:mem:demo` kết nối thứ hai lại đếm được 1?
4. `DB_CLOSE_DELAY=-1` làm gì?
5. H2 dạng file lưu dữ liệu ở đâu?
6. Nên lấy thông tin đăng nhập cơ sở dữ liệu từ đâu?
