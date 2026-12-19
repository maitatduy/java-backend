# 1. JDBC là gì

## Mục lục

1. [Vấn đề cần giải](#11-vấn-đề-cần-giải)
2. [JDBC là một bộ interface](#12-jdbc-là-một-bộ-interface)
3. [JDBC trong hệ sinh thái Java backend](#13-jdbc-trong-hệ-sinh-thái-java-backend)
4. [Vì sao vẫn nên học JDBC thuần](#14-vì-sao-vẫn-nên-học-jdbc-thuần)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề cần giải

Ứng dụng backend gần như luôn cần lưu dữ liệu: người dùng, đơn hàng, sản phẩm. Dữ liệu nằm trong cơ sở dữ liệu quan hệ như MySQL, PostgreSQL, Oracle, SQL Server. Mỗi hệ có giao thức mạng riêng.

Nếu không có chuẩn chung, code Java phải viết riêng cho từng hệ, đổi cơ sở dữ liệu là viết lại phần truy cập dữ liệu.

---

## 1.2 JDBC là một bộ interface

JDBC, Java Database Connectivity, là bộ **interface** chuẩn trong package `java.sql`, có sẵn trong JDK. Code của bạn chỉ gọi các interface này:

```java
Connection conn = DriverManager.getConnection(url, user, password);
Statement st = conn.createStatement();
ResultSet rs = st.executeQuery("SELECT ...");
```

Phần cài đặt thật nằm trong **driver**, một file jar do nhà cung cấp cơ sở dữ liệu phát hành. Kết quả thật khi in class của đối tượng `Connection` với H2:

```text
connection class: org.h2.jdbc.JdbcConnection
```

Biến có kiểu `Connection`, nhưng object thật là class của H2. Đổi sang PostgreSQL thì đổi driver và URL, code gọi `Connection`, `Statement`, `ResultSet` giữ nguyên.

| Thành phần | Ai cung cấp | Ở đâu |
|---|---|---|
| Interface `Connection`, `Statement`, `ResultSet` | JDK | `java.sql` |
| Class cài đặt các interface đó | Nhà cung cấp cơ sở dữ liệu | File jar driver |
| Câu SQL | Bạn | Chuỗi trong code |

Lưu ý: JDBC chuẩn hóa **cách gửi** SQL, không chuẩn hóa **bản thân** SQL. Cú pháp phân trang, kiểu dữ liệu, hàm ngày giờ vẫn khác nhau giữa các hệ.

---

## 1.3 JDBC trong hệ sinh thái Java backend

```text
┌──────────────────────────────────────┐
│ Spring Data JPA                       │
├──────────────────────────────────────┤
│ JPA, Hibernate        Spring JDBC     │
├──────────────────────────────────────┤
│ JDBC: Connection, PreparedStatement   │  ◄─ module này
├──────────────────────────────────────┤
│ Driver: H2, MySQL, PostgreSQL         │
├──────────────────────────────────────┤
│ Cơ sở dữ liệu                         │
└──────────────────────────────────────┘
```

Mọi công cụ truy cập dữ liệu quan hệ phổ biến trong Java đều chạy trên JDBC. Hibernate sinh SQL rồi gửi qua JDBC. Connection pool như HikariCP quản lý các đối tượng `Connection` của JDBC.

---

## 1.4 Vì sao vẫn nên học JDBC thuần

Trong dự án thật bạn thường dùng framework. Nhưng các lỗi khó nhất đều nằm ở tầng JDBC:

| Hiện tượng trong ứng dụng | Nguyên nhân ở tầng JDBC | Phần học |
|---|---|---|
| Đăng nhập được với mật khẩu sai | Ghép chuỗi SQL, bị SQL injection | 02 |
| Chuyển tiền xong mất tiền | Không dùng giao dịch | 03 |
| Tồn kho âm, bán quá số lượng | Mất cập nhật khi nhiều request đồng thời | 03 |
| Trang chậm khi dữ liệu tăng | Truy vấn N+1, không dùng batch | 04 |
| Ứng dụng treo sau vài phút | Rò rỉ kết nối, pool cạn | 05 |
| Tiền bị lệch vài đồng | Dùng `double` cho tiền | 06 |

Hiểu JDBC giúp đọc được log lỗi của framework và biết framework đang làm gì thay bạn.

---

## 1.5 Câu hỏi ôn tập

1. JDBC giải quyết vấn đề gì?
2. Vì sao nói JDBC là bộ interface? Phần cài đặt nằm ở đâu?
3. Đổi từ H2 sang PostgreSQL cần đổi những gì?
4. JDBC có làm cho câu SQL chạy giống nhau trên mọi cơ sở dữ liệu không?
5. Hibernate và HikariCP liên quan gì tới JDBC?
6. Kể ba lỗi thường gặp trong ứng dụng có nguyên nhân ở tầng JDBC.
