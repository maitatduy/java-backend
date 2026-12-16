# 4. Method tiện ích và BigDecimal

## Mục lục

1. [Chuyển chuỗi sang số](#41-chuyển-chuỗi-sang-số)
2. [Chuyển số sang chuỗi và hệ cơ số](#42-chuyển-số-sang-chuỗi-và-hệ-cơ-số)
3. [Hằng số MIN và MAX](#43-hằng-số-min-và-max)
4. [Class Character](#44-class-character)
5. [BigDecimal cho tiền tệ](#45-bigdecimal-cho-tiền-tệ)
6. [BigInteger cho số rất lớn](#46-biginteger-cho-số-rất-lớn)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Chuyển chuỗi sang số

| Method | Trả về | Ví dụ |
|---|---|---|
| `Integer.parseInt(s)` | `int` | `parseInt("42")` |
| `Integer.valueOf(s)` | `Integer` | `valueOf("42")` |
| `Long.parseLong(s)` | `long` | |
| `Double.parseDouble(s)` | `double` | `parseDouble("1e3")` là `1000.0` |
| `Boolean.parseBoolean(s)` | `boolean` | Chỉ `"true"` không phân biệt hoa thường là `true` |

```java
Integer.parseInt("0012")        // 12
Integer.parseInt(" 12")         // NumberFormatException: có khoảng trắng
Integer.parseInt("12.5")        // NumberFormatException
Integer.parseInt("")            // NumberFormatException
Integer.parseInt(null)          // NumberFormatException, không phải NPE
Integer.parseInt("3000000000")  // NumberFormatException: vượt quá int
Boolean.parseBoolean("YES")     // false, không ném lỗi
```

Luôn `strip()` dữ liệu người dùng nhập và bắt `NumberFormatException`:

```java
static OptionalInt tryParse(String s) {
    if (s == null) return OptionalInt.empty();
    try {
        return OptionalInt.of(Integer.parseInt(s.strip()));
    } catch (NumberFormatException e) {
        return OptionalInt.empty();
    }
}
```

---

## 4.2 Chuyển số sang chuỗi và hệ cơ số

```java
String.valueOf(42)              // "42", cách khuyên dùng
Integer.toString(42)            // "42"
"" + 42                         // "42", được nhưng kém rõ ràng
```

Hệ cơ số khác:

```java
Integer.toBinaryString(10)      // "1010"
Integer.toHexString(255)        // "ff"
Integer.toOctalString(8)        // "10"
Integer.toString(255, 36)       // "73", hệ 36

Integer.parseInt("ff", 16)      // 255
Integer.parseInt("1010", 2)     // 10
```

Các method thao tác bit hữu ích:

```java
Integer.bitCount(7)             // 3: số bit 1
Integer.highestOneBit(100)      // 64
Integer.reverse(1)              // -2147483648
```

---

## 4.3 Hằng số MIN và MAX

| Hằng số | Giá trị |
|---|---|
| `Integer.MAX_VALUE` | 2 147 483 647, khoảng 2,1 tỷ |
| `Integer.MIN_VALUE` | -2 147 483 648 |
| `Long.MAX_VALUE` | Khoảng 9,2 tỷ tỷ |
| `Double.MAX_VALUE` | Khoảng 1,8 nhân 10 mũ 308 |
| `Double.MIN_VALUE` | Số **dương** nhỏ nhất, khoảng 4,9 nhân 10 mũ -324, không phải số âm |

Tràn số không báo lỗi:

```java
Integer.MAX_VALUE + 1           // -2147483648
Math.addExact(Integer.MAX_VALUE, 1)     // ArithmeticException: integer overflow
```

Dùng `Math.addExact`, `Math.multiplyExact`, `Math.toIntExact` khi tràn số là lỗi nghiêm trọng, như tính tiền.

Giá trị khởi tạo khi tìm nhỏ nhất, lớn nhất:

```java
int min = Integer.MAX_VALUE;
int max = Integer.MIN_VALUE;
for (int x : arr) {
    min = Math.min(min, x);
    max = Math.max(max, x);
}
```

---

## 4.4 Class Character

| Method | Ý nghĩa |
|---|---|
| `Character.isDigit(c)` | Là chữ số |
| `Character.isLetter(c)` | Là chữ cái, kể cả chữ có dấu tiếng Việt |
| `Character.isLetterOrDigit(c)` | Chữ hoặc số |
| `Character.isWhitespace(c)` | Khoảng trắng, tab, xuống dòng |
| `Character.isUpperCase(c)`, `isLowerCase(c)` | Hoa, thường |
| `Character.toUpperCase(c)`, `toLowerCase(c)` | Đổi hoa thường |
| `Character.getNumericValue(c)` | `'7'` thành `7` |

```java
static boolean isStrongPassword(String pw) {
    boolean upper = false, lower = false, digit = false;
    for (char c : pw.toCharArray()) {
        if (Character.isUpperCase(c)) upper = true;
        else if (Character.isLowerCase(c)) lower = true;
        else if (Character.isDigit(c)) digit = true;
    }
    return pw.length() >= 8 && upper && lower && digit;
}
```

`c - '0'` cũng chuyển chữ số sang số, nhưng chỉ đúng với chữ số ASCII.

---

## 4.5 BigDecimal cho tiền tệ

`double` không biểu diễn chính xác được số thập phân:

```java
0.1 + 0.2                       // 0.30000000000000004
new BigDecimal(0.1)             // 0.1000000000000000055511151231257827021181583404541015625
```

`BigDecimal` biểu diễn **chính xác** số thập phân, bắt buộc dùng cho **tiền**:

```java
BigDecimal price = new BigDecimal("19.99");         // tạo từ CHUỖI
BigDecimal qty = BigDecimal.valueOf(3);
BigDecimal total = price.multiply(qty);             // 59.97
BigDecimal withVat = total.multiply(new BigDecimal("1.1")).setScale(2, RoundingMode.HALF_UP);
```

Quy tắc khi dùng `BigDecimal`:

| Quy tắc | Lý do |
|---|---|
| Tạo bằng `new BigDecimal("0.1")` hoặc `BigDecimal.valueOf(0.1)` | `new BigDecimal(0.1)` mang theo sai số của `double` |
| Là bất biến, phải gán kết quả | `total.add(x);` không đổi `total` |
| Chia phải chỉ định làm tròn | `divide` không hết ném `ArithmeticException` |
| So sánh bằng `compareTo` | `equals` so cả scale: `2.50` khác `2.5` |

```java
new BigDecimal("10").divide(new BigDecimal("3"));
// ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result.
new BigDecimal("10").divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP);     // 3.33

new BigDecimal("2.50").equals(new BigDecimal("2.5"))        // false
new BigDecimal("2.50").compareTo(new BigDecimal("2.5"))     // 0
```

Một cách khác là lưu tiền bằng `long` theo đơn vị nhỏ nhất, như xu hoặc đồng. Tiền Việt Nam không có phần lẻ nên `long` đơn vị đồng khá phổ biến. Trong database, dùng kiểu `DECIMAL` ánh xạ sang `BigDecimal`.

---

## 4.6 BigInteger cho số rất lớn

`BigInteger` biểu diễn số nguyên **không giới hạn** kích thước:

```java
BigInteger big = BigInteger.valueOf(2).pow(100);
// 1267650600228229401496703205376

BigInteger fact = BigInteger.ONE;
for (int i = 2; i <= 50; i++) {
    fact = fact.multiply(BigInteger.valueOf(i));
}
```

Dùng cho mật mã, tổ hợp, giai thừa lớn. Chậm hơn nhiều so với `long`, chỉ dùng khi thật cần.

---

## 4.7 Câu hỏi ôn tập

1. `parseInt` và `valueOf` khác nhau thế nào?
2. `Integer.parseInt(" 12")` và `Boolean.parseBoolean("YES")` cho kết quả gì?
3. Chuyển `255` sang hệ 16 và ngược lại thế nào?
4. `Double.MIN_VALUE` có phải số âm nhỏ nhất không?
5. Phát hiện tràn số khi cộng hai `int` thế nào?
6. Vì sao không dùng `double` cho tiền?
7. Vì sao không tạo `BigDecimal` bằng `new BigDecimal(0.1)`?
8. So sánh hai `BigDecimal` thế nào? Vì sao không dùng `equals`?
9. Chia `BigDecimal` không hết thì sao? Sửa thế nào?
