# 2. Toán tử so sánh và toán tử logic

## Mục lục

1. [Toán tử so sánh](#21-toán-tử-so-sánh)
2. [So sánh primitive và so sánh object](#22-so-sánh-primitive-và-so-sánh-object)
3. [So sánh số thực](#23-so-sánh-số-thực)
4. [Toán tử logic](#24-toán-tử-logic)
5. [Short-circuit](#25-short-circuit)
6. [Toán tử logic không short-circuit](#26-toán-tử-logic-không-short-circuit)
7. [Toán tử ba ngôi](#27-toán-tử-ba-ngôi)
8. [Toán tử instanceof](#28-toán-tử-instanceof)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 Toán tử so sánh

Toán tử so sánh, còn gọi là toán tử quan hệ, so sánh hai giá trị và **luôn trả về `boolean`**.

| Toán tử | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `==` | Bằng | `5 == 5` | `true` |
| `!=` | Khác | `5 != 3` | `true` |
| `>` | Lớn hơn | `5 > 3` | `true` |
| `<` | Nhỏ hơn | `5 < 3` | `false` |
| `>=` | Lớn hơn hoặc bằng | `5 >= 5` | `true` |
| `<=` | Nhỏ hơn hoặc bằng | `4 <= 3` | `false` |

Một số điểm cần nhớ:

- `>`, `<`, `>=`, `<=` chỉ dùng cho **kiểu số** và `char`. Không dùng được với `boolean` hay `String`.
- `==` và `!=` dùng được với mọi kiểu, nhưng ý nghĩa khác nhau giữa primitive và object.
- Khi so sánh hai kiểu số khác nhau, Java **nâng kiểu** trước rồi mới so sánh:

```java
5 == 5.0        // true: 5 được nâng thành 5.0
'A' == 65       // true: 'A' có mã 65
'a' < 'b'       // true: so sánh mã ký tự
```

- Không viết được chuỗi so sánh như toán học:

```java
int age = 20;
if (18 <= age <= 60) { }        // lỗi: 18 <= age là boolean, không so với 60 được
if (age >= 18 && age <= 60) { } // đúng
```

---

## 2.2 So sánh primitive và so sánh object

| Kiểu | `==` so sánh gì |
|---|---|
| Primitive | **Giá trị** |
| Tham chiếu | **Địa chỉ**: hai biến có trỏ tới cùng một object hay không |

```java
int a = 1000, b = 1000;
a == b                      // true

String s1 = new String("Java");
String s2 = new String("Java");
s1 == s2                    // false: hai object khác nhau
s1.equals(s2)               // true: cùng nội dung

Integer x = 1000, y = 1000;
x == y                      // false: ngoài Integer cache
x.equals(y)                 // true
```

Quy tắc: **so sánh nội dung object luôn dùng `equals`**. Chỉ dùng `==` với object khi thật sự muốn biết hai biến có trỏ cùng một object không, hoặc khi so với `null`.

Nếu biến có thể là `null`, đặt giá trị chắc chắn khác `null` lên trước, hoặc dùng `Objects.equals`:

```java
"admin".equals(role)        // an toàn khi role là null
Objects.equals(a, b)        // an toàn khi a hoặc b là null
role.equals("admin")        // NPE nếu role là null
```

Chi tiết về `String` và Integer cache đã có ở bài [Kiểu dữ liệu](../../02-data-types/notes/README.md).

---

## 2.3 So sánh số thực

Số thực có sai số nên **không so sánh bằng `==`** sau khi tính toán:

```java
0.1 + 0.2 == 0.3                    // false
0.1 + 0.2                           // 0.30000000000000004
```

Cách đúng là so sánh **độ chênh lệch** với một sai số cho phép, thường gọi là epsilon:

```java
double a = 0.1 + 0.2, b = 0.3;
final double EPS = 1e-9;
Math.abs(a - b) < EPS               // true
```

Với tiền tệ, dùng `BigDecimal` và so sánh bằng `compareTo`.

### NaN

`NaN` là giá trị đặc biệt và **không bằng chính nó**:

```java
double nan = 0.0 / 0;
nan == nan                  // false
nan != nan                  // true
nan > 0, nan < 0            // đều false
Double.isNaN(nan)           // true: cách kiểm tra đúng
```

---

## 2.4 Toán tử logic

Toán tử logic làm việc với **toán hạng `boolean`** và trả về `boolean`.

| Toán tử | Tên | Đúng khi |
|---|---|---|
| `&&` | AND, và | Cả hai vế đều đúng |
| `\|\|` | OR, hoặc | Ít nhất một vế đúng |
| `!` | NOT, phủ định | Vế duy nhất sai |

Bảng chân trị:

| `a` | `b` | `a && b` | `a \|\| b` | `!a` |
|---|---|---|---|---|
| `true` | `true` | `true` | `true` | `false` |
| `true` | `false` | `false` | `true` | `false` |
| `false` | `true` | `false` | `true` | `true` |
| `false` | `false` | `false` | `false` | `true` |

```java
int age = 25;
boolean hasTicket = true;

boolean canEnter = age >= 18 && hasTicket;      // true
boolean isSpecial = age < 6 || age > 65;        // false
boolean isAdult = !(age < 18);                  // true
```

Không như C, Java **không tự chuyển số sang `boolean`**:

```java
int count = 5;
if (count) { }          // lỗi biên dịch
if (count > 0) { }      // đúng
```

Hai quy tắc De Morgan giúp viết lại điều kiện phủ định cho dễ đọc:

```java
!(a && b)  ==  !a || !b
!(a || b)  ==  !a && !b

// ví dụ
!(age >= 18 && hasTicket)   // tương đương
age < 18 || !hasTicket
```

---

## 2.5 Short-circuit

`&&` và `||` là toán tử **short-circuit**, còn gọi là đánh giá ngắn mạch: nếu vế trái đã đủ để biết kết quả thì **vế phải không được tính**.

| Toán tử | Vế trái | Vế phải |
|---|---|---|
| `&&` | `false` | Bỏ qua, kết quả chắc chắn `false` |
| `\|\|` | `true` | Bỏ qua, kết quả chắc chắn `true` |

### Ứng dụng: tránh NullPointerException

```java
String s = null;

if (s != null && s.length() > 0) {
    // an toàn: s là null nên vế phải không chạy
}

if (s == null || s.isEmpty()) {
    // an toàn: s là null nên vế phải không chạy
}
```

Thứ tự hai vế rất quan trọng. Đảo ngược lại sẽ ném NPE:

```java
if (s.length() > 0 && s != null) { }    // NPE khi s là null
```

### Ứng dụng: tránh chia cho 0

```java
if (count != 0 && total / count > 10) { }
```

### Ứng dụng: đặt điều kiện rẻ lên trước

Nếu một vế tốn nhiều công, ví dụ gọi database, hãy đặt điều kiện đơn giản lên trước để có cơ hội bỏ qua vế đắt:

```java
if (user.isActive() && repository.hasPermission(user, resource)) { }
```

### Lưu ý về tác dụng phụ

Vì vế phải có thể không chạy, đừng đặt các lệnh làm thay đổi trạng thái vào đó:

```java
int i = 0;
if (false && ++i > 0) { }
System.out.println(i);      // 0: ++i không bao giờ chạy
```

---

## 2.6 Toán tử logic không short-circuit

`&`, `|` và `^` vốn là toán tử bit, nhưng khi dùng với `boolean` chúng là toán tử logic và **luôn tính cả hai vế**.

| Toán tử | Với boolean | Short-circuit |
|---|---|---|
| `&` | AND | Không |
| `\|` | OR | Không |
| `^` | XOR: đúng khi hai vế **khác nhau** | Không |

```java
String s = null;
if (s != null & s.length() > 0) { }   // NPE: vế phải vẫn chạy

true ^ false        // true
true ^ true         // false
```

Trong code thông thường, **luôn dùng `&&` và `||`**. `&` và `|` với `boolean` chỉ dùng khi cố ý muốn cả hai vế được chạy, trường hợp này rất hiếm và dễ gây hiểu nhầm.

---

## 2.7 Toán tử ba ngôi

Toán tử ba ngôi, tiếng Anh là ternary operator hoặc conditional operator, là toán tử duy nhất có ba toán hạng:

```text
điều kiện ? giá trị khi đúng : giá trị khi sai
```

```java
int a = 7, b = 3;
int max = a > b ? a : b;                        // 7

String label = age >= 18 ? "Người lớn" : "Trẻ em";

System.out.println("Có " + n + (n == 1 ? " item" : " items"));
```

Đây là **biểu thức**, có giá trị, nên dùng được ở vế phải phép gán, trong tham số method, trong `return`. Còn `if else` là **câu lệnh**, không cho ra giá trị.

```java
// if else
String status;
if (score >= 5) {
    status = "Đạt";
} else {
    status = "Trượt";
}

// ba ngôi: gọn hơn
String status = score >= 5 ? "Đạt" : "Trượt";
```

### Lồng ba ngôi

Toán tử ba ngôi kết hợp **từ phải sang trái**, nên có thể lồng nhau:

```java
String grade = score >= 8 ? "Giỏi"
             : score >= 6.5 ? "Khá"
             : score >= 5 ? "Trung bình"
             : "Yếu";
```

Từ hai tầng trở lên thì nên chuyển sang `if else` hoặc `switch` cho dễ đọc.

### Bẫy kiểu dữ liệu

Hai nhánh của ba ngôi phải có kiểu tương thích. Nếu cả hai là số, Java sẽ **nâng kiểu** cho cả biểu thức:

```java
Object o = true ? 1 : 2.0;
System.out.println(o);              // 1.0, không phải 1
```

Nếu một nhánh là wrapper có giá trị `null` và nhánh kia là primitive, Java sẽ unboxing và ném NPE:

```java
Integer cached = null;
int value = cached != null ? cached : 0;    // an toàn
Integer v2 = flag ? cached : 0;             // NPE khi flag là true
```

Ở dòng cuối, kiểu của biểu thức là `int` vì nhánh `0` là `int`, nên `cached` bị unboxing dù biến nhận là `Integer`.

---

## 2.8 Toán tử instanceof

`instanceof` kiểm tra một object có phải là **instance của một kiểu** hay không, trả về `boolean`.

```java
Object obj = "Hello";

obj instanceof String       // true
obj instanceof Object       // true: String là con của Object
obj instanceof Integer      // false
```

Với `null`, kết quả luôn là `false` và **không ném exception**:

```java
Object nothing = null;
nothing instanceof String   // false
```

### Pattern matching cho instanceof

Trước Java 16, sau khi kiểm tra phải ép kiểu thủ công:

```java
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}
```

Từ Java 16, có thể khai báo biến ngay trong điều kiện:

```java
if (obj instanceof String s) {
    System.out.println(s.length());     // s đã có kiểu String
}

if (obj instanceof String s && s.length() > 3) {
    // s dùng được ở vế phải của &&
}
```

Công dụng chính là **kiểm tra trước khi ép kiểu** để tránh `ClassCastException`. Phần này sẽ gặp lại nhiều ở bài OOP, khi làm việc với kế thừa và đa hình.

---

## 2.9 Câu hỏi ôn tập

1. Toán tử so sánh trả về kiểu gì? `>` có dùng được với `String` không?
2. Vì sao `18 <= age <= 60` lỗi biên dịch? Viết lại cho đúng.
3. `==` với primitive và với object khác nhau thế nào?
4. Vì sao nên viết `"admin".equals(role)` thay vì `role.equals("admin")`?
5. So sánh hai số `double` sau khi tính toán thế nào cho đúng?
6. `Double.NaN == Double.NaN` trả về gì? Kiểm tra `NaN` bằng cách nào?
7. Short-circuit là gì? Cho ví dụ dùng nó để tránh NPE.
8. `&&` và `&` khác nhau thế nào khi dùng với `boolean`?
9. `true ? 1 : 2.0` có giá trị gì? Vì sao?
10. `null instanceof String` trả về gì? Pattern matching cho `instanceof` giúp gì?
