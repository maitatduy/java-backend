# 4. Wrapper class

## Mục lục

1. [Wrapper class là gì](#41-wrapper-class-là-gì)
2. [Vì sao cần wrapper](#42-vì-sao-cần-wrapper)
3. [Autoboxing và unboxing](#43-autoboxing-và-unboxing)
4. [Unboxing null gây NullPointerException](#44-unboxing-null-gây-nullpointerexception)
5. [Integer cache và bẫy so sánh](#45-integer-cache-và-bẫy-so-sánh)
6. [Chuyển đổi giữa chuỗi và số](#46-chuyển-đổi-giữa-chuỗi-và-số)
7. [BigDecimal cho tiền tệ](#47-bigdecimal-cho-tiền-tệ)
8. [Chọn kiểu dữ liệu nào](#48-chọn-kiểu-dữ-liệu-nào)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Wrapper class là gì

Mỗi kiểu primitive có một **wrapper class** tương ứng trong package `java.lang`, dùng để **bọc** giá trị primitive thành object.

| Primitive | Wrapper |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

Chỉ có hai tên khác hẳn: `int` thành `Integer`, `char` thành `Character`. Các kiểu còn lại chỉ viết hoa chữ cái đầu.

Đặc điểm:

- Wrapper là **kiểu tham chiếu**, object nằm trên Heap, có thể là `null`.
- Wrapper là **bất biến**: giá trị bên trong không đổi sau khi tạo.
- Các wrapper số đều kế thừa class `Number`.

---

## 4.2 Vì sao cần wrapper

**Collection và generic chỉ làm việc với object**, không nhận primitive:

```java
List<int> a = new ArrayList<>();       // lỗi
List<Integer> b = new ArrayList<>();   // đúng
```

**Biểu diễn giá trị vắng mặt:** primitive luôn có giá trị, không phân biệt được "bằng 0" và "chưa có". Wrapper có thể là `null`.

```java
Integer discount = null;   // chưa có thông tin giảm giá
int d = 0;                 // không biết là giảm 0 hay chưa có
```

Đây là lý do entity ánh xạ với database thường dùng `Long id` thay vì `long id`: object mới chưa lưu thì `id` là `null`.

**Các method và hằng số tiện ích:**

```java
Integer.MAX_VALUE                // 2147483647
Integer.parseInt("42")           // chuỗi sang số
Integer.toBinaryString(10)       // "1010"
Character.isDigit('7')           // true
Character.toUpperCase('a')       // 'A'
Double.isNaN(x)
```

Đổi lại, wrapper **tốn bộ nhớ hơn** và **chậm hơn** primitive, vì mỗi giá trị là một object trên Heap. Khi không có lý do cụ thể, dùng primitive.

---

## 4.3 Autoboxing và unboxing

Từ Java 5, trình biên dịch tự động chuyển đổi giữa primitive và wrapper:

- **Autoboxing:** primitive sang wrapper.
- **Unboxing:** wrapper sang primitive.

```java
Integer boxed = 10;          // autoboxing, thực chất là Integer.valueOf(10)
int raw = boxed;             // unboxing, thực chất là boxed.intValue()

List<Integer> list = new ArrayList<>();
list.add(5);                 // autoboxing
int first = list.get(0);     // unboxing

Integer a = 5, b = 7;
int sum = a + b;             // unboxing cả hai rồi mới cộng
```

Autoboxing giúp code gọn nhưng che giấu việc tạo object. Trong vòng lặp lớn, dùng nhầm wrapper có thể làm chương trình chậm đi đáng kể:

```java
Long total = 0L;
for (long i = 0; i < 1_000_000; i++) {
    total += i;        // mỗi vòng unboxing, cộng, rồi boxing tạo object mới
}
```

Chỉ cần đổi `Long total` thành `long total` là hết vấn đề.

---

## 4.4 Unboxing null gây NullPointerException

Unboxing thực chất là gọi method trên object wrapper. Nếu wrapper đang là `null`, chương trình ném **`NullPointerException`**.

```java
Integer count = null;
int c = count;              // NullPointerException

Map<String, Integer> stock = new HashMap<>();
int qty = stock.get("apple");   // NullPointerException: key không tồn tại, get trả về null
```

Lỗi này khó phát hiện vì dòng code trông không hề gọi method nào. Cách phòng tránh:

- Kiểm tra `null` trước khi gán sang primitive.
- Dùng giá trị mặc định: `stock.getOrDefault("apple", 0)`.

---

## 4.5 Integer cache và bẫy so sánh

Khi autoboxing, Java gọi `Integer.valueOf`. Method này **dùng lại object có sẵn** cho các giá trị từ **-128 đến 127**, gọi là Integer cache. Ngoài phạm vi đó, mỗi lần boxing tạo một object mới.

```java
Integer a = 127, b = 127;
System.out.println(a == b);       // true: cùng object trong cache

Integer c = 128, d = 128;
System.out.println(c == d);       // false: hai object khác nhau
System.out.println(c.equals(d));  // true
```

Đây là câu hỏi phỏng vấn rất kinh điển. Bài học rút ra:

- **Luôn so sánh wrapper bằng `equals`**, không dùng `==`.
- Code dùng `==` có thể chạy đúng khi test với số nhỏ, rồi sai khi chạy thật với số lớn, rất khó tìm ra.

Các wrapper khác cũng có cache: `Byte`, `Short`, `Long` từ -128 đến 127, `Character` từ 0 đến 127, `Boolean` chỉ có hai object `TRUE` và `FALSE`. `Float` và `Double` không có cache.

Không nên dùng `new Integer(5)`. Constructor này đã bị đánh dấu deprecated từ Java 9, hãy dùng `Integer.valueOf(5)` hoặc autoboxing.

---

## 4.6 Chuyển đổi giữa chuỗi và số

Dữ liệu từ bàn phím, file, request HTTP đều đến dưới dạng chuỗi, nên chuyển đổi chuỗi và số là thao tác rất thường gặp.

**Chuỗi sang số:**

| Method | Trả về |
|---|---|
| `Integer.parseInt("42")` | `int` |
| `Long.parseLong("42")` | `long` |
| `Double.parseDouble("3.5")` | `double` |
| `Boolean.parseBoolean("true")` | `boolean` |
| `Integer.valueOf("42")` | `Integer` |

Chuỗi không hợp lệ sẽ gây `NumberFormatException`:

```java
Integer.parseInt("abc");    // NumberFormatException
Integer.parseInt(" 42");    // NumberFormatException: có khoảng trắng
Integer.parseInt("3.5");    // NumberFormatException: không phải số nguyên
Integer.parseInt("42".trim());  // 42
```

Khi chuyển dữ liệu do người dùng nhập, luôn chuẩn bị xử lý exception này.

Chuyển theo hệ cơ số khác: `Integer.parseInt("FF", 16)` cho 255, `Integer.parseInt("1010", 2)` cho 10.

**Số sang chuỗi:**

```java
String a = String.valueOf(42);
String b = Integer.toString(42);
String c = "" + 42;          // chạy được nhưng không nên dùng
```

---

## 4.7 BigDecimal cho tiền tệ

Như đã thấy ở ghi chú số 1, `double` có sai số. Với tiền tệ, sai số dù rất nhỏ cũng không chấp nhận được. Java cung cấp **`BigDecimal`** trong package `java.math` để tính toán số thập phân chính xác.

```java
BigDecimal a = new BigDecimal("0.1");
BigDecimal b = new BigDecimal("0.2");
System.out.println(a.add(b));    // 0.3
```

Những quy tắc quan trọng:

- **Tạo từ chuỗi, không tạo từ `double`.** `new BigDecimal(0.1)` mang theo nguyên sai số của `double`: 0.1000000000000000055511151231257827.... Có thể dùng `BigDecimal.valueOf(0.1)`, method này đi qua chuỗi nên cho kết quả 0.1.
- **Bất biến:** các phép `add`, `subtract`, `multiply`, `divide` trả về object mới, phải gán lại kết quả.
- **Phép chia cần chỉ định cách làm tròn** nếu kết quả là số thập phân vô hạn, nếu không sẽ ném `ArithmeticException`:

```java
BigDecimal ten = new BigDecimal("10");
BigDecimal three = new BigDecimal("3");
ten.divide(three, 2, RoundingMode.HALF_UP);   // 3.33
```

- **So sánh bằng `compareTo`**, không dùng `equals`. `equals` so sánh cả số chữ số thập phân, nên `new BigDecimal("2.0").equals(new BigDecimal("2.00"))` là `false`, trong khi `compareTo` trả về 0.

Với số nguyên vượt cả phạm vi `long`, dùng **`BigInteger`**.

---

## 4.8 Chọn kiểu dữ liệu nào

| Dữ liệu | Nên dùng | Lý do |
|---|---|---|
| Đếm, chỉ số, tuổi, số lượng | `int` | Đủ lớn, nhanh |
| Id trong database | `long`, hoặc `Long` trong entity | Có thể vượt 2,1 tỷ, entity mới cần `null` |
| Thời gian tính bằng mili giây | `long` | `System.currentTimeMillis` trả về `long` |
| Đo lường, khoa học, tọa độ | `double` | Chấp nhận sai số nhỏ |
| Tiền tệ | `BigDecimal` | Chính xác tuyệt đối |
| Đúng sai | `boolean` | |
| Một ký tự | `char` | |
| Văn bản | `String` | |
| Phần tử trong Collection | Wrapper: `Integer`, `Long` | Collection chỉ nhận object |
| Giá trị có thể không có | Wrapper hoặc `Optional` | Primitive không nhận `null` |

---

## 4.9 Câu hỏi ôn tập

1. Kể tên wrapper của 8 kiểu primitive. Hai tên nào khác hẳn tên primitive?
2. Vì sao `List<int>` không hợp lệ?
3. Autoboxing và unboxing là gì? Trình biên dịch thực chất gọi method nào?
4. Vì sao `int qty = map.get("key");` có thể gây `NullPointerException`?
5. Vì sao `Integer c = 128, d = 128; c == d` là `false` còn với 127 lại là `true`?
6. `Integer.parseInt(" 42")` có chạy được không?
7. Vì sao nên tạo `BigDecimal` từ chuỗi thay vì từ `double`?
8. Vì sao so sánh `BigDecimal` nên dùng `compareTo`?
9. Entity ánh xạ database nên dùng `long id` hay `Long id`? Vì sao?
