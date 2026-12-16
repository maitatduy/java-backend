# 1. Cơ bản về String

## Mục lục

1. [String là gì](#11-string-là-gì)
2. [Tạo String](#12-tạo-string)
3. [String pool](#13-string-pool)
4. [So sánh bằng == và equals](#14-so-sánh-bằng--và-equals)
5. [Tính bất biến](#15-tính-bất-biến)
6. [Vì sao String bất biến](#16-vì-sao-string-bất-biến)
7. [null, chuỗi rỗng và chuỗi trắng](#17-null-chuỗi-rỗng-và-chuỗi-trắng)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 String là gì

`String` là một **class** trong package `java.lang`, biểu diễn một dãy ký tự. Vì thuộc `java.lang` nên dùng được ngay, không cần import.

```java
String name = "Java";
```

Những điều cần nhớ:

- `String` là **kiểu tham chiếu**, không phải primitive. Biến `name` giữ tham chiếu tới một object.
- Giá trị mặc định của field kiểu `String` là `null`.
- `String` là `final class`, không ai kế thừa được.
- Object `String` **không thay đổi được** sau khi tạo, xem mục [1.5](#15-tính-bất-biến).
- Từ Java 9, String lưu ký tự bằng mảng `byte` và tự chọn mã hóa Latin-1 hoặc UTF-16, gọi là compact strings, để tiết kiệm bộ nhớ.

Java hỗ trợ String đặc biệt hơn mọi class khác: có **literal** `"..."` và toán tử `+` để nối chuỗi.

---

## 1.2 Tạo String

```java
String a = "hello";                     // literal, khuyên dùng
String b = new String("hello");         // tạo object mới, gần như không bao giờ cần
String c = String.valueOf(42);          // "42"
String d = new String(new char[]{'h', 'i'});   // "hi"
String e = "";                          // chuỗi rỗng
```

Nối chuỗi bằng `+`:

```java
String full = "Xin " + "chào";          // "Xin chào"
String s = "Tuổi: " + 20;               // "Tuổi: 20", số được đổi thành chuỗi
String t = 1 + 2 + "3";                 // "33": cộng số trước, rồi mới nối
String u = "1" + 2 + 3;                 // "123": đã là chuỗi thì nối tiếp
```

Toán tử `+` được tính **từ trái sang phải**. Một khi một vế là `String`, phép `+` tiếp theo là nối chuỗi.

---

## 1.3 String pool

**String pool** là một vùng nhớ đặc biệt trên heap, nơi JVM lưu **một bản duy nhất** cho mỗi literal.

```java
String s1 = "java";
String s2 = "java";
String s3 = new String("java");
```

```text
heap
+---------------- string pool ----------------+
|   "java"  <---- s1                          |
|           <---- s2                          |
+---------------------------------------------+
   "java" object khác  <---- s3
```

- `s1` và `s2` cùng trỏ tới **một** object trong pool, vì cùng literal.
- `new String("java")` luôn tạo **object mới** ngoài pool.
- Chuỗi được ghép từ các hằng số lúc biên dịch như `"ja" + "va"` cũng nằm trong pool.
- Chuỗi tạo lúc chạy, ví dụ từ biến, `substring`, nhập từ bàn phím, **không** tự vào pool.

`intern()` trả về bản trong pool, thêm vào pool nếu chưa có:

```java
String s4 = s3.intern();
System.out.println(s4 == s1);       // true
```

Pool giúp tiết kiệm bộ nhớ, và chỉ an toàn được vì String bất biến: nhiều biến dùng chung một object mà không sợ bị ai sửa.

---

## 1.4 So sánh bằng == và equals

| Cách | So sánh gì |
|---|---|
| `==` | Hai biến có trỏ tới **cùng một object** không |
| `equals` | Hai chuỗi có **cùng nội dung** không |

```java
String s1 = "java";
String s2 = "java";
String s3 = new String("java");

s1 == s2          // true, cùng object trong pool
s1 == s3          // false, khác object
s1.equals(s3)     // true, cùng nội dung
```

Quy tắc: **luôn dùng `equals` để so sánh nội dung chuỗi**. `==` đôi khi cho kết quả đúng nhờ pool, nên lỗi này rất khó phát hiện:

```java
Scanner sc = new Scanner(System.in);
String input = sc.nextLine();       // người dùng gõ "yes"
if (input == "yes") { }             // false, input tạo lúc chạy, không nằm trong pool
if (input.equals("yes")) { }        // true
```

Các biến thể:

```java
"Java".equalsIgnoreCase("JAVA")     // true
"yes".equals(input)                 // an toàn khi input là null
input.equals("yes")                 // NullPointerException khi input là null
Objects.equals(a, b)                // an toàn khi một hoặc cả hai là null
```

Viết literal ở bên trái `"yes".equals(input)` là thói quen tốt để tránh `NullPointerException`.

---

## 1.5 Tính bất biến

String là **immutable**: sau khi tạo, nội dung object không thay đổi. Mọi method có vẻ "sửa" chuỗi đều **trả về chuỗi mới**:

```java
String s = "hello";
s.toUpperCase();                    // tạo "HELLO" rồi bỏ đi
System.out.println(s);              // hello

s = s.toUpperCase();                // gán lại biến cho chuỗi mới
System.out.println(s);              // HELLO
```

Phân biệt hai khái niệm:

- **Object** `"hello"` không đổi.
- **Biến** `s` có thể được gán sang object khác, trừ khi khai báo `final`.

```java
String a = "x";
a += "y";                           // tạo object "xy" mới, a trỏ sang đó
```

Hệ quả: nối chuỗi nhiều lần trong vòng lặp tạo ra rất nhiều object tạm, xem [ghi chú 3](03-stringbuilder.md).

---

## 1.6 Vì sao String bất biến

| Lý do | Giải thích |
|---|---|
| String pool | Nhiều biến dùng chung một object an toàn |
| Bảo mật | Tên file, URL, mật khẩu đã kiểm tra rồi thì không bị đổi sau đó |
| An toàn đa luồng | Nhiều thread đọc cùng lúc mà không cần đồng bộ |
| Cache hashCode | Mã băm tính một lần rồi dùng lại, nên String là khóa tốt cho `HashMap` |

Với mật khẩu, nên dùng `char[]` thay vì `String`: mảng có thể xóa trắng sau khi dùng, còn String nằm trong bộ nhớ tới khi bị thu gom.

---

## 1.7 null, chuỗi rỗng và chuỗi trắng

| Giá trị | Ý nghĩa | `length()` |
|---|---|---|
| `null` | Không có object nào | Gọi là `NullPointerException` |
| `""` | Chuỗi rỗng, có object, không có ký tự | `0` |
| `"   "` | Chuỗi trắng, chỉ có khoảng trắng | `3` |

```java
String s = "   ";
s.isEmpty()         // false, vì length là 3
s.isBlank()         // true, Java 11, chỉ toàn khoảng trắng
```

Kiểm tra an toàn khi có thể là `null`:

```java
if (s == null || s.isBlank()) {
    System.out.println("chưa nhập");
}
```

Thứ tự trong điều kiện quan trọng: kiểm tra `null` **trước**, nhờ `||` ngắt mạch.

Nối `null` với chuỗi không lỗi mà ra chữ `"null"`:

```java
String n = null;
System.out.println("Tên: " + n);        // Tên: null
```

---

## 1.8 Câu hỏi ôn tập

1. `String` là primitive hay kiểu tham chiếu? Có cần import không?
2. `1 + 2 + "3"` và `"1" + 2 + 3` cho kết quả gì? Vì sao?
3. String pool là gì? Literal và `new String` khác nhau thế nào?
4. Vì sao so sánh chuỗi nhập từ bàn phím bằng `==` thường sai?
5. Vì sao nên viết `"yes".equals(input)` thay vì `input.equals("yes")`?
6. Gọi `s.toUpperCase()` mà không gán lại thì `s` có đổi không?
7. Nêu ba lý do String được thiết kế bất biến.
8. `isEmpty` và `isBlank` khác nhau thế nào?
9. `"Tên: " + null` cho kết quả gì?
