# 3. So sánh và cache

## Mục lục

1. [So sánh bằng == và equals](#31-so-sánh-bằng--và-equals)
2. [Integer cache](#32-integer-cache)
3. [equals giữa hai kiểu wrapper khác nhau](#33-equals-giữa-hai-kiểu-wrapper-khác-nhau)
4. [So sánh lớn nhỏ](#34-so-sánh-lớn-nhỏ)
5. [NaN và số 0 âm](#35-nan-và-số-0-âm)
6. [Wrapper làm khóa của Map và Set](#36-wrapper-làm-khóa-của-map-và-set)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 So sánh bằng == và equals

| Phép so sánh | Ý nghĩa |
|---|---|
| `int == int` | So sánh giá trị |
| `Integer == int` | Unboxing rồi so sánh giá trị |
| `Integer == Integer` | So sánh **tham chiếu**, có phải cùng một object |
| `a.equals(b)` | So sánh giá trị, an toàn |

```java
Integer a = 1000, b = 1000;
int c = 1000;

a == c          // true: unboxing a
a == b          // false: hai object khác nhau
a.equals(b)     // true
```

Quy tắc: **so sánh hai wrapper luôn dùng `equals`**, hoặc `Objects.equals(a, b)` nếu có thể `null`.

---

## 3.2 Integer cache

```java
Integer a = 127, b = 127;
a == b          // true

Integer c = 128, d = 128;
c == d          // false
```

Kết quả khác nhau vì `Integer.valueOf` **cache sẵn** các object từ **-128 tới 127**. Giá trị trong khoảng đó luôn trả về **cùng một object**, ngoài khoảng thì tạo object mới.

```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + 128];
    return new Integer(i);
}
```

Phạm vi cache của từng wrapper:

| Wrapper | Cache |
|---|---|
| `Byte`, `Short`, `Integer`, `Long` | -128 tới 127 |
| `Character` | 0 tới 127 |
| `Boolean` | `TRUE` và `FALSE` |
| `Float`, `Double` | Không cache |

Giới hạn trên của cache `Integer` có thể tăng bằng tùy chọn JVM `-XX:AutoBoxCacheMax`. Vì vậy **đừng bao giờ dựa vào** cache để so sánh bằng `==`.

Đây là lỗi kinh điển: test với dữ liệu nhỏ như id 1, 2, 3 thì chạy đúng, lên production với id 1000 thì sai.

```java
if (order.getUserId() == currentUser.getId()) { ... }   // Long == Long: sai với id lớn
if (order.getUserId().equals(currentUser.getId())) { ... }   // đúng
```

---

## 3.3 equals giữa hai kiểu wrapper khác nhau

`equals` của wrapper trả `false` nếu **khác class**, dù giá trị bằng nhau:

```java
Long id = 127L;
id.equals(127)          // false: 127 được bọc thành Integer
id.equals(127L)         // true

Integer i = 5;
Long l = 5L;
i.equals(l)             // false
i.longValue() == l      // true
```

Lỗi hay gặp với `Map<Long, User>`:

```java
Map<Long, User> users = ...;
users.get(1);           // null! khóa 1 là Integer, không bao giờ equals một Long
users.get(1L);          // đúng
```

Trình biên dịch không báo lỗi vì `get` nhận `Object`. IDE thường cảnh báo, hãy để ý.

---

## 3.4 So sánh lớn nhỏ

```java
Integer a = 1000, b = 2000;
a < b                       // true: <, > tự unboxing
a.compareTo(b)              // -1
Integer.compare(3, 7)       // -1
```

Dùng `Integer.compare` thay vì phép trừ trong `compareTo` và `Comparator`:

```java
(x, y) -> x - y                     // SAI khi tràn số: Integer.MIN_VALUE - 1
(x, y) -> Integer.compare(x, y)     // đúng
Comparator.comparingInt(User::getAge)   // đúng và gọn
```

Các method tiện ích khác:

```java
Integer.max(3, 7);      // 7
Integer.min(3, 7);      // 3
Integer.sum(3, 7);      // 10, tiện làm method reference: reduce(0, Integer::sum)
Integer.signum(-5);     // -1
```

---

## 3.5 NaN và số 0 âm

Với `double`, phép `==` và `equals` có kết quả khác nhau ở hai trường hợp đặc biệt:

| Biểu thức | Kết quả | Lý do |
|---|---|---|
| `Double.NaN == Double.NaN` | `false` | Chuẩn IEEE 754: NaN không bằng chính nó |
| `Double.valueOf(Double.NaN).equals(Double.NaN)` | `true` | `equals` so sánh theo bit |
| `0.0 == -0.0` | `true` | Chuẩn IEEE 754 |
| `Double.valueOf(0.0).equals(-0.0)` | `false` | Bit khác nhau |
| `Double.compare(0.0, -0.0)` | `1` | Coi `0.0` lớn hơn `-0.0` |

Kiểm tra NaN đúng cách:

```java
double r = 0.0 / 0.0;       // NaN
r == Double.NaN             // false, luôn luôn
Double.isNaN(r)             // true
Double.isFinite(1 / 0.0)    // false, là Infinity
```

`equals` được thiết kế như vậy để `Double` dùng được làm khóa `HashMap`: một khóa phải luôn bằng chính nó.

---

## 3.6 Wrapper làm khóa của Map và Set

Wrapper ghi đè đúng `equals` và `hashCode` nên là khóa tốt:

```java
Map<Integer, String> names = new HashMap<>();
names.put(1000, "An");
names.get(1000);            // "An": hai object 1000 khác nhau nhưng equals và hashCode bằng nhau
```

`hashCode` của `Integer` chính là giá trị của nó. `hashCode` của `Boolean` là `1231` cho `true` và `1237` cho `false`.

Cẩn thận khi trộn kiểu khóa như đã nói ở mục 3.3, và cẩn thận với khóa `Double` do sai số làm tròn:

```java
Map<Double, String> m = new HashMap<>();
m.put(0.1 + 0.2, "x");
m.get(0.3);                 // null: 0.1 + 0.2 là 0.30000000000000004
```

---

## 3.7 Câu hỏi ôn tập

1. `Integer == Integer` so sánh gì? `Integer == int` thì sao?
2. Vì sao `Integer a = 127, b = 127; a == b` là `true` nhưng với `128` là `false`?
3. Phạm vi cache của `Integer`, `Character`, `Double` là gì?
4. `Long id = 127L; id.equals(127)` trả về gì? Vì sao?
5. `Map<Long, User>`, gọi `users.get(1)` có vấn đề gì?
6. Vì sao không viết `Comparator` bằng phép trừ?
7. Kiểm tra một `double` có phải NaN thế nào?
8. Vì sao `Double.equals` coi NaN bằng NaN, khác với `==`?
