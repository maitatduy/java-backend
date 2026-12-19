# 3. Công cụ và H2

## Mục lục

1. [Vì sao chọn H2 để học](#31-vì-sao-chọn-h2-để-học)
2. [Lấy file jar của H2](#32-lấy-file-jar-của-h2)
3. [Chạy câu SQL bằng Shell](#33-chạy-câu-sql-bằng-shell)
4. [Cơ sở dữ liệu trong bộ nhớ và dạng file](#34-cơ-sở-dữ-liệu-trong-bộ-nhớ-và-dạng-file)
5. [Console trên trình duyệt](#35-console-trên-trình-duyệt)
6. [Chạy file script](#36-chạy-file-script)
7. [Chế độ tương thích](#37-chế-độ-tương-thích)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao chọn H2 để học

| Tiêu chí | H2 | PostgreSQL, MySQL |
|---|---|---|
| Cài đặt | Một file jar | Cài dịch vụ hoặc chạy Docker |
| Khởi động | Tức thì, có thể chỉ trong bộ nhớ | Có tiến trình chạy nền |
| Làm lại từ đầu | Tắt là mất, chạy lại script | Phải xóa dữ liệu thủ công |
| Dùng trong dự án thật | Chủ yếu cho test | Chạy sản phẩm thật |

H2 hỗ trợ phần lớn SQL chuẩn: ràng buộc, khóa ngoại, `JOIN`, truy vấn con, CTE đệ quy, hàm cửa sổ, chỉ mục, giao dịch. Mọi kết quả trong module này đều chạy thật trên **H2 2.4.240**.

Khi chuyển sang hệ thật, phần lớn câu SQL giữ nguyên. Các chỗ khác biệt được ghi rõ ở từng phần.

---

## 3.2 Lấy file jar của H2

H2 phát hành trên Maven Central với tọa độ:

```text
groupId:    com.h2database
artifactId: h2
version:    2.4.240
```

Có hai cách lấy:

1. Tải file `h2-2.4.240.jar` từ trang Maven Central hoặc trang chủ H2, đặt vào một thư mục làm việc.
2. Thêm dependency vào dự án Maven hoặc Gradle, rồi lấy jar trong kho cục bộ.

Kiểm tra phiên bản bằng hàm `H2VERSION()`. Kết quả thật:

```text
H2VERSION()
2.4.240
(1 row, 562 ms)
```

---

## 3.3 Chạy câu SQL bằng Shell

H2 có công cụ dòng lệnh `org.h2.tools.Shell`. Tham số `-sql` chạy câu lệnh rồi thoát:

```text
java -cp h2-2.4.240.jar org.h2.tools.Shell -url jdbc:h2:mem:x -user sa -sql "SELECT 1 + 1 AS two"
```

Kết quả thật:

```text
TWO
2
(1 row, 1579 ms)
```

Bỏ tham số `-sql` thì Shell mở chế độ tương tác: gõ từng câu, kết thúc bằng `;`, gõ `quit` để thoát.

| Tham số | Ý nghĩa |
|---|---|
| `-url` | URL cơ sở dữ liệu, bắt đầu bằng `jdbc:h2:` |
| `-user`, `-password` | Tài khoản, mặc định H2 dùng `sa` và mật khẩu rỗng |
| `-sql` | Câu lệnh chạy rồi thoát, nhiều câu cách nhau bằng `;` |

Trên cửa sổ dòng lệnh Windows, chữ tiếng Việt truyền qua tham số `-sql` có thể bị hiển thị sai. Khi cần dữ liệu tiếng Việt, viết câu lệnh vào file script UTF-8 và nạp bằng `RUNSCRIPT`, mục 3.6.

---

## 3.4 Cơ sở dữ liệu trong bộ nhớ và dạng file

| URL | Dữ liệu nằm ở | Sống tới khi |
|---|---|---|
| `jdbc:h2:mem:shop` | RAM | Kết nối cuối cùng đóng |
| `jdbc:h2:mem:shop;DB_CLOSE_DELAY=-1` | RAM | Tiến trình Java tắt |
| `jdbc:h2:./data/shop` | File `data/shop.mv.db` | Bạn xóa file |

Thí nghiệm: nạp bộ dữ liệu mẫu vào cơ sở dữ liệu dạng file bằng một lần chạy Shell, rồi đọc bằng một lần chạy **khác**. Kết quả thật:

```text
(Update count: 11, 2502 ms)
COUNT(*)
6
(1 row, 245 ms)
```

Thư mục `data` chứa file `shop.mv.db`. Cùng câu `SELECT` trên URL `jdbc:h2:mem:shop` thì báo lỗi, vì mỗi lần chạy Shell là một tiến trình mới với bộ nhớ trống:

```text
Table "ORDERS" not found (this database is empty)
```

Khi học, dùng bộ nhớ để mỗi lần chạy bắt đầu sạch. Khi muốn giữ dữ liệu giữa các lần mở, dùng file. Thêm thư mục `data` vào `.gitignore`.

---

## 3.5 Console trên trình duyệt

H2 có giao diện web để gõ SQL và xem kết quả dạng bảng:

```text
java -cp h2-2.4.240.jar org.h2.tools.Server -web -webPort 8082
```

Kết quả thật, địa chỉ máy được thay bằng `localhost`:

```text
Web Console server running at http://localhost:8082 (only local connections)
```

Mở địa chỉ đó, nhập URL JDBC, tài khoản `sa`, mật khẩu rỗng, bấm Connect. Chạy `java -jar h2-2.4.240.jar` cũng khởi động Console và tự mở trình duyệt.

Các công cụ khác dùng được với mọi hệ quản trị qua JDBC: cửa sổ Database của IntelliJ IDEA, DBeaver. Chúng cần cùng ba thông tin: URL, tài khoản, mật khẩu.

---

## 3.6 Chạy file script

Viết các câu SQL vào file `.sql`, mỗi câu kết thúc bằng `;`, rồi nạp bằng lệnh `RUNSCRIPT` của H2:

```sql
RUNSCRIPT FROM 'shop.sql';
```

Đường dẫn tính từ thư mục đang chạy lệnh `java`. Đây là cách module dùng để nạp bộ dữ liệu mẫu trước mỗi thí nghiệm.

H2 cũng có công cụ `org.h2.tools.RunScript` chạy file từ dòng lệnh:

```text
java -cp h2-2.4.240.jar org.h2.tools.RunScript -url jdbc:h2:./data/shop -user sa -script shop.sql -showResults
```

Với `-showResults`, RunScript in từng câu lệnh kèm kết quả dạng `--> 1 a`, khá khó đọc. Vì vậy các kết quả trong module được in bằng một chương trình Java nhỏ chạy từng câu qua JDBC, theo dạng:

```text
> SELECT ...
CỘT 1 | CỘT 2
------+------
...
(n rows)
```

Dòng bắt đầu bằng `>` là câu lệnh, các dòng sau là kết quả. Câu lệnh sửa dữ liệu in `rows affected: n`. Câu lệnh lỗi in `ERROR` kèm mã SQLState năm ký tự.

---

## 3.7 Chế độ tương thích

Thêm `MODE=` vào URL để H2 bắt chước cú pháp của hệ khác:

```text
jdbc:h2:mem:shop;MODE=MySQL
jdbc:h2:mem:shop;MODE=PostgreSQL
```

Chế độ tương thích giúp test chạy gần giống hệ thật, nhưng **không** biến H2 thành MySQL hay PostgreSQL. Bộ tối ưu, cách khóa, nhiều hàm vẫn là của H2. Muốn chắc chắn câu SQL chạy đúng trên hệ thật, phải chạy trên hệ thật.

---

## 3.8 Câu hỏi ôn tập

1. Kể hai ưu điểm của H2 khi học SQL và một hạn chế.
2. Tham số `-sql` của Shell làm gì? Bỏ nó đi thì sao?
3. Ba URL `jdbc:h2:mem:a`, `jdbc:h2:mem:a;DB_CLOSE_DELAY=-1`, `jdbc:h2:./data/a` khác nhau thế nào?
4. Vì sao chạy Shell hai lần trên cùng URL `mem` thì lần sau không thấy bảng?
5. Đường dẫn trong `RUNSCRIPT FROM` tính từ đâu?
6. `MODE=MySQL` có làm H2 chạy giống hệt MySQL không?
