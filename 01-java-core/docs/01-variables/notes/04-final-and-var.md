# 4. final và var

## Mục lục

1. [Từ khóa final](#41-từ-khóa-final)
2. [Hằng số với static final](#42-hằng-số-với-static-final)
3. [final với biến tham chiếu](#43-final-với-biến-tham-chiếu)
4. [Blank final](#44-blank-final)
5. [Effectively final](#45-effectively-final)
6. [Suy luận kiểu với var](#46-suy-luận-kiểu-với-var)
7. [Khi nào var không hợp lệ](#47-khi-nào-var-không-hợp-lệ)
8. [Khi nào nên và không nên dùng var](#48-khi-nào-nên-và-không-nên-dùng-var)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Từ khóa final

Biến được đánh dấu **`final`** chỉ được gán giá trị **đúng một lần**. Sau khi gán, mọi lệnh gán lại đều bị trình biên dịch từ chối.

```java
final int maxRetry = 3;
maxRetry = 5;   // lỗi: cannot assign a value to final variable maxRetry
```

`final` dùng được cho cả ba loại biến:

| Loại biến | Ý nghĩa của final |
|---|---|
| Biến cục bộ, tham số | Không gán lại trong method |
| Biến instance | Mỗi object được gán một lần, thường trong constructor, sau đó không đổi |
| Biến static | Gán một lần cho cả class, thường dùng làm hằng số |

Lợi ích của `final`:

- **Thể hiện ý định:** người đọc biết ngay giá trị này không đổi.
- **Bắt lỗi:** vô tình gán lại sẽ bị phát hiện khi biên dịch.
- **An toàn đa luồng:** field `final` được khởi tạo đúng cách sẽ được mọi thread nhìn thấy với giá trị đã gán, không cần đồng bộ thêm.
- **Nền tảng của object bất biến:** class mà mọi field đều `final` và không lộ dữ liệu có thể sửa ra ngoài, như `String`, rất dễ dùng an toàn.

---

## 4.2 Hằng số với static final

**Hằng số** trong Java được khai báo bằng `static final`:

```java
public class AppConfig {
    public static final int MAX_LOGIN_ATTEMPTS = 5;
    public static final double VAT_RATE = 0.1;
    public static final String APP_NAME = "java-core";
}
```

- `static`: chỉ có một bản cho cả class, không tốn bộ nhớ theo từng object.
- `final`: không thể thay đổi.
- Tên viết theo **UPPER_SNAKE_CASE**.
- Truy cập qua tên class: `AppConfig.MAX_LOGIN_ATTEMPTS`.

Dùng hằng số thay cho **magic number**, tức con số xuất hiện trực tiếp trong code mà không rõ ý nghĩa:

```java
if (attempts > 5) { }                          // 5 là gì?
if (attempts > MAX_LOGIN_ATTEMPTS) { }         // rõ ràng, sửa một chỗ là đủ
```

Khi hằng số kiểu primitive hoặc `String` được gán bằng giá trị biết trước lúc biên dịch, trình biên dịch sẽ **chép thẳng giá trị** vào nơi sử dụng. Hệ quả: nếu sửa giá trị hằng số trong một thư viện, các class dùng nó phải được biên dịch lại mới nhận giá trị mới.

---

## 4.3 final với biến tham chiếu

Đây là điểm hay bị hiểu sai và rất hay được hỏi khi phỏng vấn.

Với biến tham chiếu, `final` chỉ khóa **tham chiếu**, tức biến luôn trỏ tới cùng một object. Nó **không khóa nội dung** của object.

```java
final List<String> names = new ArrayList<>();
names.add("An");              // hợp lệ: sửa nội dung object
names.add("Binh");            // hợp lệ
names = new ArrayList<>();    // lỗi: không được trỏ sang object khác
```

```java
final int[] scores = {1, 2, 3};
scores[0] = 100;              // hợp lệ
scores = new int[5];          // lỗi
```

Muốn nội dung cũng không đổi được, phải dùng thêm cấu trúc bất biến, ví dụ `List.of("An", "Binh")`. Danh sách tạo bằng `List.of` sẽ ném `UnsupportedOperationException` khi gọi `add`.

---

## 4.4 Blank final

**Blank final** là biến `final` khai báo mà chưa gán ngay. Java cho phép điều này, miễn là biến được gán **đúng một lần** trước khi dùng.

Với biến cục bộ:

```java
final String level;
if (score >= 8) {
    level = "Giỏi";
} else {
    level = "Khá";
}
```

Với field instance, phải gán trong **mọi constructor**:

```java
public class User {
    private final String id;

    public User(String id) {
        this.id = id;     // bắt buộc gán, nếu không sẽ lỗi biên dịch
    }
}
```

Đây là mẫu rất phổ biến trong Spring: các dependency được khai báo `private final` và nhận qua constructor.

Với field static, phải gán ngay khi khai báo hoặc trong khối `static`.

---

## 4.5 Effectively final

Một biến cục bộ **không khai báo `final`** nhưng **không bao giờ bị gán lại** sau lần khởi tạo được gọi là **effectively final**.

Khái niệm này quan trọng vì lambda và anonymous class, từ Java 8, chỉ được dùng biến cục bộ bên ngoài nếu biến đó là `final` hoặc effectively final:

```java
String prefix = "Hello ";                         // effectively final
Runnable r = () -> System.out.println(prefix);    // hợp lệ

String greeting = "Hi ";
greeting = "Hey ";                                // bị gán lại
Runnable r2 = () -> System.out.println(greeting); // lỗi biên dịch
```

Phần lambda sẽ học kỹ ở các chủ đề sau. Hiện tại chỉ cần nhớ tên gọi và ý nghĩa.

---

## 4.6 Suy luận kiểu với var

Từ **Java 10**, có thể dùng **`var`** thay cho tên kiểu khi khai báo biến cục bộ. Trình biên dịch tự **suy ra kiểu** từ giá trị ở vế phải.

```java
var count = 10;                          // int
var price = 9.99;                        // double
var name = "Duy";                        // String
var list = new ArrayList<String>();      // ArrayList<String>
var map = new HashMap<String, Integer>(); // HashMap<String, Integer>
```

Điều cần hiểu đúng:

- **Java vẫn là kiểu tĩnh.** `var` không phải kiểu động như trong JavaScript. Kiểu được xác định một lần lúc biên dịch và không đổi.

```java
var count = 10;
count = "mười";     // lỗi: count là int
```

- `var` chỉ là cách viết ngắn. Bytecode sinh ra **giống hệt** khi viết tên kiểu đầy đủ.
- `var` dùng được ở: biến cục bộ, biến trong `for` và `for-each`, biến trong `try-with-resources`. Từ Java 11 còn dùng được cho tham số lambda.

```java
for (var item : items) { }
for (var i = 0; i < 10; i++) { }
```

---

## 4.7 Khi nào var không hợp lệ

| Cách viết | Lý do |
|---|---|
| `var x;` | Không có giá trị để suy ra kiểu |
| `var y = null;` | `null` không mang kiểu cụ thể |
| `var a = 1, b = 2;` | Không khai báo nhiều biến trong một câu lệnh |
| `var arr = {1, 2, 3};` | Khởi tạo mảng rút gọn cần biết kiểu trước, phải viết `var arr = new int[]{1, 2, 3};` |
| Field: `private var name;` | `var` chỉ dành cho biến cục bộ |
| Tham số method, kiểu trả về | Không được dùng `var` |

Một bẫy hay gặp khi kết hợp `var` với toán tử kim cương `<>`:

```java
var list = new ArrayList<>();   // suy ra ArrayList<Object>, mất thông tin kiểu phần tử
```

Khi dùng `var`, hãy ghi rõ kiểu phần tử: `new ArrayList<String>()`.

---

## 4.8 Khi nào nên và không nên dùng var

**Nên dùng** khi kiểu đã hiển nhiên ở vế phải và tên kiểu dài dòng:

```java
var users = new HashMap<String, List<Order>>();
var reader = new BufferedReader(new FileReader("data.txt"));
```

**Không nên dùng** khi vế phải không cho biết kiểu:

```java
var result = service.process(request);   // result là gì? phải mở method ra xem
var total = calculate();                 // int, long hay double?
```

Với literal số, `var` có thể suy ra kiểu khác mong đợi:

```java
var amount = 100;     // int, không phải long hay double
var big = 100L;       // long
var rate = 0.5f;      // float
```

Nguyên tắc: `var` giúp **bớt lặp lại**, không phải để **giấu thông tin**. Nếu người đọc phải đoán kiểu, hãy viết tên kiểu đầy đủ và đặt tên biến thật rõ ràng.

---

## 4.9 Câu hỏi ôn tập

1. Biến `final` khác biến thường ở điểm nào?
2. Vì sao hằng số nên khai báo `static final` thay vì chỉ `final`?
3. `final List<String> names` có thêm phần tử được không? Có gán sang danh sách khác được không?
4. Blank final là gì? Field `private final` bắt buộc phải gán ở đâu?
5. Effectively final là gì? Nó liên quan gì tới lambda?
6. `var` có làm Java trở thành ngôn ngữ kiểu động không? Giải thích.
7. Vì sao `var x;` và `var y = null;` đều lỗi?
8. `var list = new ArrayList<>();` có kiểu gì? Vì sao nên tránh cách viết này?
