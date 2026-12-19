# 3. Tự nối và tích Descartes

## Mục lục

1. [Tự nối: bảng nối với chính nó](#31-tự-nối-bảng-nối-với-chính-nó)
2. [Ghép cặp trong cùng một bảng](#32-ghép-cặp-trong-cùng-một-bảng)
3. [CROSS JOIN](#33-cross-join)
4. [Cú pháp nối kiểu cũ](#34-cú-pháp-nối-kiểu-cũ)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Tự nối: bảng nối với chính nó

Bảng `category` có cột `parent_id` trỏ về chính bảng `category`. Muốn hiển thị tên danh mục cha, nối bảng với chính nó, dùng **hai bí danh** như thể có hai bảng:

```sql
SELECT child.name AS category, parent.name AS parent
FROM category child
LEFT JOIN category parent ON parent.id = child.parent_id
ORDER BY child.id;
```

Kết quả thật:

```text
CATEGORY | PARENT
---------+---------
Máy tính | NULL
Phụ kiện | Máy tính
Màn hình | Máy tính
Sách     | NULL
(4 rows)
```

`LEFT JOIN` để giữ danh mục gốc không có cha. Bí danh nói rõ vai trò của mỗi bản sao: `child` và `parent` dễ đọc hơn `c1` và `c2`.

Tự nối chỉ lên được **một tầng** mỗi lần. Cây sâu bao nhiêu tầng thì phải nối bấy nhiêu lần, hoặc dùng CTE đệ quy ở phần 07. Phần 13 bàn các cách lưu cây khác.

Các quan hệ tự trỏ thường gặp: nhân viên và người quản lý, bình luận và bình luận cha, người dùng giới thiệu người dùng.

---

## 3.2 Ghép cặp trong cùng một bảng

Tìm các cặp khách hàng cùng thành phố. Kết quả thật:

```text
> SELECT a.name AS a, b.name AS b, a.city FROM customer a JOIN customer b ON a.city = b.city AND a.id < b.id
A  | B   | CITY
---+-----+-------
An | Chi | Hà Nội
(1 row)
```

Điều kiện `a.id < b.id` loại hai loại cặp thừa:

| Điều kiện thêm | Cặp sinh ra |
|---|---|
| Không có | An An, An Chi, Chi An, Chi Chi, Bình Bình, Hà Hà |
| `a.id <> b.id` | An Chi, Chi An |
| `a.id < b.id` | An Chi |

Dũng không có thành phố, `NULL = NULL` không đúng, nên không ghép với ai.

Mẫu này dùng để tìm dữ liệu trùng lặp, ví dụ hai khách cùng số điện thoại nhưng khác mã.

---

## 3.3 CROSS JOIN

`CROSS JOIN` ghép **mọi** dòng bên trái với **mọi** dòng bên phải, không có điều kiện. Kết quả gọi là tích Descartes. Hai kích cỡ nhân ba màu ra sáu biến thể sản phẩm. Kết quả thật:

```text
> SELECT s.size, c.color FROM (VALUES ('S'), ('M')) s(size) CROSS JOIN (VALUES ('Đen'), ('Trắng'), ('Xanh')) c(color) ORDER BY s.size DESC, c.color
SIZE | COLOR
-----+------
S    | Trắng
S    | Xanh
S    | Đen
M    | Trắng
M    | Xanh
M    | Đen
(6 rows)
```

`VALUES (...) s(size)` tạo một bảng tạm ngay trong câu lệnh. Đen đứng sau Xanh do quy tắc so sánh mặc định như phần 04.

Công dụng thật của `CROSS JOIN`: sinh tổ hợp, tạo khung báo cáo đủ mọi ngày nhân mọi cửa hàng để rồi `LEFT JOIN` số liệu vào, sinh dữ liệu thử. Ngoài các trường hợp đó, tích Descartes thường là **lỗi**: số dòng là tích của hai bảng, 1.000 khách nhân 10.000 sản phẩm thành 10 triệu dòng.

---

## 3.4 Cú pháp nối kiểu cũ

Trước chuẩn SQL-92, phép nối viết bằng dấu phẩy và điều kiện nằm trong `WHERE`. Kết quả thật:

```text
> SELECT p.name, c.name FROM product p, category c WHERE c.id = p.category_id AND p.price > 1000000
NAME        | NAME
------------+---------
Màn hình 24 | Màn hình
(1 row)
```

Vẫn chạy đúng, nhưng điều kiện nối lẫn với điều kiện lọc. Quên điều kiện nối là thành tích Descartes mà không ai để ý. Kết quả thật:

```text
> SELECT COUNT(*) AS n FROM customer, product
N
--
30
(1 row)
```

5 khách nhân 6 sản phẩm. Với cú pháp `JOIN ... ON`, thiếu `ON` thì báo lỗi cú pháp ngay. Code mới nên dùng `JOIN ... ON`, nhưng cần đọc được kiểu cũ vì còn nhiều trong hệ thống lâu đời.

---

## 3.5 Câu hỏi ôn tập

1. Tự nối là gì? Vì sao cần hai bí danh?
2. Tự nối lấy được danh mục ông nội không? Cần làm gì?
3. Trong truy vấn ghép cặp, vì sao dùng `a.id < b.id` mà không dùng `a.id <> b.id`?
4. `CROSS JOIN` hữu ích khi nào? Khi nào là lỗi?
5. Bảng 1.000 dòng tích Descartes với bảng 10.000 dòng ra bao nhiêu dòng?
6. Vì sao cú pháp `JOIN ... ON` an toàn hơn cú pháp dấu phẩy?
