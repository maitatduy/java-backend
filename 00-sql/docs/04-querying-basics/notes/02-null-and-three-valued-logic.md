# 2. NULL và logic ba trị

## Mục lục

1. [NULL nghĩa là gì](#21-null-nghĩa-là-gì)
2. [NULL trong phép tính và so sánh](#22-null-trong-phép-tính-và-so-sánh)
3. [Bảng chân trị ba giá trị](#23-bảng-chân-trị-ba-giá-trị)
4. [WHERE chỉ giữ dòng TRUE](#24-where-chỉ-giữ-dòng-true)
5. [Khác với một giá trị: bỏ sót NULL](#25-khác-với-một-giá-trị-bỏ-sót-null)
6. [COALESCE và NULLIF](#26-coalesce-và-nullif)
7. [NULL trong IN và NOT IN](#27-null-trong-in-và-not-in)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 NULL nghĩa là gì

`NULL` là **không có giá trị** hoặc **không biết**. Nó không phải số 0, không phải chuỗi rỗng, không phải `FALSE`.

| Giá trị | Nghĩa |
|---|---|
| `city = 'Hà Nội'` | Biết, ở Hà Nội |
| `city = ''` | Biết, thành phố là chuỗi rỗng, thường là dữ liệu bẩn |
| `city IS NULL` | Không biết khách ở đâu |

Dũng trong bộ dữ liệu mẫu có `city` rỗng. Mọi câu hỏi về thành phố của Dũng đều có câu trả lời "không biết".

---

## 2.2 NULL trong phép tính và so sánh

Kết quả thật:

```text
> SELECT NULL = NULL AS eq, NULL <> NULL AS ne, NULL IS NULL AS is_null, 1 + NULL AS plus, 'a' || NULL AS concat_op, CONCAT('a', NULL) AS concat_fn
EQ   | NE   | IS_NULL | PLUS | CONCAT_OP | CONCAT_FN
-----+------+---------+------+-----------+----------
NULL | NULL | true    | NULL | NULL      | a
(1 row)
```

| Biểu thức | Kết quả | Vì sao |
|---|---|---|
| `NULL = NULL` | `NULL` | Hai giá trị không biết, không biết có bằng nhau không |
| `NULL <> NULL` | `NULL` | Tương tự |
| `NULL IS NULL` | `TRUE` | `IS NULL` là cách duy nhất kiểm tra rỗng |
| `1 + NULL` | `NULL` | Cộng với không biết ra không biết |
| `'a' \|\| NULL` | `NULL` | Toán tử nối chuẩn lan truyền `NULL` |
| `CONCAT('a', NULL)` | `a` | Hàm `CONCAT` bỏ qua `NULL` |

Quy tắc chung: hầu hết phép toán có một vế `NULL` thì ra `NULL`. Ngoại lệ là các hàm được thiết kế để xử lý `NULL` như `CONCAT`, `COALESCE`, và các hàm gộp như `SUM`, phần 05.

---

## 2.3 Bảng chân trị ba giá trị

SQL dùng logic ba trị: `TRUE`, `FALSE` và `UNKNOWN`, hiển thị là `NULL`. Kết quả thật:

```text
> SELECT TRUE AND NULL AS t_and, FALSE AND NULL AS f_and, TRUE OR NULL AS t_or, FALSE OR NULL AS f_or, NOT CAST(NULL AS BOOLEAN) AS not_null
T_AND | F_AND | T_OR | F_OR | NOT_NULL
------+-------+------+------+---------
NULL  | false | true | NULL | NULL
(1 row)
```

| `AND` | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | FALSE | UNKNOWN |
| **FALSE** | FALSE | FALSE | FALSE |
| **UNKNOWN** | UNKNOWN | FALSE | UNKNOWN |

| `OR` | TRUE | FALSE | UNKNOWN |
|---|---|---|---|
| **TRUE** | TRUE | TRUE | TRUE |
| **FALSE** | TRUE | FALSE | UNKNOWN |
| **UNKNOWN** | TRUE | UNKNOWN | UNKNOWN |

Cách nhớ: thay `UNKNOWN` bằng "có thể đúng, có thể sai". `FALSE AND x` luôn sai dù `x` là gì, nên kết quả biết chắc là `FALSE`. `TRUE OR x` luôn đúng. Các trường hợp còn lại phụ thuộc `x` nên vẫn không biết. `NOT UNKNOWN` vẫn là `UNKNOWN`.

---

## 2.4 WHERE chỉ giữ dòng TRUE

`WHERE` giữ dòng khi điều kiện là `TRUE`, loại dòng khi điều kiện là `FALSE` **hoặc** `UNKNOWN`. Kết quả thật:

```text
> SELECT CASE WHEN NULL = NULL THEN 'bằng' ELSE 'không bằng' END AS r
R
----------
không bằng
(1 row)
```

`CASE WHEN` cũng chỉ chọn nhánh khi điều kiện `TRUE`. `NULL = NULL` là `UNKNOWN` nên rơi xuống `ELSE`.

Hệ quả: `WHERE city = NULL` không bao giờ trả dòng nào, kể cả dòng có `city` rỗng. Đó là lý do phải viết `IS NULL`. Ngược lại, `CHECK` cho qua `UNKNOWN`, phần 02. `WHERE` và `CHECK` xử lý `UNKNOWN` theo hai hướng ngược nhau.

---

## 2.5 Khác với một giá trị: bỏ sót NULL

Đếm khách hàng **không** ở Hà Nội. Kết quả thật:

```text
> SELECT COUNT(*) AS all_rows FROM customer
5
> SELECT COUNT(*) AS ha_noi FROM customer WHERE city = 'Hà Nội'
2
> SELECT COUNT(*) AS not_ha_noi FROM customer WHERE city <> 'Hà Nội'
2
```

2 cộng 2 không bằng 5. Dũng không có thành phố nên `city <> 'Hà Nội'` là `UNKNOWN`, Dũng bị loại khỏi **cả hai** truy vấn. Một điều kiện và phủ định của nó không chia bảng thành hai phần trọn vẹn khi có `NULL`.

Hai cách sửa:

```text
> SELECT COUNT(*) AS not_ha_noi_or_null FROM customer WHERE city <> 'Hà Nội' OR city IS NULL
3
> SELECT COUNT(*) AS distinct_from FROM customer WHERE city IS DISTINCT FROM 'Hà Nội'
3
```

`IS DISTINCT FROM` là so sánh "khác" coi `NULL` như một giá trị bình thường: `NULL IS DISTINCT FROM 'Hà Nội'` là `TRUE`, `NULL IS DISTINCT FROM NULL` là `FALSE`. Có trong chuẩn SQL, H2 và PostgreSQL hỗ trợ. MySQL dùng toán tử `<=>` cho phép so sánh bằng an toàn với `NULL`.

---

## 2.6 COALESCE và NULLIF

`COALESCE(a, b, c, ...)` trả giá trị **khác `NULL` đầu tiên**. Kết quả thật:

```text
> SELECT name, COALESCE(city, 'Chưa rõ') AS city FROM customer ORDER BY id
NAME | CITY
-----+--------
An   | Hà Nội
Bình | Đà Nẵng
Chi  | Hà Nội
Dũng | Chưa rõ
Hà   | Huế
(5 rows)
```

`NULLIF(a, b)` trả `NULL` nếu `a = b`, ngược lại trả `a`. Dùng để biến giá trị đặc biệt thành `NULL`. Kết quả thật:

```text
> SELECT 10 / NULLIF(0, 0) AS safe_div, NULLIF('', '') AS empty_to_null
SAFE_DIV | EMPTY_TO_NULL
---------+--------------
NULL     | NULL
(1 row)
```

| Hàm | Dùng cho |
|---|---|
| `COALESCE(col, mặc_định)` | Hiển thị giá trị thay thế, tính toán với `NULL` như 0 |
| `NULLIF(mẫu_số, 0)` | Tránh lỗi chia cho 0 |
| `NULLIF(TRIM(col), '')` | Coi chuỗi rỗng như không có giá trị |

`COALESCE` chỉ đổi giá trị **khi hiển thị**, không sửa dữ liệu trong bảng.

---

## 2.7 NULL trong IN và NOT IN

`IN` là chuỗi `=` nối bằng `OR`. Kết quả thật:

```text
> SELECT name FROM customer WHERE city IN ('Hà Nội', NULL)
NAME
----
An
Chi
(2 rows)
> SELECT name FROM customer WHERE city NOT IN ('Hà Nội', 'Huế')
NAME
----
Bình
(1 row)
```

Câu đầu không trả Dũng dù danh sách có `NULL`, vì `NULL = NULL` không đúng. Câu sau cũng không trả Dũng vì `NULL NOT IN (...)` là `UNKNOWN`.

Nguy hiểm hơn: `x NOT IN (danh sách có NULL)` **luôn** là `UNKNOWN` hoặc `FALSE`, không bao giờ `TRUE`, nên trả **0 dòng**. Kết quả thật:

```text
> SELECT COUNT(*) AS n FROM customer WHERE id NOT IN (1, NULL)
N
-
0
(1 row)
```

Khách số 2 tới 5 đều khác 1, nhưng `id <> NULL` là `UNKNOWN`, nên cả điều kiện là `UNKNOWN`. Lỗi này hay xảy ra với `NOT IN (SELECT ...)` khi truy vấn con trả về một dòng `NULL`. Phần 07 đo và sửa bằng `NOT EXISTS`.

---

## 2.8 Câu hỏi ôn tập

1. `NULL`, `0` và `''` khác nhau thế nào?
2. `NULL = NULL` ra gì? Làm sao kiểm tra một cột rỗng?
3. `FALSE AND NULL` và `TRUE OR NULL` ra gì? Giải thích.
4. Vì sao số khách ở Hà Nội cộng số khách không ở Hà Nội không bằng tổng số khách?
5. `IS DISTINCT FROM` khác `<>` ở điểm nào?
6. Dùng `NULLIF` để tránh lỗi chia cho 0 thế nào?
7. `WHERE x NOT IN (1, NULL)` trả bao nhiêu dòng? Vì sao?
