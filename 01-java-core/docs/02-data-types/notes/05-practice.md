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

Đặt code của phần này trong package `com.backend.javacore.datatypes`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── introduction/
├── variables/
└── datatypes/
    ├── theory/
    │   ├── PrimitiveTypes.java
    │   ├── NumberPitfalls.java
    │   ├── ReferenceTypes.java
    │   ├── TypeCasting.java
    │   └── WrapperClasses.java
    └── exercises/
        ├── Ex01LimitTable.java
        ├── Ex02Overflow.java
        ├── Ex03DetectOverflow.java
        ├── Ex04FloatingPointError.java
        ├── Ex05Casting.java
        ├── Ex06AverageScore.java
        ├── Ex07UpperCase.java
        ├── Ex08IntegerCache.java
        ├── Ex09MoneyCalculation.java
        └── Ex10SafeConversion.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường và phải bắt đầu bằng chữ cái, nên không đặt được `01datatypes`. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex10` theo đúng số bài, để IDE xếp đúng thứ tự và nhìn tên là biết bài nào.
- Dòng đầu mỗi file khai báo package đầy đủ, ví dụ `package com.backend.javacore.datatypes.theory;` hoặc `package com.backend.javacore.datatypes.exercises;`.
- Mỗi file có method `main` riêng để chạy độc lập.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PrimitiveTypes.java` | Ghi chú 1 | Khai báo đủ 8 kiểu, in `MIN_VALUE` và `MAX_VALUE` của từng kiểu số, các dạng literal |
| `NumberPitfalls.java` | Ghi chú 1 | Tràn số, `0.1 + 0.2`, bẫy bát phân `010`, `Infinity`, `NaN`, `Math.addExact` |
| `ReferenceTypes.java` | Ghi chú 2 | Gán mảng cho biến khác rồi sửa, `null`, so sánh `String` bằng `==` và `equals` |
| `TypeCasting.java` | Ghi chú 3 | Ép ngầm định, ép tường minh, `(byte) 130`, `(int) -9.99`, `Math.round`, chia nguyên, `+=` |
| `WrapperClasses.java` | Ghi chú 4 | Autoboxing, unboxing `null`, Integer cache 127 và 128, `parseInt`, `BigDecimal` |

Gợi ý: in mỗi kết quả kèm biểu thức để dễ đọc lại sau này, ví dụ:

```java
System.out.println("(byte) 130 = " + (byte) 130);
System.out.println("0.1 + 0.2 = " + (0.1 + 0.2));
```

Những dòng gây lỗi biên dịch, hãy viết ra để thử, rồi **comment lại** kèm thông báo lỗi.

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `integer number too large` | Literal vượt phạm vi `int` | Thêm hậu tố `L` |
| `possible lossy conversion from double to float` | Gán literal `double` cho `float` | Thêm hậu tố `f` |
| `possible lossy conversion from int to byte` | Gán kết quả biểu thức `int` cho `byte` | Ép kiểu tường minh hoặc dùng `int` |
| `incompatible types: int cannot be converted to boolean` | Dùng số thay cho điều kiện | Viết phép so sánh, ví dụ `x != 0` |
| `incompatible types: String cannot be converted to int` | Gán chuỗi cho số | Dùng `Integer.parseInt` |
| `NumberFormatException` lúc chạy | Chuỗi không phải số hợp lệ | Kiểm tra và xử lý exception |
| `NullPointerException` lúc chạy | Unboxing wrapper đang là `null` | Kiểm tra `null`, dùng giá trị mặc định |
| `ArithmeticException: / by zero` lúc chạy | Chia số nguyên cho 0 | Kiểm tra mẫu số trước khi chia |

---

## 5.4 Thử nhanh với jshell

`jshell` rất hợp để thử các ví dụ của phần này vì in luôn kết quả và kiểu:

```text
jshell
Integer.MAX_VALUE + 1
0.1 + 0.2
010
(byte) 130
(int) -9.99
7 / 2
'A' + 1
Integer a = 127, b = 127
a == b
Integer c = 128, d = 128
c == d
new BigDecimal("0.1").add(new BigDecimal("0.2"))
/exit
```

---

## 5.5 Bài tập

1. **Bảng giới hạn:** in ra kích thước tính bằng bit, giá trị nhỏ nhất và lớn nhất của 6 kiểu số, dùng các hằng số `SIZE`, `MIN_VALUE`, `MAX_VALUE` của wrapper.
2. **Tràn số:** tính số mili giây trong 30 ngày bằng `int` và bằng `long`, in cả hai kết quả và giải thích.
3. **Phát hiện tràn:** viết lại bài 2 dùng `Math.multiplyExact` với `int`, quan sát exception.
4. **Sai số số thực:** cộng `0.1` mười lần vào một biến `double` bắt đầu từ 0, so sánh kết quả với `1.0` bằng `==` và bằng sai số cho phép `1e-9`.
5. **Ép kiểu:** dự đoán trước rồi chạy kiểm tra: `(byte) 200`, `(short) 70000`, `(int) 3.99`, `(int) -3.99`, `(char) 97`, `Math.round(-2.5)`.
6. **Tính điểm trung bình:** cho ba điểm kiểu `int`, tính trung bình đúng đến hai chữ số thập phân. Thử viết sai trước bằng phép chia nguyên để thấy khác biệt.
7. **Đổi chữ hoa:** không dùng `Character.toUpperCase`, chuyển một ký tự chữ thường thành chữ hoa bằng phép trừ trên `char`.
8. **Integer cache:** viết vòng lặp từ 120 đến 135, mỗi giá trị tạo hai `Integer` bằng autoboxing và in kết quả `==`, quan sát điểm kết quả đổi từ `true` sang `false`.
9. **Tính tiền:** tính tổng giỏ hàng gồm 3 sản phẩm giá `19.99`, `5.01`, `0.1` bằng `double` và bằng `BigDecimal`, so sánh kết quả.
10. **Chuyển đổi an toàn:** viết method nhận một `String`, trả về số nguyên tương ứng, hoặc trả về 0 nếu chuỗi không hợp lệ.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- 8 kiểu primitive, kích thước và khi nào dùng từng kiểu.
- Vì sao `long` cần hậu tố `L` và `float` cần hậu tố `f`.
- Tràn số xảy ra thế nào và vì sao Java không báo lỗi.
- Ép kiểu nào tự động, ép kiểu nào phải ghi rõ, và ép số thực sang số nguyên thì phần thập phân đi đâu.
- Vì sao so sánh wrapper và `String` phải dùng `equals`.
- Vì sao tiền tệ phải dùng `BigDecimal` và tạo nó từ chuỗi.
