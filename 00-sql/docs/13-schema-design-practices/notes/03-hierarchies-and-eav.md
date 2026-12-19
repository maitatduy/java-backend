# 3. Cây phân cấp và thuộc tính linh hoạt

## Mục lục

1. [Ba cách lưu cây](#31-ba-cách-lưu-cây)
2. [Danh sách kề](#32-danh-sách-kề)
3. [Đường dẫn vật chất hóa](#33-đường-dẫn-vật-chất-hóa)
4. [Bảng bao đóng](#34-bảng-bao-đóng)
5. [So sánh và lựa chọn](#35-so-sánh-và-lựa-chọn)
6. [Thuộc tính linh hoạt: EAV](#36-thuộc-tính-linh-hoạt-eav)
7. [Cột JSON](#37-cột-json)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Ba cách lưu cây

Danh mục có danh mục con, bình luận có trả lời, phòng ban có phòng ban con. Ví dụ dùng cây sau:

```text
Máy tính (1)
├── Phụ kiện (2)
│   ├── Chuột (5)
│   └── Bàn phím (6)
└── Màn hình (3)
Sách (4)
```

Ba câu hỏi thường gặp: con trực tiếp của một nút, **mọi** con cháu của một nút, và đường đi từ gốc tới một nút. Mỗi cách lưu trả lời các câu này với chi phí khác nhau.

---

## 3.2 Danh sách kề

**Danh sách kề**, adjacency list, là cách của bảng `category` trong bộ dữ liệu mẫu: mỗi dòng có `parent_id`.

```sql
CREATE TABLE cat (id INT PRIMARY KEY, name VARCHAR(50), parent_id INT REFERENCES cat (id));
```

- Con trực tiếp: `WHERE parent_id = ?`, đơn giản.
- Mọi con cháu, đường đi: CTE đệ quy như phần 07.
- Di chuyển cả nhánh: sửa **một** ô `parent_id`.
- Khóa ngoại đảm bảo cha tồn tại.

Từ khi các hệ quản trị đều có CTE đệ quy, danh sách kề là lựa chọn mặc định hợp lý.

---

## 3.3 Đường dẫn vật chất hóa

**Đường dẫn vật chất hóa**, materialized path, lưu đường đi từ gốc trong một cột chuỗi. Kết quả thật:

```text
> INSERT INTO cat_path VALUES (1, 'Máy tính', '/1/'), (2, 'Phụ kiện', '/1/2/'), (3, 'Màn hình', '/1/3/'), (5, 'Chuột', '/1/2/5/'), (6, 'Bàn phím', '/1/2/6/'), (4, 'Sách', '/4/')
rows affected: 6
> SELECT id, name FROM cat_path WHERE path LIKE '/1/%' ORDER BY path
ID | NAME
---+---------
1  | Máy tính
2  | Phụ kiện
5  | Chuột
6  | Bàn phím
3  | Màn hình
(5 rows)
```

Mọi con cháu bằng một `LIKE` theo tiền tố, dùng được chỉ mục như phần 09. Sắp theo `path` cho thứ tự duyệt cây. Độ sâu bằng số dấu `/`. Kết quả thật:

```text
> SELECT id, name, (LENGTH(path) - LENGTH(REPLACE(path, '/', ''))) - 1 AS depth FROM cat_path ORDER BY path
ID | NAME     | DEPTH
---+----------+------
1  | Máy tính | 1
2  | Phụ kiện | 2
5  | Chuột    | 3
6  | Bàn phím | 3
3  | Màn hình | 2
4  | Sách     | 1
(6 rows)
```

Di chuyển nhánh Phụ kiện sang dưới Sách phải sửa đường dẫn của **mọi** con cháu. Kết quả thật:

```text
> UPDATE cat_path SET path = '/4/' || SUBSTRING(path, 4) WHERE path LIKE '/1/2/%'
rows affected: 3
> SELECT id, name, path FROM cat_path ORDER BY path
ID | NAME     | PATH
---+----------+--------
1  | Máy tính | /1/
3  | Màn hình | /1/3/
4  | Sách     | /4/
2  | Phụ kiện | /4/2/
5  | Chuột    | /4/2/5/
6  | Bàn phím | /4/2/6/
(6 rows)
```

Không có khóa ngoại kiểm tra đường dẫn: chuỗi `'/9/2/'` với nút 9 không tồn tại vẫn lưu được. Dấu `/` ở cuối quan trọng: thiếu nó, `LIKE '/1%'` khớp cả `/10/`, `/12/`. PostgreSQL có kiểu `ltree` riêng cho cách này.

---

## 3.4 Bảng bao đóng

**Bảng bao đóng**, closure table, lưu **mọi** cặp tổ tiên và con cháu cùng khoảng cách, kể cả cặp một nút với chính nó. Tạo từ danh sách kề bằng CTE đệ quy. Kết quả thật:

```text
> INSERT INTO cat_closure WITH RECURSIVE t (ancestor, descendant, depth) AS (SELECT id, id, 0 FROM cat UNION ALL SELECT t.ancestor, c.id, t.depth + 1 FROM t JOIN cat c ON c.parent_id = t.descendant) SELECT * FROM t
rows affected: 12
```

Sáu nút sinh ra 12 dòng. Mọi con cháu của Máy tính là một phép nối đơn giản. Kết quả thật:

```text
> SELECT c.name, cc.depth FROM cat_closure cc JOIN cat c ON c.id = cc.descendant WHERE cc.ancestor = 1 AND cc.depth > 0 ORDER BY cc.depth, c.name
NAME     | DEPTH
---------+------
Màn hình | 1
Phụ kiện | 1
Bàn phím | 2
Chuột    | 2
(4 rows)
```

Đường đi từ gốc tới Chuột, theo chiều ngược lại:

```text
> SELECT c.name FROM cat_closure cc JOIN cat c ON c.id = cc.ancestor WHERE cc.descendant = 5 ORDER BY cc.depth DESC
NAME
--------
Máy tính
Phụ kiện
Chuột
(3 rows)
```

Đổi lại, bảng bao đóng có thể rất lớn với cây sâu, và thêm hay di chuyển nút phải cập nhật nhiều dòng trong bảng bao đóng.

---

## 3.5 So sánh và lựa chọn

| | Danh sách kề | Đường dẫn | Bảng bao đóng |
|---|---|---|---|
| Con trực tiếp | Dễ | `LIKE` và lọc độ sâu | `depth = 1` |
| Mọi con cháu | CTE đệ quy | `LIKE 'tiền tố%'` | Một phép nối |
| Đường đi từ gốc | CTE đệ quy | Đọc từ chuỗi | Một phép nối |
| Di chuyển nhánh | Sửa 1 ô | Sửa mọi con cháu | Xóa và thêm nhiều dòng |
| Khóa ngoại bảo vệ | Có | Không | Có |
| Dung lượng thêm | Không | Một cột | Bảng riêng, có thể lớn |

Gợi ý: bắt đầu bằng danh sách kề. Chuyển sang cách khác khi đo thấy truy vấn con cháu là nút cổ chai và cây ít thay đổi. Có thể kết hợp: danh sách kề làm nguồn chính, thêm cột `path` để đọc nhanh.

---

## 3.6 Thuộc tính linh hoạt: EAV

Bàn phím có loại switch, chuột có DPI, màn hình có kích thước. Thêm cột cho mọi thuộc tính của mọi loại sản phẩm là không khả thi. Một giải pháp là **EAV**, entity attribute value: mỗi thuộc tính một dòng.

```sql
CREATE TABLE attr (product_id INT NOT NULL, name VARCHAR(30) NOT NULL, val VARCHAR(100),
                   PRIMARY KEY (product_id, name));
```

Đọc lại thành dạng bảng cần gộp có điều kiện như phần 05. Kết quả thật:

```text
> SELECT product_id, MAX(CASE WHEN name = 'color' THEN val END) AS color, MAX(CASE WHEN name = 'wireless' THEN val END) AS wireless, MAX(CASE WHEN name = 'dpi' THEN val END) AS dpi FROM attr GROUP BY product_id ORDER BY product_id
PRODUCT_ID | COLOR | WIRELESS | DPI
-----------+-------+----------+-----
1          | đen   | false    | NULL
2          | trắng | true     | 1600
3          | đen   | NULL     | NULL
(3 rows)
```

Vấn đề bắt đầu khi lọc. Tìm chuột DPI lớn hơn 800, kể cả chuột 12000 DPI mới thêm. Kết quả thật:

```text
> SELECT product_id, val FROM attr WHERE name = 'dpi' AND val > '800' ORDER BY product_id
PRODUCT_ID | VAL
-----------+----
(0 rows)
```

Không ra gì, vì `val` là chuỗi: `'1600' < '800'` khi so từng ký tự, `'1'` nhỏ hơn `'8'`. Và không gì ngăn tên thuộc tính viết sai. Kết quả thật:

```text
> INSERT INTO attr VALUES (5, 'colour', 'đỏ')
rows affected: 1
> SELECT DISTINCT name FROM attr ORDER BY name
NAME
---------
color
colour
dpi
size_inch
switch
wireless
(6 rows)
```

Nhược điểm của EAV:

- Mất kiểu dữ liệu: mọi giá trị là chuỗi.
- Mất ràng buộc: không `NOT NULL`, `CHECK`, khóa ngoại cho từng thuộc tính.
- Truy vấn dài và chậm: mỗi điều kiện trên một thuộc tính là một lần nối hoặc gộp.
- Tên thuộc tính tự do, dễ trùng, dễ sai chính tả.

EAV hợp với thuộc tính **chỉ để hiển thị**, do người dùng tự định nghĩa, ít khi lọc.

---

## 3.7 Cột JSON

Cách hiện đại hơn là cột JSON. Kết quả thật trên H2:

```text
> INSERT INTO product_j VALUES (1, 'Bàn phím', JSON '{"color":"đen","switch":"blue","wireless":false}'), (2, 'Chuột', JSON '{"color":"trắng","dpi":1600,"wireless":true}')
rows affected: 2
> SELECT id, name, CAST(attrs AS VARCHAR) AS attrs FROM product_j ORDER BY id
ID | NAME     | ATTRS
---+----------+-------------------------------------------------
1  | Bàn phím | {"color":"đen","switch":"blue","wireless":false}
2  | Chuột    | {"color":"trắng","dpi":1600,"wireless":true}
(2 rows)
> INSERT INTO product_j VALUES (3, 'Lỗi', JSON '{"color": đen}')
ERROR 22018: Data conversion error converting "{""color"": đen}"
```

JSON giữ được kiểu số và đúng sai, `1600` là số. Cơ sở dữ liệu từ chối JSON sai cú pháp. Một dòng chứa mọi thuộc tính, không cần gộp.

Khả năng truy vấn khác nhau nhiều giữa các hệ. H2 2.4.240 báo `Function "JSON_VALUE" not found`, mã `90022`, nên gần như chỉ lưu và đọc nguyên khối. PostgreSQL có kiểu `JSONB` với toán tử `->>`, `@>` và chỉ mục GIN. MySQL 8 có `JSON_EXTRACT` và chỉ mục trên cột tính toán từ JSON.

Quy tắc chung cho cả EAV và JSON: thuộc tính nào **dùng để lọc, nối, ràng buộc thường xuyên** thì đưa thành cột thật. Phần còn lại mới để linh hoạt.

---

## 3.8 Câu hỏi ôn tập

1. Ba câu hỏi thường gặp trên cây là gì? Danh sách kề trả lời chúng thế nào?
2. Vì sao đường dẫn nên có dấu `/` ở cuối? Di chuyển một nhánh tốn gì?
3. Bảng bao đóng lưu gì? Vì sao cây 6 nút cho 12 dòng?
4. Khi nào nên chuyển từ danh sách kề sang cách khác?
5. Vì sao `val > '800'` không tìm được chuột 1600 DPI trong bảng EAV?
6. So sánh EAV và cột JSON. Thuộc tính nào nên là cột thật?
