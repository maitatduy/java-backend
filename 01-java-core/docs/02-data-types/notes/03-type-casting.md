# 3. Ép kiểu

## Mục lục

1. [Ép kiểu là gì](#31-ép-kiểu-là-gì)
2. [Ép kiểu ngầm định](#32-ép-kiểu-ngầm-định)
3. [Ép kiểu tường minh](#33-ép-kiểu-tường-minh)
4. [Ép số thực sang số nguyên](#34-ép-số-thực-sang-số-nguyên)
5. [Nâng kiểu trong biểu thức](#35-nâng-kiểu-trong-biểu-thức)
6. [Toán tử gán kết hợp tự ép kiểu](#36-toán-tử-gán-kết-hợp-tự-ép-kiểu)
7. [Phép chia](#37-phép-chia)
8. [Tính toán với char](#38-tính-toán-với-char)
9. [Câu hỏi ôn tập](#39-câu-hỏi-ôn-tập)

---

## 3.1 Ép kiểu là gì

**Ép kiểu**, tiếng Anh là type casting, là chuyển một giá trị từ kiểu này sang kiểu khác. Với các kiểu số, có hai hướng:

| Loại | Hướng | Cách viết | An toàn |
|---|---|---|---|
| **Ngầm định**, widening | Kiểu nhỏ sang kiểu lớn | Tự động | Gần như luôn an toàn |
| **Tường minh**, narrowing | Kiểu lớn sang kiểu nhỏ | Phải ghi kiểu đích trong cặp ngoặc tròn | Có thể mất dữ liệu |

`boolean` **không ép được** sang bất kỳ kiểu số nào và ngược lại.

---

## 3.2 Ép kiểu ngầm định

Java tự động chuyển kiểu khi kiểu đích **chứa được** mọi giá trị của kiểu nguồn:

```text
byte → short → int → long → float → double
              char → int
```

```java
int i = 100;
long l = i;          // int sang long, tự động
double d = l;        // long sang double, tự động
int fromChar = 'A';  // char sang int: 65
```

Hai lưu ý:

- **`byte` và `short` không tự chuyển sang `char`**, và `char` không tự chuyển sang `byte`, `short`. Lý do: `char` không dấu còn `byte`, `short` có dấu, phạm vi không bao nhau.
- **`int` sang `float`, `long` sang `float` hoặc `double` có thể mất độ chính xác**, dù là ép ngầm định. `float` chỉ có khoảng 7 chữ số chính xác nên không giữ được mọi giá trị `int`.

```java
int big = 123_456_789;
float f = big;
System.out.println((int) f);   // 123456792: đã mất độ chính xác
```

---

## 3.3 Ép kiểu tường minh

Khi chuyển từ kiểu lớn sang kiểu nhỏ, trình biên dịch bắt buộc lập trình viên **ghi rõ** ý định bằng cách đặt kiểu đích trong cặp ngoặc tròn trước giá trị:

```java
double price = 9.99;
int a = price;          // lỗi: possible lossy conversion from double to int
int b = (int) price;    // hợp lệ: 9
```

Việc bắt ghi rõ là để nhắc lập trình viên rằng **dữ liệu có thể bị mất**.

Với số nguyên, ép sang kiểu nhỏ hơn sẽ **giữ lại các bit thấp** và bỏ các bit cao. Nếu giá trị vượt phạm vi, kết quả sẽ bị quay vòng:

```java
int n = 130;
byte b = (byte) n;      // -126

int m = 300;
byte c = (byte) m;      // 44
```

Giải thích `(byte) 130`: 130 ở dạng nhị phân 8 bit thấp là `1000 0010`. Với `byte` có dấu, bit đầu là 1 nên đây là số âm, theo bù hai bằng -126.

---

## 3.4 Ép số thực sang số nguyên

Ép số thực sang số nguyên **cắt bỏ phần thập phân**, làm tròn về phía 0, chứ **không làm tròn** theo toán học.

```java
(int) 9.99     // 9
(int) -9.99    // -9
(int) 0.5      // 0
```

Muốn làm tròn, dùng các method của `Math`:

| Method | Ý nghĩa | `9.5` | `-9.5` |
|---|---|---|---|
| `Math.round` | Làm tròn gần nhất, 0.5 làm tròn lên | `10` | `-9` |
| `Math.floor` | Làm tròn xuống | `9.0` | `-10.0` |
| `Math.ceil` | Làm tròn lên | `10.0` | `-9.0` |

`Math.round` với `double` trả về `long`, với `float` trả về `int`. `Math.floor` và `Math.ceil` trả về `double`.

Trường hợp đặc biệt khi ép số thực sang `int`:

- Giá trị lớn hơn giới hạn thì nhận `Integer.MAX_VALUE`, nhỏ hơn thì nhận `Integer.MIN_VALUE`.
- `NaN` ép sang `int` cho kết quả 0.

---

## 3.5 Nâng kiểu trong biểu thức

Khi tính toán, Java áp dụng quy tắc **nâng kiểu**, tiếng Anh là numeric promotion:

1. `byte`, `short`, `char` luôn được nâng lên **`int`** trước khi tính, kể cả khi cả hai vế đều là `byte`.
2. Nếu một vế là `long`, vế kia được nâng lên `long`.
3. Nếu một vế là `float`, vế kia được nâng lên `float`.
4. Nếu một vế là `double`, vế kia được nâng lên `double`.

Kết quả của biểu thức có kiểu là kiểu sau khi nâng.

```java
byte x = 10, y = 20;
byte z = x + y;            // lỗi: x + y có kiểu int
byte w = (byte) (x + y);   // hợp lệ

int i = 5;
long l = 10L;
long r = i + l;            // int nâng lên long

int count = 3;
double avg = count / 2.0;  // int nâng lên double: 1.5
```

---

## 3.6 Toán tử gán kết hợp tự ép kiểu

Các toán tử `+=`, `-=`, `*=`, `/=` **tự động ép kết quả** về kiểu của biến ở vế trái.

```java
byte b = 10;
b = b + 5;     // lỗi: b + 5 là int
b += 5;        // hợp lệ: tương đương b = (byte) (b + 5)
b++;           // hợp lệ
```

Tiện nhưng cũng nguy hiểm, vì có thể âm thầm làm tràn số:

```java
byte b = 120;
b += 10;       // -126, không có cảnh báo nào
```

---

## 3.7 Phép chia

**Chia hai số nguyên cho kết quả nguyên**, phần dư bị bỏ đi:

```java
7 / 2        // 3
-7 / 2       // -3: làm tròn về phía 0
7 % 2        // 1: phép lấy dư
7 / 2.0      // 3.5: một vế là double
(double) 7 / 2   // 3.5: ép trước khi chia
(double) (7 / 2) // 3.0: chia nguyên trước, rồi mới ép
```

Lỗi hay gặp khi tính trung bình:

```java
int sum = 10, n = 4;
double avg = sum / n;            // 2.0: sai, vì sum / n đã là 2
double ok = (double) sum / n;    // 2.5: đúng
```

**Chia cho 0** hoạt động khác nhau giữa số nguyên và số thực:

| Phép tính | Kết quả |
|---|---|
| `10 / 0` | Ném `ArithmeticException: / by zero` |
| `10 % 0` | Ném `ArithmeticException` |
| `10.0 / 0` | `Infinity` |
| `-10.0 / 0` | `-Infinity` |
| `0.0 / 0` | `NaN` |

---

## 3.8 Tính toán với char

Vì `char` là số, khi tham gia phép tính nó được nâng lên `int`:

```java
'A' + 1                // 66, kiểu int
(char) ('A' + 1)       // 'B'
'a' - 'A'              // 32: khoảng cách giữa chữ thường và chữ hoa
'7' - '0'              // 7: chuyển ký tự chữ số thành số
```

Cẩn thận khi kết hợp với `String`:

```java
System.out.println('A' + 'B');        // 131: cộng hai số
System.out.println("" + 'A' + 'B');   // AB: nối chuỗi
```

---

## 3.9 Câu hỏi ôn tập

1. Phân biệt ép kiểu ngầm định và ép kiểu tường minh.
2. Vì sao `int` sang `float` là ép ngầm định nhưng vẫn có thể mất độ chính xác?
3. `(byte) 130` và `(byte) 300` bằng bao nhiêu? Giải thích.
4. `(int) -9.99` bằng bao nhiêu? Muốn làm tròn thì dùng gì?
5. Vì sao `byte z = x + y;` lỗi dù `x` và `y` đều là `byte`?
6. Vì sao `b += 5` hợp lệ còn `b = b + 5` thì không?
7. `double avg = 10 / 4;` cho kết quả gì? Sửa thế nào?
8. `10 / 0` và `10.0 / 0` khác nhau thế nào?
9. `System.out.println('A' + 'B')` in ra gì?
