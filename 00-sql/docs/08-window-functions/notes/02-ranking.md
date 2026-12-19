# 2. Xếp hạng

## Mục lục

1. [Bốn hàm xếp hạng](#21-bốn-hàm-xếp-hạng)
2. [Khác nhau ở chỗ đồng hạng](#22-khác-nhau-ở-chỗ-đồng-hạng)
3. [ROW_NUMBER cần thứ tự xác định](#23-row_number-cần-thứ-tự-xác-định)
4. [Xếp hạng trong từng nhóm](#24-xếp-hạng-trong-từng-nhóm)
5. [Chọn hàm theo câu hỏi](#25-chọn-hàm-theo-câu-hỏi)
6. [NTILE và PERCENT_RANK](#26-ntile-và-percent_rank)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Bốn hàm xếp hạng

Hàm xếp hạng **bắt buộc** có `ORDER BY` trong `OVER`: phải biết thứ tự thì mới đánh số được. Bảng điểm năm học sinh, B và C cùng 85 điểm. Kết quả thật:

```text
> SELECT student, pts, ROW_NUMBER() OVER (ORDER BY pts DESC) AS rn, RANK() OVER (ORDER BY pts DESC) AS rnk, DENSE_RANK() OVER (ORDER BY pts DESC) AS drnk, NTILE(2) OVER (ORDER BY pts DESC) AS half FROM score ORDER BY pts DESC, student
STUDENT | PTS | RN | RNK | DRNK | HALF
--------+-----+----+-----+------+-----
A       | 90  | 1  | 1   | 1    | 1
B       | 85  | 2  | 2   | 2    | 1
C       | 85  | 3  | 2   | 2    | 1
D       | 80  | 4  | 4   | 3    | 2
E       | 70  | 5  | 5   | 4    | 2
(5 rows)
```

---

## 2.2 Khác nhau ở chỗ đồng hạng

| Hàm | B và C cùng điểm | D sau đó | Dùng cho |
|---|---|---|---|
| `ROW_NUMBER` | 2 và 3, chọn tùy ý | 4 | Đánh số duy nhất, lấy đúng N dòng |
| `RANK` | Cùng 2 | **4**, nhảy qua 3 | Xếp hạng thi đấu: hai người đồng hạng nhì thì không có hạng ba |
| `DENSE_RANK` | Cùng 2 | **3**, không nhảy | Đếm mức giá trị khác nhau: điểm cao thứ ba là bao nhiêu |
| `NTILE(n)` | Chia đều thành `n` nhóm | | Chia tứ phân vị, nhóm khách hàng |

Ba hàm đầu chỉ khác nhau khi có giá trị bằng nhau. Dữ liệu thử không có đồng hạng thì cả ba cho cùng kết quả, và lỗi chọn sai hàm chỉ lộ ra khi dữ liệu thật có đồng hạng.

---

## 2.3 ROW_NUMBER cần thứ tự xác định

B và C cùng điểm, `ROW_NUMBER` phải cho một người số 2, người kia số 3. Ai nhận số nào là **tùy ý**: hệ quản trị không hứa gì, có thể đổi giữa các lần chạy hoặc sau khi dữ liệu thay đổi. Đó là cùng vấn đề phân trang ở phần 04.

Thêm cột phân biệt vào cuối `ORDER BY` để thứ tự xác định. Kết quả thật:

```text
> SELECT student, pts, ROW_NUMBER() OVER (ORDER BY pts DESC, student) AS rn FROM score ORDER BY rn
STUDENT | PTS | RN
--------+-----+---
A       | 90  | 1
B       | 85  | 2
C       | 85  | 3
D       | 80  | 4
E       | 70  | 5
(5 rows)
```

Giờ B luôn trước C. Trong bảng thật, cột phân biệt thường là khóa chính.

---

## 2.4 Xếp hạng trong từng nhóm

`PARTITION BY` làm việc đánh số bắt đầu lại từ 1 ở mỗi nhóm. Kết quả thật:

```text
> SELECT name, category_id, price, ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC) AS rn FROM product ORDER BY category_id NULLS LAST, rn
NAME        | CATEGORY_ID | PRICE      | RN
------------+-------------+------------+---
Tai nghe    | 2           | 750000.00  | 1
Bàn phím    | 2           | 450000.00  | 2
Chuột       | 2           | 180000.00  | 3
Màn hình 24 | 3           | 3200000.00 | 1
Sách SQL    | 4           | 220000.00  | 1
Cáp HDMI    | NULL        | 90000.00   | 1
(6 rows)
```

Lọc `rn = 1` là có sản phẩm đắt nhất mỗi danh mục, cách thứ hai sau truy vấn con tương quan ở phần 07. Ghi chú 4 dùng mẫu này cho top N mỗi nhóm.

---

## 2.5 Chọn hàm theo câu hỏi

Lấy hai học sinh điểm cao nhất, lọc ở câu ngoài như ghi chú 1. Kết quả thật:

```text
> SELECT * FROM (SELECT student, pts, RANK() OVER (ORDER BY pts DESC) AS r FROM score) t WHERE r <= 2
STUDENT | PTS | R
--------+-----+--
A       | 90  | 1
B       | 85  | 2
C       | 85  | 2
(3 rows)
> SELECT * FROM (SELECT student, pts, ROW_NUMBER() OVER (ORDER BY pts DESC, student) AS r FROM score) t WHERE r <= 2
STUDENT | PTS | R
--------+-----+--
A       | 90  | 1
B       | 85  | 2
(2 rows)
```

| Câu hỏi | Hàm | Kết quả |
|---|---|---|
| Đúng 2 người, ví dụ chỉ có 2 suất | `ROW_NUMBER` | A, B. C bị loại theo luật phân xử phụ |
| Những người đạt hạng 1 và 2 | `RANK` | A, B, C. Có thể nhiều hơn 2 |
| Những người có hai mức điểm cao nhất | `DENSE_RANK` | A, B, C. Kể cả khi có nhiều người 85 |

`RANK() ... <= N` tương đương `FETCH FIRST N ROWS WITH TIES` ở phần 04, nhưng hoạt động được trong từng nhóm.

---

## 2.6 NTILE và PERCENT_RANK

Kết quả thật:

```text
> SELECT student, pts, NTILE(3) OVER (ORDER BY pts DESC, student) AS g, ROUND(PERCENT_RANK() OVER (ORDER BY pts), 2) AS pr FROM score ORDER BY pts DESC, student
STUDENT | PTS | G | PR
--------+-----+---+-----
A       | 90  | 1 | 1.0
B       | 85  | 1 | 0.5
C       | 85  | 2 | 0.5
D       | 80  | 2 | 0.25
E       | 70  | 3 | 0.0
(5 rows)
```

`NTILE(3)` chia năm dòng thành ba nhóm 2, 2, 1: các nhóm đầu nhận thêm khi chia không hết. Nó chia theo **số dòng**, nên B và C cùng điểm vẫn có thể rơi vào hai nhóm khác nhau.

`PERCENT_RANK` cho vị trí tương đối từ 0 tới 1, tính bằng `(RANK - 1) / (số dòng - 1)`. D có 0.25 nghĩa là điểm của D cao hơn 25 phần trăm số người còn lại.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao hàm xếp hạng bắt buộc có `ORDER BY` trong `OVER`?
2. Với điểm 90, 85, 85, 80, cho kết quả của `ROW_NUMBER`, `RANK`, `DENSE_RANK`.
3. Vì sao `ROW_NUMBER` cần thứ tự xác định? Sửa thế nào?
4. Lấy đúng 3 sản phẩm rẻ nhất mỗi danh mục, dùng hàm nào?
5. `RANK() <= 2` trả nhiều hơn 2 dòng khi nào?
6. `NTILE(4)` trên 10 dòng chia thành các nhóm bao nhiêu dòng?
