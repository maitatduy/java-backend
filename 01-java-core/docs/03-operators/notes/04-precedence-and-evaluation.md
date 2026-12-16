# 4. Độ ưu tiên và thứ tự tính toán

## Mục lục

1. [Ba khái niệm cần phân biệt](#41-ba-khái-niệm-cần-phân-biệt)
2. [Bảng độ ưu tiên](#42-bảng-độ-ưu-tiên)
3. [Tính kết hợp](#43-tính-kết-hợp)
4. [Thứ tự tính toán hạng](#44-thứ-tự-tính-toán-hạng)
5. [Phân tích x = x++](#45-phân-tích-x--x)
6. [Các bẫy về độ ưu tiên](#46-các-bẫy-về-độ-ưu-tiên)
7. [Tràn số khi tính trung điểm](#47-tràn-số-khi-tính-trung-điểm)
8. [Viết biểu thức dễ đọc](#48-viết-biểu-thức-dễ-đọc)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Ba khái niệm cần phân biệt

Khi một biểu thức có nhiều toán tử, Java dựa vào ba quy tắc khác nhau:

| Khái niệm | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| **Độ ưu tiên**, precedence | Toán tử nào được **gắn** với toán hạng trước | `2 + 3 * 4` là `2 + 12` |
| **Tính kết hợp**, associativity | Các toán tử **cùng mức** được nhóm theo chiều nào | `10 - 4 - 3` là `6 - 3` |
| **Thứ tự tính**, evaluation order | Các toán hạng được **tính** theo thứ tự nào | Luôn từ trái sang phải |

Hai quy tắc đầu quyết định **cách nhóm** biểu thức. Quy tắc thứ ba quyết định **lúc nào** mỗi phần được chạy. Nhầm lẫn giữa chúng là nguồn gốc của nhiều câu hỏi mẹo.

---

## 4.2 Bảng độ ưu tiên

Từ cao xuống thấp. Toán tử ở mức cao hơn được nhóm trước.

| Mức | Nhóm | Toán tử | Kết hợp |
|---|---|---|---|
| 1 | Hậu tố | `x++` `x--` | Trái sang phải |
| 2 | Một ngôi | `++x` `--x` `+x` `-x` `!` `~` ép kiểu | Phải sang trái |
| 3 | Nhân chia | `*` `/` `%` | Trái sang phải |
| 4 | Cộng trừ | `+` `-` | Trái sang phải |
| 5 | Dịch bit | `<<` `>>` `>>>` | Trái sang phải |
| 6 | So sánh | `<` `>` `<=` `>=` `instanceof` | Trái sang phải |
| 7 | Bằng | `==` `!=` | Trái sang phải |
| 8 | AND bit | `&` | Trái sang phải |
| 9 | XOR bit | `^` | Trái sang phải |
| 10 | OR bit | `\|` | Trái sang phải |
| 11 | AND logic | `&&` | Trái sang phải |
| 12 | OR logic | `\|\|` | Trái sang phải |
| 13 | Ba ngôi | `? :` | Phải sang trái |
| 14 | Gán | `=` `+=` `-=` `*=` `/=` và các dạng khác | Phải sang trái |
| 15 | Lambda | `->` | Phải sang trái |

Không cần học thuộc toàn bộ. Chỉ cần nhớ các mốc chính:

1. **Một ngôi** cao hơn mọi toán tử hai ngôi.
2. **Nhân chia** trước **cộng trừ**, giống toán học.
3. **Số học** trước **so sánh**, so sánh trước **logic**.
4. `&&` trước `||`.
5. **Gán** thấp nhất, nên vế phải luôn được tính xong rồi mới gán.

```java
2 + 3 * 4                   // 14
(2 + 3) * 4                 // 20
a + b > c * 2               // (a + b) > (c * 2)
x > 0 && y > 0 || z > 0     // ((x > 0) && (y > 0)) || (z > 0)
-x * 2                      // (-x) * 2
!a && b                     // (!a) && b
(int) 9.7 + 0.5             // 9.5: ép kiểu trước, cộng sau
(int) (9.7 + 0.5)           // 10
```

---

## 4.3 Tính kết hợp

Khi các toán tử có **cùng độ ưu tiên** đứng cạnh nhau, tính kết hợp quyết định nhóm từ phía nào.

### Trái sang phải

Hầu hết toán tử hai ngôi:

```java
10 - 4 - 3      // (10 - 4) - 3 = 3, không phải 10 - (4 - 3) = 9
100 / 10 / 2    // (100 / 10) / 2 = 5
2 * 3 % 4       // (2 * 3) % 4 = 2
"a" + 1 + 2     // ("a" + 1) + 2 = "a12"
```

### Phải sang trái

Toán tử một ngôi, gán và ba ngôi:

```java
a = b = c = 5;          // a = (b = (c = 5))
x += y -= 2;            // x += (y -= 2)
- -x                    // -(-x)
!!flag                  // !(!flag)
a ? b : c ? d : e       // a ? b : (c ? d : e)
```

---

## 4.4 Thứ tự tính toán hạng

Đây là quy tắc hay bị bỏ qua: **Java luôn tính các toán hạng từ trái sang phải**, bất kể độ ưu tiên.

```java
int i = 1;
int r = i + i++ * 2;
```

Độ ưu tiên nói rằng biểu thức được nhóm thành `i + (i++ * 2)`. Nhưng các toán hạng vẫn được tính từ trái sang phải:

1. Toán hạng trái của `+` là `i`: lấy giá trị **1**.
2. Toán hạng phải là `i++ * 2`:
   - `i++` cho giá trị **1**, sau đó `i` thành 2.
   - Nhân với 2 được **2**.
3. Cộng lại: `1 + 2 = 3`.

Kết quả `r = 3`, `i = 2`.

Một ví dụ kinh điển khác:

```java
int i = 1;
i = i++ + ++i;
```

1. `i++` cho giá trị **1**, `i` thành 2.
2. `++i` tăng `i` thành 3 và cho giá trị **3**.
3. Vế phải là `1 + 3 = 4`, gán cho `i`.

Kết quả `i = 4`.

Thứ tự từ trái sang phải cũng áp dụng cho **tham số khi gọi method**:

```java
int i = 0;
System.out.println(add(i++, i++, i++));   // add(0, 1, 2)
```

Đây là điểm Java khác C và C++: các ngôn ngữ đó không quy định thứ tự nên cùng đoạn code có thể cho kết quả khác nhau. Java luôn cho một kết quả xác định. Dù vậy, **không nên viết code kiểu này** trong thực tế.

---

## 4.5 Phân tích x = x++

```java
int x = 5;
x = x++;
System.out.println(x);      // 5
```

Từng bước:

1. Tính vế phải `x++`: giá trị của biểu thức là **5**, sau đó `x` được tăng thành **6**.
2. Gán: giá trị **5** đã lấy ở bước 1 được gán lại cho `x`. Giá trị 6 bị ghi đè.

Kết quả là `x` không đổi. Câu này rất hay gặp trong phỏng vấn.

Ngược lại:

```java
int y = 5;
y = ++y;                    // 6: tăng trước, rồi lấy giá trị 6 để gán
```

Muốn tăng biến thì chỉ cần viết `x++;` hoặc `x += 1;`, không gán lại.

---

## 4.6 Các bẫy về độ ưu tiên

### == cao hơn & và |

```java
if (n & 1 == 0) { }         // lỗi biên dịch: hiểu thành n & (1 == 0)
if ((n & 1) == 0) { }       // đúng
```

Đây là bẫy phổ biến nhất khi dùng toán tử bit. Luôn bọc phép bit trong cặp ngoặc tròn khi so sánh.

### Nối chuỗi và cộng số

```java
System.out.println("Kết quả: " + a + b);       // nối a rồi nối b
System.out.println("Kết quả: " + (a + b));     // cộng trước
System.out.println("Hiệu: " + a - b);          // lỗi: String - int
```

`+` và `-` cùng mức, kết hợp trái sang phải. Dòng cuối thành `("Hiệu: " + a) - b`, mà không trừ được chuỗi.

### Ép kiểu chỉ áp dụng cho toán hạng ngay sau nó

```java
int sum = 17, n = 4;
double a = (double) sum / n;      // 4.25: ép sum trước, rồi chia
double b = (double) (sum / n);    // 4.0: chia nguyên trước, rồi ép
```

### && cao hơn ||

```java
if (isAdmin || isOwner && isActive) { }
// được hiểu là isAdmin || (isOwner && isActive)
// admin không cần active vẫn qua được
```

Nếu ý định là cả hai đều phải active, cần viết:

```java
if ((isAdmin || isOwner) && isActive) { }
```

### Toán tử một ngôi cao hơn nhân chia

```java
-7 / 2          // (-7) / 2 = -3
-7 % 3          // (-7) % 3 = -1
```

---

## 4.7 Tràn số khi tính trung điểm

Trong tìm kiếm nhị phân, cách tính trung điểm sau đây có bug:

```java
int mid = (low + high) / 2;
```

Nếu `low` và `high` đều lớn, ví dụ quanh 1,5 tỷ, thì `low + high` **vượt quá** `Integer.MAX_VALUE`, tràn số thành số âm, và `mid` âm sẽ gây `ArrayIndexOutOfBoundsException`.

Bug này từng tồn tại nhiều năm trong chính `Arrays.binarySearch` của JDK. Hai cách sửa:

```java
int mid = low + (high - low) / 2;     // high - low không bao giờ tràn khi cả hai không âm
int mid = (low + high) >>> 1;         // tổng có tràn nhưng >>> coi nó là số không dấu
```

Cách thứ hai đúng vì tổng hai số `int` không âm luôn vừa trong 32 bit nếu coi là số không dấu, và `>>>` đọc đúng bit đó.

---

## 4.8 Viết biểu thức dễ đọc

Biết độ ưu tiên là để **đọc hiểu** code người khác và trả lời phỏng vấn. Khi tự viết code, ưu tiên sự rõ ràng:

- **Thêm cặp ngoặc tròn** khi biểu thức kết hợp nhiều nhóm toán tử khác nhau, đặc biệt là bit với so sánh, `&&` với `||`.
- **Không dùng `++` và `--` bên trong biểu thức phức tạp**. Đặt chúng thành câu lệnh riêng.
- **Không thay đổi cùng một biến nhiều lần** trong một biểu thức.
- **Tách biểu thức dài thành biến trung gian** có tên rõ nghĩa:

```java
// khó đọc
if (age >= 18 && age <= 60 && (hasLicense || hasPermit) && !isBanned) { }

// dễ đọc
boolean isWorkingAge = age >= 18 && age <= 60;
boolean hasDocument = hasLicense || hasPermit;
if (isWorkingAge && hasDocument && !isBanned) { }
```

---

## 4.9 Câu hỏi ôn tập

1. Phân biệt độ ưu tiên, tính kết hợp và thứ tự tính toán hạng.
2. `2 + 3 * 4 - 6 / 2` bằng bao nhiêu? Viết lại với cặp ngoặc tròn đầy đủ.
3. `10 - 4 - 3` và `a = b = c = 5` được nhóm theo chiều nào?
4. Cho `int i = 1;`. Sau `i = i++ + ++i;` thì `i` bằng bao nhiêu? Giải thích từng bước.
5. Vì sao `x = x++` không làm thay đổi `x`?
6. Vì sao `if (n & 1 == 0)` lỗi biên dịch?
7. `"Hiệu: " + a - b` có biên dịch được không? Vì sao?
8. `isAdmin || isOwner && isActive` được hiểu thế nào?
9. Vì sao `(low + high) / 2` có thể sai? Đưa ra hai cách sửa.
10. Khi nào nên thêm cặp ngoặc tròn dù không bắt buộc?
