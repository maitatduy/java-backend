# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.conditionals`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── introduction/
├── variables/
├── datatypes/
├── operators/
└── conditionals/
    ├── theory/
    │   ├── IfStatements.java
    │   ├── SwitchStatements.java
    │   ├── SwitchExpressions.java
    │   └── CleanBranching.java
    └── exercises/
        ├── Ex01SignCheck.java
        ├── Ex02AcademicRank.java
        ├── Ex03DaysInMonth.java
        ├── Ex04Calculator.java
        ├── Ex05DayOfWeek.java
        ├── Ex06ShippingFee.java
        ├── Ex07FindBug.java
        └── Ex08FlattenCode.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường và phải bắt đầu bằng chữ cái, nên không đặt được `01conditionals`. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex08` theo đúng số bài, để IDE xếp đúng thứ tự và nhìn tên là biết bài nào.
- Dòng đầu mỗi file khai báo package đầy đủ, ví dụ `package com.backend.javacore.conditionals.theory;` hoặc `package com.backend.javacore.conditionals.exercises;`.
- Mỗi file có method `main` riêng để chạy độc lập.

Dự án dùng Java 17, nên **không viết** pattern matching cho `switch`, `case null` và `when` vào các file này, vì chúng cần Java 21. Nếu muốn thử, dùng `jshell` của JDK 21 trở lên.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `IfStatements.java` | Ghi chú 1 | if, if else, chuỗi else if xếp loại điểm, sai thứ tự else if, dangling else, bẫy dấu `;`, definite assignment |
| `SwitchStatements.java` | Ghi chú 2 | switch cổ điển với `int`, fall-through khi quên `break`, gộp case tính số ngày trong tháng, switch với `String` và `enum`, switch mũi tên |
| `SwitchExpressions.java` | Ghi chú 3 | switch expression gán giá trị, `yield` trong khối lệnh, `enum` liệt kê đủ hằng không cần `default`, NPE khi switch trên `null` |
| `CleanBranching.java` | Ghi chú 4 | Cùng một bài toán viết hai cách: if lồng nhau và guard clause, trả về `boolean` trực tiếp, bỏ else thừa |

Gợi ý: để thấy rõ fall-through, in ra từng `case` mà chương trình đi qua:

```java
switch (n) {
    case 1:
        System.out.println("vào case 1");
    case 2:
        System.out.println("vào case 2");
        break;
}
```

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `incompatible types: int cannot be converted to boolean` | Dùng số làm điều kiện | Viết phép so sánh, ví dụ `count > 0` |
| Khối lệnh luôn chạy dù điều kiện sai | Dấu `;` sau `if` hoặc thiếu ngoặc nhọn | Bỏ `;`, luôn dùng ngoặc nhọn |
| `variable might not have been initialized` | Biến chỉ được gán trong một số nhánh | Thêm `else`, hoặc dùng switch expression |
| `cannot find symbol` sau khối if | Biến khai báo bên trong khối | Khai báo biến trước `if` |
| Chạy cả các case phía dưới | Quên `break` | Thêm `break` hoặc dùng `case ->` |
| `constant expression required` | Giá trị `case` là biến thường | Dùng literal hoặc hằng `final` |
| `duplicate case label` | Hai `case` cùng giá trị | Gộp lại hoặc sửa giá trị |
| `variable is already defined` trong switch | Trùng tên biến giữa các `case :` | Bọc `case` trong `{ }` |
| `the switch expression does not cover all possible input values` | Thiếu `default` hoặc thiếu hằng `enum` | Thêm `default` hoặc liệt kê đủ |
| `NullPointerException` tại dòng switch | Giá trị switch là `null` | Kiểm tra `null` trước |
| `an enum switch case label must be the unqualified name` | Viết `case Color.RED` với Java 17 | Viết `case RED` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> int score = 7
jshell> if (score >= 5) System.out.println("Đạt"); else System.out.println("Trượt");
jshell> if (score >= 5) System.out.println("Trung bình"); else if (score >= 8) System.out.println("Giỏi");
jshell> int a = -1, b = 1
jshell> if (a > 0) if (b > 0) System.out.println("cả hai dương"); else System.out.println("?");
jshell> int n = 1
jshell> switch (n) { case 1: System.out.println("một"); case 2: System.out.println("hai"); }
jshell> switch (n) { case 1 -> System.out.println("một"); case 2 -> System.out.println("hai"); }
jshell> String t = switch (n) { case 1, 2 -> "nhỏ"; default -> "lớn"; }
jshell> String s = null
jshell> switch (s) { case "a" -> System.out.println("a"); default -> System.out.println("khác"); }
```

Dòng dangling else không in gì vì `a = -1`. Dòng switch với `s = null` sẽ ném `NullPointerException`.

---

## 5.5 Bài tập

1. **Số âm, dương, bằng không**: nhập một số nguyên, in ra số đó âm, dương hay bằng 0. Viết bằng `if else if`, sau đó viết lại bằng guard clause trong một method trả về `String`.

2. **Xếp loại học lực**: cho điểm trung bình từ 0 đến 10, xếp loại Xuất sắc từ 9, Giỏi từ 8, Khá từ 6.5, Trung bình từ 5, còn lại là Yếu. Điểm ngoài khoảng 0 đến 10 thì báo không hợp lệ. Cố tình viết sai thứ tự điều kiện một lần để thấy lỗi.

3. **Năm nhuận và số ngày trong tháng**: cho tháng và năm, in ra số ngày của tháng đó. Viết một lần bằng `switch` cổ điển gộp case, một lần bằng switch expression.

4. **Máy tính bốn phép**: cho hai số và một ký tự phép tính `+ - * /`, dùng switch expression trả về kết quả. Chia cho 0 hoặc phép tính không hợp lệ thì ném `IllegalArgumentException`.

5. **Tên thứ trong tuần**: dùng `enum DayOfWeek` có sẵn trong `java.time`, viết switch expression trả về "Cuối tuần" hoặc "Ngày thường" mà không dùng `default`. Thử xóa một hằng khỏi các `case` để xem lỗi biên dịch.

6. **Phí giao hàng**: phí phụ thuộc vào loại khách hàng `VIP`, `MEMBER`, `GUEST` và tổng tiền đơn hàng. VIP miễn phí. MEMBER miễn phí khi đơn từ 300.000, còn lại 15.000. GUEST miễn phí khi đơn từ 500.000, còn lại 30.000. Chọn kết hợp `switch` và `if` hợp lý.

7. **Tìm bug**: đoạn code sau có ba lỗi, hãy tìm và sửa:

```java
String status = "PAID";
if (status == "PAID");
{
    System.out.println("Giao hàng");
}
switch (status) {
    case "PAID":
        System.out.println("Đã thanh toán");
    case "PENDING":
        System.out.println("Chờ thanh toán");
}
```

8. **Làm phẳng code**: viết lại đoạn code sau bằng guard clause, giữ nguyên kết quả:

```java
String checkLogin(String username, String password) {
    if (username != null) {
        if (!username.isBlank()) {
            if (password != null && password.length() >= 8) {
                return "OK";
            } else {
                return "Mật khẩu không hợp lệ";
            }
        } else {
            return "Tên đăng nhập rỗng";
        }
    } else {
        return "Thiếu tên đăng nhập";
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Chuỗi `else if` dừng ở đâu và vì sao thứ tự điều kiện quan trọng.
- Dangling else là gì và cách tránh.
- Vì sao phải luôn dùng ngoặc nhọn, và bẫy dấu chấm phẩy sau `if`.
- Fall-through là gì, khi nào là bug, khi nào là cố ý.
- Kiểu dữ liệu nào dùng được với `switch`, giá trị `case` phải thỏa mãn điều kiện gì.
- Khác biệt giữa `case :` và `case ->`.
- Switch expression, `yield` và quy tắc bao quát mọi trường hợp.
- `switch` với `null` và những gì Java 21 thêm vào.
- Guard clause và các cách làm phẳng code rẽ nhánh.
