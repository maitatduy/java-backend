# 3. StringBuilder

## Mục lục

1. [Vấn đề khi nối chuỗi trong vòng lặp](#31-vấn-đề-khi-nối-chuỗi-trong-vòng-lặp)
2. [StringBuilder là gì](#32-stringbuilder-là-gì)
3. [Các method chính](#33-các-method-chính)
4. [Nối chuỗi theo kiểu chuỗi method](#34-nối-chuỗi-theo-kiểu-chuỗi-method)
5. [StringBuffer](#35-stringbuffer)
6. [Khi nào dùng gì](#36-khi-nào-dùng-gì)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vấn đề khi nối chuỗi trong vòng lặp

```java
String s = "";
for (int i = 0; i < 10000; i++) {
    s += i;             // mỗi lần tạo một String mới và chép toàn bộ nội dung cũ
}
```

Vì String bất biến, mỗi lần `+=` phải:

1. Tạo object mới đủ chứa chuỗi cũ cộng phần thêm.
2. Chép toàn bộ ký tự của chuỗi cũ sang.
3. Bỏ chuỗi cũ cho bộ thu gom rác.

Lần lặp thứ `i` chép khoảng `i` ký tự, nên tổng số thao tác tăng theo **`O(n²)`**. Với 10 nghìn lần lặp, chương trình chậm thấy rõ và tạo ra hàng nghìn object rác.

---

## 3.2 StringBuilder là gì

`StringBuilder` là một chuỗi **thay đổi được**, tiếng Anh là mutable. Bên trong là một mảng ký tự có **sức chứa** lớn hơn nội dung, nên thêm vào cuối thường không phải chép lại.

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);       // sửa trực tiếp, không tạo object mới
}
String result = sb.toString();      // chuyển về String khi xong
```

Khi đầy, StringBuilder tự cấp phát mảng lớn hơn khoảng gấp đôi, giống ý tưởng của `ArrayList`. Tổng chi phí chỉ còn **`O(n)`**.

Các cách tạo:

```java
new StringBuilder()             // sức chứa mặc định 16 ký tự
new StringBuilder(1000)         // biết trước kích thước thì đặt sẵn
new StringBuilder("abc")        // khởi tạo với nội dung
```

---

## 3.3 Các method chính

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World")         // "Hello World"
  .append('!')              // "Hello World!"
  .append(2024);            // "Hello World!2024"

sb.insert(0, ">> ");        // ">> Hello World!2024"
sb.delete(0, 3);            // "Hello World!2024", xóa từ 0 tới trước 3
sb.deleteCharAt(sb.length() - 1);   // bỏ ký tự cuối
sb.replace(0, 5, "Hi");     // thay đoạn 0 tới trước 5
sb.setCharAt(0, 'h');       // đổi một ký tự
sb.reverse();               // đảo ngược
sb.setLength(0);            // xóa sạch, dùng lại object

sb.length()                 // số ký tự hiện có
sb.charAt(0)
sb.indexOf("o")
sb.toString()
```

Khác biệt quan trọng với String: các method này **sửa chính object** và trả về `this`, nên gọi nối tiếp được.

### Đảo ngược chuỗi và kiểm tra đối xứng

```java
String s = "level";
boolean palindrome = new StringBuilder(s).reverse().toString().equals(s);
```

### Bẫy khi so sánh

`StringBuilder` **không** ghi đè `equals`, nên so sánh nội dung phải đổi về String:

```java
new StringBuilder("a").equals(new StringBuilder("a"))       // false
sb1.toString().equals(sb2.toString())                       // đúng
sb1.compareTo(sb2) == 0                                     // Java 11
```

---

## 3.4 Nối chuỗi theo kiểu chuỗi method

Ghép danh sách có dấu phân cách, tránh dấu thừa ở cuối:

```java
String[] names = {"An", "Bình", "Chi"};
StringBuilder sb = new StringBuilder();
for (int i = 0; i < names.length; i++) {
    if (i > 0) sb.append(", ");
    sb.append(names[i]);
}
// "An, Bình, Chi"
```

Cách ngắn hơn với `String.join` hoặc `StringJoiner`:

```java
String.join(", ", names);

StringJoiner sj = new StringJoiner(", ", "[", "]");
for (String n : names) sj.add(n);
sj.toString();              // "[An, Bình, Chi]"
```

---

## 3.5 StringBuffer

`StringBuffer` có từ Java 1.0, có cùng các method như `StringBuilder`, nhưng mọi method đều `synchronized`.

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Thay đổi được | Không | Có | Có |
| An toàn đa luồng | Có, vì bất biến | Không | Có, nhờ đồng bộ |
| Tốc độ | Chậm khi nối nhiều lần | Nhanh nhất | Chậm hơn `StringBuilder` |
| Có từ | Java 1.0 | Java 5 | Java 1.0 |

Trong thực tế gần như luôn dùng `StringBuilder`. Hiếm khi cần nhiều thread cùng ghi vào một chuỗi.

---

## 3.6 Khi nào dùng gì

- Nối vài chuỗi trên **một dòng**: dùng `+`. Trình biên dịch đã tối ưu, từ Java 9 dùng cơ chế `invokedynamic` nên rất nhanh.
- Nối trong **vòng lặp**: dùng `StringBuilder`.
- Nối danh sách có dấu phân cách: dùng `String.join` hoặc `StringJoiner`.
- Chuỗi có định dạng phức tạp: dùng `String.format`, xem [ghi chú 4](04-formatting-and-conversion.md).

```java
String msg = "Xin chào " + name + ", bạn " + age + " tuổi";    // ổn
```

---

## 3.7 Câu hỏi ôn tập

1. Vì sao `s += i` trong vòng lặp lớn chạy chậm?
2. StringBuilder tránh vấn đề đó bằng cách nào?
3. Sức chứa mặc định của StringBuilder là bao nhiêu? Khi nào nên đặt sức chứa ban đầu?
4. `sb.append("a")` có cần gán lại `sb = sb.append("a")` không?
5. Vì sao `sb1.equals(sb2)` trả về `false` dù cùng nội dung?
6. StringBuilder và StringBuffer khác nhau thế nào?
7. Viết code kiểm tra một chuỗi có đối xứng không bằng StringBuilder.
8. Nối ba chuỗi trên một dòng có cần StringBuilder không?
