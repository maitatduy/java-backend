# 4. Định dạng, ký tự và chuyển đổi

## Mục lục

1. [String.format và printf](#41-stringformat-và-printf)
2. [Escape sequence và text block](#42-escape-sequence-và-text-block)
3. [char và lớp Character](#43-char-và-lớp-character)
4. [Chuyển đổi giữa chuỗi và số](#44-chuyển-đổi-giữa-chuỗi-và-số)
5. [Regex cơ bản](#45-regex-cơ-bản)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 String.format và printf

```java
String s = String.format("%s có %d sản phẩm, giá %.2f", "Shop", 5, 19.5);
// "Shop có 5 sản phẩm, giá 19.50"

System.out.printf("%-10s|%5d|%n", "An", 42);    // in luôn, không trả về chuỗi
String t = "%s: %d".formatted("tuổi", 20);      // Java 15
```

| Định dạng | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `%s` | Chuỗi, mọi object | `"%s", "An"` | `An` |
| `%d` | Số nguyên | `"%d", 42` | `42` |
| `%f` | Số thực, mặc định 6 chữ số lẻ | `"%f", 1.5` | `1.500000` |
| `%.2f` | 2 chữ số sau dấu chấm | `"%.2f", 3.14159` | `3.14` |
| `%5d` | Rộng 5, căn phải | `"%5d", 42` | `   42` |
| `%-5d` | Rộng 5, căn trái | `"%-5d", 42` | `42   ` |
| `%05d` | Thêm số 0 phía trước | `"%05d", 42` | `00042` |
| `%,d` | Dấu phân cách hàng nghìn | `"%,d", 1234567` | `1,234,567` |
| `%x` | Hệ 16 | `"%x", 255` | `ff` |
| `%b` | boolean | `"%b", true` | `true` |
| `%c` | Ký tự | `"%c", 'A'` | `A` |
| `%n` | Xuống dòng theo hệ điều hành | | |
| `%%` | Ký tự `%` | `"%d%%", 50` | `50%` |

Sai kiểu sẽ ném exception lúc chạy: `String.format("%d", 1.5)` ném `IllegalFormatConversionException`.

---

## 4.2 Escape sequence và text block

### Escape sequence

| Viết | Ý nghĩa |
|---|---|
| `\n` | Xuống dòng |
| `\t` | Tab |
| `\"` | Dấu nháy kép |
| `\'` | Dấu nháy đơn |
| `\\` | Dấu gạch chéo ngược |
| `\u00E9` | Ký tự Unicode theo mã |

```java
String path = "C:\\Users\\an";             // C:\Users\an
String quote = "Anh ấy nói \"chào\"";
```

### Text block

Từ Java 15, chuỗi nhiều dòng viết bằng ba dấu nháy kép:

```java
String json = """
        {
          "name": "An",
          "age": 20
        }
        """;
```

- Dòng mở `"""` phải xuống dòng ngay.
- Khoảng thụt lề chung của các dòng bị bỏ đi, căn theo dòng thụt ít nhất, kể cả dòng `"""` đóng.
- Không cần escape dấu nháy kép bên trong.
- Rất tiện cho JSON, SQL, HTML trong code và trong test.

---

## 4.3 char và lớp Character

`char` là một ký tự UTF-16, thực chất là số nguyên không dấu 16 bit:

```java
char c = 'A';
int code = c;               // 65
char next = (char) (c + 1); // 'B'
char d = '7';
int digit = d - '0';        // 7, cách đổi ký tự số thành số
```

Lớp `Character` có các method kiểm tra và chuyển đổi:

```java
Character.isDigit('7')          // true
Character.isLetter('a')         // true
Character.isLetterOrDigit('_')  // false
Character.isWhitespace(' ')     // true
Character.isUpperCase('A')      // true
Character.toUpperCase('a')      // 'A'
Character.getNumericValue('7')  // 7
```

Đếm loại ký tự trong chuỗi:

```java
int letters = 0, digits = 0;
for (char ch : s.toCharArray()) {
    if (Character.isLetter(ch)) letters++;
    else if (Character.isDigit(ch)) digits++;
}
```

Phân biệt `'A'` là `char` và `"A"` là `String`. `'A' + 'B'` là phép cộng số, ra `131`, không phải `"AB"`.

---

## 4.4 Chuyển đổi giữa chuỗi và số

### Từ chuỗi sang số

```java
int a = Integer.parseInt("42");             // int
double b = Double.parseDouble("3.14");      // double
long c = Long.parseLong("10000000000");
boolean d = Boolean.parseBoolean("TRUE");   // true, không phân biệt hoa thường
Integer e = Integer.valueOf("42");          // Integer, kiểu wrapper
int f = Integer.parseInt("ff", 16);         // 255
```

Chuỗi không hợp lệ ném `NumberFormatException`:

```java
Integer.parseInt("12a")     // NumberFormatException
Integer.parseInt(" 42")     // NumberFormatException, khoảng trắng không được phép
Integer.parseInt("42".strip())   // nên strip trước
```

Xử lý dữ liệu người dùng nhập:

```java
try {
    int age = Integer.parseInt(input.strip());
} catch (NumberFormatException e) {
    System.out.println("Không phải số hợp lệ");
}
```

### Từ số sang chuỗi

```java
String s1 = String.valueOf(42);         // cách rõ ràng nhất
String s2 = Integer.toString(42);
String s3 = "" + 42;                    // chạy được nhưng không rõ ý
String s4 = Integer.toBinaryString(10); // "1010"
```

### Giữa chuỗi và mảng ký tự

```java
char[] chars = "abc".toCharArray();
String back = new String(chars);
String back2 = String.valueOf(chars);
```

---

## 4.5 Regex cơ bản

**Regex**, viết tắt của regular expression, là mẫu để khớp chuỗi. `matches` kiểm tra **toàn bộ** chuỗi có khớp mẫu không:

```java
"12345".matches("\\d+")                 // true, toàn chữ số
"0912345678".matches("0\\d{9}")         // true, số điện thoại 10 số bắt đầu bằng 0
"an@mail.com".matches("[\\w.]+@[\\w.]+\\.\\w+")   // true, kiểm tra email đơn giản
```

| Mẫu | Khớp |
|---|---|
| `\d` | Một chữ số |
| `\w` | Chữ cái, chữ số hoặc `_` |
| `\s` | Khoảng trắng |
| `.` | Mọi ký tự |
| `[abc]` | Một trong `a`, `b`, `c` |
| `[a-z]` | Một chữ thường |
| `+` | Một hoặc nhiều lần |
| `*` | Không hoặc nhiều lần |
| `?` | Không hoặc một lần |
| `{n}` | Đúng `n` lần |
| `^`, `$` | Đầu chuỗi, cuối chuỗi |

Trong chuỗi Java, dấu `\` phải viết hai lần, nên `\d` viết thành `"\\d"`.

Khi dùng một mẫu nhiều lần, biên dịch sẵn bằng `Pattern` để nhanh hơn:

```java
Pattern phone = Pattern.compile("0\\d{9}");
boolean ok = phone.matcher(input).matches();
```

---

## 4.6 Câu hỏi ôn tập

1. Định dạng `%-10s`, `%05d`, `%.2f`, `%,d` có nghĩa gì?
2. `printf` và `String.format` khác nhau thế nào?
3. Text block là gì? Nêu một trường hợp nên dùng.
4. Đổi ký tự `'7'` thành số `7` thế nào?
5. `'A' + 'B'` cho kết quả gì? `"" + 'A' + 'B'` thì sao?
6. `Integer.parseInt(" 42")` có chạy không?
7. `parseInt` và `valueOf` khác nhau thế nào?
8. Vì sao `\d` trong Java phải viết `"\\d"`?
9. Viết regex kiểm tra chuỗi chỉ gồm 6 chữ số.
