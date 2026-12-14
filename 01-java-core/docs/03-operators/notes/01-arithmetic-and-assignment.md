# 1. Toán tử số học và toán tử gán

## Mục lục

1. [Toán tử, toán hạng và biểu thức](#11-toán-tử-toán-hạng-và-biểu-thức)
2. [Các nhóm toán tử](#12-các-nhóm-toán-tử)
3. [Toán tử số học](#13-toán-tử-số-học)
4. [Phép chia](#14-phép-chia)
5. [Phép chia lấy dư](#15-phép-chia-lấy-dư)
6. [Toán tử một ngôi cộng và trừ](#16-toán-tử-một-ngôi-cộng-và-trừ)
7. [Toán tử cộng với chuỗi](#17-toán-tử-cộng-với-chuỗi)
8. [Tăng và giảm](#18-tăng-và-giảm)
9. [Toán tử gán](#19-toán-tử-gán)
10. [Gán kết hợp](#110-gán-kết-hợp)
11. [Câu hỏi ôn tập](#111-câu-hỏi-ôn-tập)

---

## 1.1 Toán tử, toán hạng và biểu thức

- **Toán tử**, tiếng Anh là operator, là ký hiệu yêu cầu Java thực hiện một phép tính, ví dụ `+`, `*`, `==`, `&&`.
- **Toán hạng**, tiếng Anh là operand, là giá trị mà toán tử tác động lên.
- **Biểu thức**, tiếng Anh là expression, là sự kết hợp giữa toán hạng và toán tử. Mỗi biểu thức luôn cho ra **một giá trị có kiểu xác định**.

```java
int total = price * quantity + shippingFee;
//          ^^^^^   ^^^^^^^^   ^^^^^^^^^^^   toán hạng
//                *          +               toán tử
```

Theo số lượng toán hạng, toán tử được chia thành ba loại:

| Loại | Số toán hạng | Ví dụ |
|---|---|---|
| Một ngôi, unary | 1 | `-x`, `!ok`, `i++` |
| Hai ngôi, binary | 2 | `a + b`, `a > b` |
| Ba ngôi, ternary | 3 | `a > b ? a : b` |

---

## 1.2 Các nhóm toán tử

| Nhóm | Toán tử | Ghi chú |
|---|---|---|
| Số học | `+ - * / %` | Ghi chú này |
| Tăng giảm | `++ --` | Ghi chú này |
| Gán | `= += -= *= /= %=` và các dạng khác | Ghi chú này |
| So sánh | `== != < > <= >=` | [Ghi chú 2](02-comparison-and-logical.md) |
| Logic | `&& \|\| !` | [Ghi chú 2](02-comparison-and-logical.md) |
| Ba ngôi | `? :` | [Ghi chú 2](02-comparison-and-logical.md) |
| Kiểm tra kiểu | `instanceof` | [Ghi chú 2](02-comparison-and-logical.md) |
| Bit | `& \| ^ ~ << >> >>>` | [Ghi chú 3](03-bitwise-operators.md) |

---

## 1.3 Toán tử số học

| Toán tử | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `+` | Cộng | `7 + 2` | `9` |
| `-` | Trừ | `7 - 2` | `5` |
| `*` | Nhân | `7 * 2` | `14` |
| `/` | Chia | `7 / 2` | `3` |
| `%` | Chia lấy dư | `7 % 2` | `1` |

Nhắc lại quy tắc **nâng kiểu** đã học ở bài kiểu dữ liệu, vì nó quyết định kiểu của kết quả:

- `byte`, `short`, `char` khi tham gia phép tính đều được nâng lên `int`.
- Nếu một toán hạng là `long` thì kết quả là `long`.
- Nếu một toán hạng là `float` thì kết quả là `float`, là `double` thì kết quả là `double`.

```java
byte a = 10, b = 20;
int sum = a + b;        // kết quả là int, không phải byte
long big = 5L * 3;      // long
double d = 5 * 2.0;     // double: 10.0
```

Số nguyên khi tính vượt phạm vi sẽ **tràn số** mà không báo lỗi:

```java
int max = Integer.MAX_VALUE;
System.out.println(max + 1);                 // -2147483648
System.out.println(Math.addExact(max, 1));   // ném ArithmeticException
```

---

## 1.4 Phép chia

### Chia nguyên

Khi **cả hai toán hạng đều là số nguyên**, phép chia `/` là **chia nguyên**: phần thập phân bị bỏ đi, không làm tròn.

```java
7 / 2          // 3
9 / 10         // 0
-7 / 2         // -3: cắt về phía 0, không phải -4
```

Muốn có kết quả thực, ít nhất một toán hạng phải là số thực:

```java
7 / 2.0              // 3.5
7.0 / 2              // 3.5
(double) 7 / 2       // 3.5: ép 7 trước rồi mới chia
(double) (7 / 2)     // 3.0: chia nguyên trước, ép sau thì đã muộn
```

Lỗi rất hay gặp khi tính trung bình:

```java
int sum = 17, count = 4;
double avg = sum / count;             // 4.0, sai
double avg2 = (double) sum / count;   // 4.25, đúng
```

### Chia cho 0

| Phép tính | Kết quả |
|---|---|
| `10 / 0` | Ném `ArithmeticException: / by zero` |
| `10 % 0` | Ném `ArithmeticException: / by zero` |
| `10.0 / 0` | `Infinity` |
| `-10.0 / 0` | `-Infinity` |
| `0.0 / 0` | `NaN` |

Chỉ phép chia **số nguyên** mới ném exception. Số thực theo chuẩn IEEE 754 có giá trị đặc biệt để biểu diễn vô cực và "không phải số".

---

## 1.5 Phép chia lấy dư

Toán tử `%` trả về **phần dư** của phép chia. Kết quả thỏa mãn công thức:

```text
a == (a / b) * b + (a % b)
```

### Dấu của kết quả theo số bị chia

```java
7 % 3          // 1
-7 % 3         // -1
7 % -3         // 1
-7 % -3        // -1
```

Quy tắc: **dấu của kết quả luôn giống dấu của số bị chia**, tức toán hạng bên trái. Điều này khác với toán học, nơi số dư thường không âm.

Muốn kết quả luôn không âm khi số chia dương, dùng `Math.floorMod`:

```java
Math.floorMod(-7, 3)   // 2
Math.floorMod(7, 3)    // 1
```

### Chia lấy dư với số thực

Khác với một số ngôn ngữ, `%` trong Java dùng được cả với số thực:

```java
7.5 % 2        // 1.5
10.0 % 3       // 1.0
```

### Ứng dụng

```java
n % 2 == 0          // n chẵn
n % 2 != 0          // n lẻ, đúng cả với số âm
n % 2 == 1          // sai với số âm: -3 % 2 là -1
year % 4 == 0       // một điều kiện của năm nhuận
index % size        // quay vòng chỉ số trong mảng
number % 10         // lấy chữ số cuối cùng
```

---

## 1.6 Toán tử một ngôi cộng và trừ

```java
int a = 5;
int b = -a;     // -5, đổi dấu
int c = +a;     // 5, gần như không dùng

byte x = 10;
int y = -x;     // kết quả là int, vì toán tử một ngôi cũng nâng kiểu
```

Bẫy đổi dấu giá trị nhỏ nhất:

```java
-Integer.MIN_VALUE          // vẫn là -2147483648, do tràn số
Math.abs(Integer.MIN_VALUE) // cũng là -2147483648
```

---

## 1.7 Toán tử cộng với chuỗi

Toán tử `+` có hai vai trò:

- Nếu cả hai toán hạng là số: **cộng số**.
- Nếu ít nhất một toán hạng là `String`: **nối chuỗi**. Toán hạng còn lại được chuyển thành chuỗi.

Biểu thức được tính **từ trái sang phải**, nên vị trí của chuỗi rất quan trọng:

```java
"Tổng: " + 1 + 2        // "Tổng: 12": "Tổng: 1" rồi nối tiếp "2"
1 + 2 + " là tổng"      // "3 là tổng": 1 + 2 = 3 trước, sau đó mới nối
"Tổng: " + (1 + 2)      // "Tổng: 3": cặp ngoặc tròn ép tính trước
```

Với `char`, cần cẩn thận vì `char` là số:

```java
'A' + 'B'               // 131: cộng mã số
"" + 'A' + 'B'          // "AB"
'A' + "B"               // "AB"
```

Mọi kiểu đều nối được vào chuỗi. Với object, Java gọi method `toString`, còn `null` sẽ thành chuỗi `"null"`:

```java
String s = null;
"Giá trị: " + s         // "Giá trị: null", không ném NPE
"Có: " + true           // "Có: true"
```

Nối chuỗi nhiều lần trong vòng lặp nên dùng `StringBuilder` để tránh tạo quá nhiều object `String` trung gian. Phần này sẽ học kỹ ở bài String.

---

## 1.8 Tăng và giảm

`++` tăng biến thêm 1, `--` giảm biến đi 1. Mỗi toán tử có hai dạng:

| Dạng | Cách viết | Giá trị của biểu thức | Biến sau khi chạy |
|---|---|---|---|
| Tiền tố, prefix | `++x` | Giá trị **sau** khi tăng | Tăng 1 |
| Hậu tố, postfix | `x++` | Giá trị **trước** khi tăng | Tăng 1 |

```java
int x = 5;
int a = x++;    // a = 5, sau đó x = 6
int b = ++x;    // x = 7, sau đó b = 7
int c = x--;    // c = 7, sau đó x = 6
int d = --x;    // x = 5, sau đó d = 5
```

Cách nhớ: **toán tử đứng trước thì tăng trước, đứng sau thì tăng sau**.

Khi đứng một mình trong một câu lệnh, hai dạng cho kết quả như nhau:

```java
i++;
++i;            // cùng tăng i thêm 1
```

Vài lưu ý:

- `++` và `--` chỉ dùng với **biến**, không dùng với hằng số hay biểu thức: `5++` và `(a + b)++` đều lỗi biên dịch.
- `++` tự ép kiểu về kiểu của biến, nên dùng được với `byte`, `short`, `char`:

```java
byte b = 127;
b++;            // -128, tràn số nhưng không lỗi biên dịch

char c = 'A';
c++;            // 'B'
```

- Không dùng `++` trên cùng một biến nhiều lần trong một biểu thức. Ví dụ `x = x++` sẽ được phân tích ở [ghi chú 4](04-precedence-and-evaluation.md).

---

## 1.9 Toán tử gán

Toán tử `=` gán giá trị của **vế phải** cho **biến ở vế trái**.

```java
int a = 10;
a = a + 5;      // 15: tính vế phải trước, rồi gán lại cho a
```

Biểu thức gán **cũng có giá trị**, chính là giá trị vừa được gán. Vì vậy có thể gán liên tiếp:

```java
int a, b, c;
a = b = c = 5;  // c = 5, rồi b = 5, rồi a = 5
```

Phép gán đi **từ phải sang trái**. Tuy hợp lệ, nên hạn chế viết gán lồng trong biểu thức khác vì khó đọc.

Đừng nhầm `=` với `==`:

```java
int x = 5;
if (x = 5) { }  // lỗi biên dịch: int không phải boolean

boolean ok = false;
if (ok = true) { }  // biên dịch được nhưng sai ý: luôn gán true
```

Trường hợp thứ hai là bug thật. Viết `if (ok)` thay vì `if (ok == true)` sẽ tránh được nó.

---

## 1.10 Gán kết hợp

Gán kết hợp, tiếng Anh là compound assignment, là cách viết gọn của một phép tính rồi gán lại cho chính biến đó.

| Viết gọn | Tương đương | Với `x = 10` |
|---|---|---|
| `x += 3` | `x = x + 3` | `13` |
| `x -= 3` | `x = x - 3` | `7` |
| `x *= 3` | `x = x * 3` | `30` |
| `x /= 3` | `x = x / 3` | `3` |
| `x %= 3` | `x = x % 3` | `1` |

Ngoài ra còn có các dạng với toán tử bit: `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=`.

### Gán kết hợp tự ép kiểu

Đây là điểm khác biệt quan trọng. Chính xác hơn, `x op= y` tương đương với:

```java
x = (KiểuCủaX) (x op y);
```

Nghĩa là kết quả **được ép ngầm về kiểu của biến**:

```java
byte b = 10;
b = b + 5;      // lỗi: b + 5 là int
b += 5;         // hợp lệ: tự ép về byte

int n = 10;
n *= 2.5;       // hợp lệ: 25, tương đương n = (int) (n * 2.5)
n /= 0.3;       // hợp lệ, phần thập phân bị cắt
```

Tiện lợi nhưng cũng nguy hiểm: việc ép ngầm có thể làm **mất dữ liệu mà không có cảnh báo**.

```java
byte b = 100;
b += 200;       // 44, tràn số mà không có lỗi nào
```

`+=` cũng dùng được với `String` để nối chuỗi:

```java
String s = "Java";
s += " Core";   // "Java Core"
```

---

## 1.11 Câu hỏi ôn tập

1. Toán tử, toán hạng và biểu thức khác nhau thế nào?
2. `7 / 2`, `-7 / 2` và `7 / 2.0` lần lượt bằng bao nhiêu?
3. `double avg = 17 / 4;` cho kết quả gì? Sửa thế nào để ra 4.25?
4. `10 / 0` và `10.0 / 0` khác nhau ở điểm nào?
5. `-7 % 3` bằng bao nhiêu? Quy tắc dấu của `%` là gì?
6. Vì sao `n % 2 == 1` không dùng được để kiểm tra số lẻ?
7. `"Kết quả: " + 1 + 2` và `1 + 2 + " là kết quả"` in ra gì?
8. Cho `int x = 5;`. Sau `int a = x++ + ++x;` thì `a` và `x` bằng bao nhiêu?
9. Vì sao `b += 5` hợp lệ còn `b = b + 5` lỗi khi `b` là `byte`?
10. Vì sao `if (ok = true)` biên dịch được nhưng lại là bug?
