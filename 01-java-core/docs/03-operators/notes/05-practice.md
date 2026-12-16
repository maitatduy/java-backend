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

Đặt code của phần này trong package `com.backend.javacore.operators`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── introduction/
├── variables/
├── datatypes/
└── operators/
    ├── theory/
    │   ├── ArithmeticOperators.java
    │   ├── AssignmentOperators.java
    │   ├── ComparisonAndLogical.java
    │   ├── BitwiseOperators.java
    │   └── Precedence.java
    └── exercises/
        ├── Ex01SimpleCalculator.java
        ├── Ex02SplitDigits.java
        ├── Ex03ConvertSeconds.java
        ├── Ex04LeapYear.java
        ├── Ex05Grading.java
        ├── Ex06EvenOdd.java
        ├── Ex07SwapWithoutTemp.java
        ├── Ex08Permissions.java
        ├── Ex09CompareDoubles.java
        └── Ex10PredictOutput.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường và phải bắt đầu bằng chữ cái, nên không đặt được `01operators`. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex10` theo đúng số bài, để IDE xếp đúng thứ tự và nhìn tên là biết bài nào.
- Dòng đầu mỗi file khai báo package đầy đủ, ví dụ `package com.backend.javacore.operators.theory;` hoặc `package com.backend.javacore.operators.exercises;`.
- Mỗi file có method `main` riêng để chạy độc lập.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ArithmeticOperators.java` | Ghi chú 1 | Năm phép tính cơ bản, chia nguyên, chia với số âm, `%` với số âm, `Math.floorMod`, chia cho 0, nối chuỗi với `+` |
| `AssignmentOperators.java` | Ghi chú 1 | `x++` và `++x`, gán liên tiếp, gán kết hợp, `b += 5` với `byte`, `n *= 2.5` với `int` |
| `ComparisonAndLogical.java` | Ghi chú 2 | So sánh số thực bằng epsilon, `NaN`, `==` và `equals`, short-circuit tránh NPE, ba ngôi, `instanceof` pattern matching |
| `BitwiseOperators.java` | Ghi chú 3 | `& \| ^ ~`, in số nhị phân bằng `Integer.toBinaryString`, `>>` và `>>>` với số âm, cờ quyền đọc ghi |
| `Precedence.java` | Ghi chú 4 | `2 + 3 * 4`, `i = i++ + ++i`, `x = x++`, `(int) 9.7 + 0.5`, tràn số khi tính trung điểm |

Gợi ý: in mỗi kết quả kèm biểu thức để dễ đọc lại sau này, ví dụ:

```java
System.out.println("-7 % 3 = " + (-7 % 3));
System.out.println("-8 >>> 1 = " + (-8 >>> 1));
System.out.println("5 & 3 = " + Integer.toBinaryString(5 & 3));
```

Chú ý cặp ngoặc tròn quanh phép tính: thiếu nó, `+` sẽ nối chuỗi thay vì cộng, còn `-` sẽ gây lỗi biên dịch.

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `double avg = sum / n;` ra số tròn | Hai số nguyên chia nhau là chia nguyên | `(double) sum / n` |
| `ArithmeticException: / by zero` | Chia số nguyên cho 0 | Kiểm tra mẫu số trước khi chia |
| `n % 2 == 1` sai với số âm | `-3 % 2` là `-1` | `n % 2 != 0` |
| `"Tổng: " + a + b` ra chuỗi ghép | `+` tính từ trái sang phải | `"Tổng: " + (a + b)` |
| `s1 == s2` trả về `false` dù cùng nội dung | `==` so địa chỉ object | `s1.equals(s2)` |
| `0.1 + 0.2 == 0.3` là `false` | Sai số số thực | So sánh hiệu với epsilon, hoặc dùng `BigDecimal` |
| NullPointerException trong điều kiện | Gọi method trước khi kiểm tra `null`, hoặc dùng `&` | Kiểm tra `null` ở vế trái của `&&` |
| `if (n & 1 == 0)` lỗi biên dịch | `==` có độ ưu tiên cao hơn `&` | `(n & 1) == 0` |
| `x = x++` không tăng `x` | Giá trị cũ được gán đè lại | Chỉ viết `x++;` |
| `byte b = b + 1;` lỗi biên dịch | `b + 1` là `int` | `b += 1;` hoặc ép kiểu |
| `if (18 <= age <= 60)` lỗi biên dịch | Không so sánh `boolean` với số | `age >= 18 && age <= 60` |
| `(low + high) / 2` ra số âm | Tràn số khi cộng | `low + (high - low) / 2` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi gõ từng dòng:

```text
jshell> 7 / 2
jshell> -7 / 2
jshell> -7 % 3
jshell> Math.floorMod(-7, 3)
jshell> 7.5 % 2
jshell> 10.0 / 0
jshell> "Tổng: " + 1 + 2
jshell> 'A' + 'B'
jshell> int x = 5
jshell> x = x++
jshell> int i = 1
jshell> i = i++ + ++i
jshell> 0.1 + 0.2 == 0.3
jshell> Double.NaN == Double.NaN
jshell> Object o = true ? 1 : 2.0
jshell> 5 & 3
jshell> 5 ^ 3
jshell> ~5
jshell> -8 >> 1
jshell> -8 >>> 1
jshell> 1 << 32
jshell> Integer.toBinaryString(-8)
jshell> (int) 9.7 + 0.5
```

Câu nào đoán sai, hãy quay lại ghi chú tương ứng để đọc lại.

---

## 5.5 Bài tập

1. **Máy tính đơn giản**: cho hai số nguyên `a` và `b`, in ra kết quả của năm phép `+ - * / %`. Nếu `b` bằng 0, in thông báo thay vì để chương trình ném exception.

2. **Tách chữ số**: cho một số nguyên dương có ba chữ số, ví dụ `472`, dùng `/` và `%` để in ra chữ số hàng trăm, hàng chục, hàng đơn vị và tổng các chữ số.

3. **Đổi giây**: cho số giây, ví dụ `3725`, in ra dạng `1 giờ 2 phút 5 giây` chỉ dùng `/` và `%`.

4. **Năm nhuận**: viết biểu thức `boolean` kiểm tra năm nhuận. Năm nhuận chia hết cho 4 nhưng không chia hết cho 100, hoặc chia hết cho 400. Thử với 1900, 2000, 2024, 2026.

5. **Xếp loại**: dùng toán tử ba ngôi xếp loại điểm: từ 8 trở lên là Giỏi, từ 6.5 là Khá, từ 5 là Trung bình, còn lại là Yếu. Sau đó viết lại bằng `if else` và so sánh độ dễ đọc.

6. **Chẵn lẻ hai cách**: kiểm tra một số là chẵn hay lẻ bằng `%` và bằng `&`. Thử với số âm như `-3`, `-4` để thấy `n % 2 == 1` sai ở đâu.

7. **Hoán đổi không dùng biến tạm**: hoán đổi giá trị hai biến `int` chỉ dùng XOR. Giải thích vì sao cách này đúng, và vì sao trong thực tế vẫn nên dùng biến tạm.

8. **Quản lý quyền**: định nghĩa ba cờ `READ`, `WRITE`, `DELETE` bằng dịch bit. Viết code bật `READ` và `WRITE`, kiểm tra có quyền `DELETE` không, tắt `WRITE`, in giá trị nhị phân sau mỗi bước.

9. **So sánh số thực**: viết method `boolean almostEqual(double a, double b)` dùng epsilon `1e-9`. Kiểm tra với `0.1 + 0.2` và `0.3`.

10. **Đoán kết quả**: không chạy code, ghi ra kết quả của các biểu thức sau rồi mới kiểm tra bằng `jshell`:

```java
int a = 10, b = 3;
a / b * b + a % b
a++ + ++a
a > b ? a - b : b - a
(a & 6) == 2
"Kết quả: " + a + b
-a >> 1
```

Lưu ý `a` thay đổi sau mỗi dòng có `++`, hãy theo dõi giá trị của `a` qua từng dòng.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Kết quả của chia nguyên, chia với số âm, chia lấy dư với số âm.
- Sự khác nhau giữa `x++` và `++x`, và vì sao `x = x++` không đổi `x`.
- Vì sao gán kết hợp tự ép kiểu, và rủi ro của nó.
- Khi nào dùng `==`, khi nào dùng `equals`, cách so sánh số thực.
- Short-circuit hoạt động thế nào và cách dùng để tránh NPE.
- Kiểu kết quả của toán tử ba ngôi khi hai nhánh khác kiểu.
- Bốn toán tử bit và ba toán tử dịch, sự khác nhau giữa `>>` và `>>>`.
- Các mốc chính trong bảng độ ưu tiên và thứ tự tính toán hạng từ trái sang phải.
