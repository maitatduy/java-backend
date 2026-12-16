# 1. Kiểu primitive

## Mục lục

1. [Kiểu dữ liệu là gì](#11-kiểu-dữ-liệu-là-gì)
2. [Hai nhóm kiểu dữ liệu](#12-hai-nhóm-kiểu-dữ-liệu)
3. [Bảng 8 kiểu primitive](#13-bảng-8-kiểu-primitive)
4. [Số nguyên](#14-số-nguyên)
5. [Số thực](#15-số-thực)
6. [Kiểu char](#16-kiểu-char)
7. [Kiểu boolean](#17-kiểu-boolean)
8. [Literal số](#18-literal-số)
9. [Tràn số](#19-tràn-số)
10. [Câu hỏi ôn tập](#110-câu-hỏi-ôn-tập)

---

## 1.1 Kiểu dữ liệu là gì

**Kiểu dữ liệu** quy định ba điều về một giá trị:

- **Tập giá trị hợp lệ:** ví dụ `byte` chỉ chứa số từ -128 đến 127.
- **Kích thước trong bộ nhớ:** ví dụ `int` chiếm 4 byte.
- **Các phép toán được phép:** cộng trừ được với số, nhưng không cộng một `boolean` với một số.

Java là ngôn ngữ kiểu tĩnh và kiểu mạnh: mọi biến, mọi biểu thức đều có kiểu xác định lúc biên dịch, và trình biên dịch không tự ý chuyển đổi giữa các kiểu không tương thích.

---

## 1.2 Hai nhóm kiểu dữ liệu

| Nhóm | Gồm | Biến lưu gì |
|---|---|---|
| **Primitive**, kiểu nguyên thủy | 8 kiểu có sẵn: `byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean` | Giá trị thật |
| **Reference**, kiểu tham chiếu | Mọi thứ còn lại: `String`, mảng, class, interface, enum, record | Địa chỉ của object |

Đặc điểm của kiểu primitive:

- Là từ khóa của ngôn ngữ, viết chữ thường.
- Không phải object, không có method, không thể là `null`.
- Kích thước cố định trên mọi nền tảng. `int` luôn là 32 bit dù chạy trên Windows, Linux hay máy 32 bit, khác với C nơi kích thước `int` phụ thuộc trình biên dịch.
- Xử lý rất nhanh vì CPU làm việc trực tiếp với giá trị.

---

## 1.3 Bảng 8 kiểu primitive

| Kiểu | Kích thước | Phạm vi giá trị | Mặc định của field |
|---|---|---|---|
| `byte` | 8 bit | -128 đến 127 | `0` |
| `short` | 16 bit | -32.768 đến 32.767 | `0` |
| `int` | 32 bit | -2.147.483.648 đến 2.147.483.647, khoảng ±2,1 tỷ | `0` |
| `long` | 64 bit | khoảng ±9,2 × 10<sup>18</sup> | `0L` |
| `float` | 32 bit | độ chính xác khoảng 6 đến 7 chữ số thập phân | `0.0f` |
| `double` | 64 bit | độ chính xác khoảng 15 đến 16 chữ số thập phân | `0.0` |
| `char` | 16 bit | 0 đến 65.535, một đơn vị mã UTF-16 | `'\u0000'` |
| `boolean` | không quy định | `true` hoặc `false` | `false` |

Cách nhớ phạm vi số nguyên: với n bit, phạm vi là từ -2<sup>n-1</sup> đến 2<sup>n-1</sup> - 1. Phía âm nhiều hơn phía dương một giá trị vì số 0 chiếm một chỗ ở phía không âm.

Có thể lấy giới hạn trong code qua hằng số của wrapper class: `Integer.MAX_VALUE`, `Integer.MIN_VALUE`, `Long.MAX_VALUE`, `Byte.MIN_VALUE`.

---

## 1.4 Số nguyên

Bốn kiểu số nguyên `byte`, `short`, `int`, `long` đều là số **có dấu**, biểu diễn theo **bù hai**. Java không có kiểu số nguyên không dấu như `unsigned int` của C.

```java
byte  b = 100;
short s = 20_000;
int   n = 1_000_000;
long  big = 3_000_000_000L;
```

Những điều cần nhớ:

- **Literal số nguyên mặc định là `int`.** Viết `3000000000` mà không có hậu tố sẽ lỗi `integer number too large`, vì giá trị vượt phạm vi `int`.
- **Literal `long` cần hậu tố `L`.** Có thể viết `l` thường nhưng rất dễ nhầm với số 1, nên luôn dùng `L` hoa.
- **Gán literal nhỏ cho `byte`, `short` vẫn hợp lệ** nếu giá trị nằm trong phạm vi: `byte b = 100;` được, `byte b = 200;` lỗi.

Khi nào dùng kiểu nào:

| Kiểu | Dùng khi |
|---|---|
| `int` | Mặc định cho hầu hết trường hợp: đếm, chỉ số, tuổi, số lượng |
| `long` | Giá trị có thể vượt 2,1 tỷ: id trong database, thời gian tính bằng mili giây, dung lượng file |
| `byte` | Xử lý dữ liệu nhị phân: đọc file, mạng, mã hóa |
| `short` | Hiếm dùng, chủ yếu khi cần tiết kiệm bộ nhớ trong mảng rất lớn |

Dùng `byte` hay `short` cho biến đơn lẻ không giúp tiết kiệm gì, vì khi tính toán chúng đều được nâng lên `int`.

---

## 1.5 Số thực

Hai kiểu số thực `float` và `double` biểu diễn theo chuẩn **IEEE 754**.

```java
double d = 3.14;
float  f = 3.14f;
double e = 1.5e3;     // 1500.0, ký hiệu khoa học
```

- **Literal số thực mặc định là `double`.** Viết `float f = 3.14;` sẽ lỗi `possible lossy conversion from double to float`. Phải thêm hậu tố `f`.
- **`double` là lựa chọn mặc định.** `float` chỉ dùng khi cần tiết kiệm bộ nhớ trong mảng rất lớn hoặc làm việc với đồ họa.

### Sai số của số thực

Số thực được lưu ở **hệ nhị phân**. Nhiều số thập phân đơn giản như 0.1 không biểu diễn chính xác được ở hệ nhị phân, giống như 1/3 không viết chính xác được ở hệ thập phân.

```java
System.out.println(0.1 + 0.2);         // 0.30000000000000004
System.out.println(0.1 + 0.2 == 0.3);  // false
```

Hệ quả thực tế:

- **Không so sánh số thực bằng `==`.** Thay vào đó kiểm tra hiệu nhỏ hơn một sai số cho phép: `Math.abs(a - b) < 1e-9`.
- **Không dùng `float`, `double` cho tiền.** Dùng `BigDecimal`, xem ghi chú số 4.

### Giá trị đặc biệt

Số thực có các giá trị đặc biệt mà số nguyên không có:

| Giá trị | Sinh ra khi |
|---|---|
| `Infinity`, `-Infinity` | Chia số khác 0 cho 0.0, hoặc kết quả vượt giới hạn |
| `NaN`, Not a Number | `0.0 / 0`, căn bậc hai của số âm |

`NaN` không bằng bất kỳ giá trị nào, kể cả chính nó: `Double.NaN == Double.NaN` là `false`. Kiểm tra bằng `Double.isNaN(x)`.

---

## 1.6 Kiểu char

`char` lưu **một ký tự**, thực chất là một số nguyên không dấu 16 bit tương ứng một đơn vị mã UTF-16.

```java
char c = 'A';           // dùng nháy đơn
char u = 'A';      // cũng là 'A', viết theo mã Unicode
char v = 'Đ';           // ký tự tiếng Việt hợp lệ
int code = 'A';         // 65
char next = (char) ('A' + 1);   // 'B'
```

- `char` dùng **nháy đơn**, `String` dùng **nháy kép**. `'A'` là `char`, `"A"` là `String`.
- Vì `char` là số, có thể so sánh và tính toán: `c >= 'a' && c <= 'z'` kiểm tra chữ thường.
- `char` là kiểu primitive **duy nhất không có dấu**.

Các ký tự escape hay dùng:

| Escape | Ý nghĩa |
|---|---|
| `\n` | Xuống dòng |
| `\t` | Tab |
| `\\` | Dấu gạch chéo ngược |
| `\'` | Nháy đơn |
| `\"` | Nháy kép |
| `\uXXXX` | Ký tự theo mã Unicode |

Lưu ý nâng cao: một số ký tự như emoji nằm ngoài phạm vi 16 bit, cần **hai** `char` để biểu diễn. Vì vậy độ dài `String` không phải lúc nào cũng bằng số ký tự nhìn thấy.

---

## 1.7 Kiểu boolean

`boolean` chỉ có hai giá trị: `true` và `false`.

```java
boolean isActive = true;
boolean isAdult = age >= 18;   // kết quả của phép so sánh
```

- Java **không chuyển đổi** giữa `boolean` và số. Viết `if (1)` hay `boolean b = 0;` đều lỗi, khác với C hay JavaScript.
- Đặc tả Java không quy định kích thước của `boolean`. Trong thực tế HotSpot dùng 1 byte cho mỗi phần tử trong mảng `boolean`.

---

## 1.8 Literal số

**Literal** là giá trị viết trực tiếp trong code.

| Cách viết | Tiền tố | Ví dụ | Giá trị |
|---|---|---|---|
| Thập phân | không có | `255` | 255 |
| Thập lục phân | `0x` | `0xFF` | 255 |
| Nhị phân, từ Java 7 | `0b` | `0b1111_1111` | 255 |
| Bát phân | `0` | `0377` | 255 |
| Khoa học | `e` | `2.5e-3` | 0.0025 |

Hậu tố quy định kiểu: `L` cho `long`, `f` cho `float`, `d` cho `double`.

**Dấu gạch dưới trong số**, có từ Java 7, giúp dễ đọc số dài và không ảnh hưởng giá trị:

```java
long population = 8_000_000_000L;
int mask = 0b1010_0101;
```

Dấu `_` không được đặt ở đầu, ở cuối, hoặc sát dấu chấm thập phân.

**Bẫy bát phân:** số bắt đầu bằng 0 được hiểu là hệ bát phân.

```java
int a = 010;   // 8, không phải 10
int b = 09;    // lỗi biên dịch: 9 không phải chữ số bát phân
```

Không bao giờ thêm số 0 ở đầu để căn lề cho đẹp.

---

## 1.9 Tràn số

Khi kết quả phép tính số nguyên **vượt giới hạn** của kiểu, giá trị **quay vòng** sang đầu bên kia. Java **không báo lỗi** và không ném exception.

```java
int max = Integer.MAX_VALUE;        // 2147483647
System.out.println(max + 1);        // -2147483648

byte b = 127;
b++;
System.out.println(b);              // -128
```

Lý do: với biểu diễn bù hai, cộng 1 vào số dương lớn nhất làm bit dấu chuyển từ 0 sang 1, kết quả trở thành số âm nhỏ nhất.

Tràn số là lỗi rất nguy hiểm vì chương trình vẫn chạy với kết quả sai. Ví dụ hay gặp:

```java
int seconds = 30 * 24 * 60 * 60 * 1000;   // mili giây trong 30 ngày, bị tràn
long ok = 30L * 24 * 60 * 60 * 1000;      // đúng: ép phép tính sang long ngay từ đầu
```

Ở dòng đầu, gán vào `long` cũng không cứu được, vì phép nhân đã được tính bằng `int` và tràn trước khi gán.

Cách phòng tránh:

- Dùng `long` khi giá trị có thể lớn.
- Dùng `Math.addExact`, `Math.multiplyExact`: các method này ném `ArithmeticException` khi tràn thay vì trả kết quả sai.
- Với số cực lớn, dùng `BigInteger`.

---

## 1.10 Câu hỏi ôn tập

1. Kể tên 8 kiểu primitive và kích thước của từng kiểu.
2. Vì sao `long big = 3000000000;` lỗi? Sửa thế nào?
3. Vì sao `float f = 3.14;` lỗi?
4. Vì sao `0.1 + 0.2 == 0.3` cho kết quả `false`? Nên so sánh số thực thế nào?
5. `char c = 'A'; int x = c + 1;` thì `x` bằng bao nhiêu?
6. `int a = 010;` thì `a` bằng bao nhiêu? Vì sao?
7. `Integer.MAX_VALUE + 1` bằng bao nhiêu? Java có báo lỗi không?
8. Vì sao `long ms = 30 * 24 * 60 * 60 * 1000;` vẫn cho kết quả sai dù biến là `long`?
