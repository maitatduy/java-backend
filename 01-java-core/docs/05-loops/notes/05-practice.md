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

Đặt code của phần này trong package `com.backend.javacore.loops`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── introduction/
├── variables/
├── datatypes/
├── operators/
├── conditionals/
└── loops/
    ├── theory/
    │   ├── ForLoops.java
    │   ├── WhileLoops.java
    │   ├── BreakAndContinue.java
    │   └── LoopPatterns.java
    └── exercises/
        ├── Ex01SumToN.java
        ├── Ex02MultiplicationTable.java
        ├── Ex03StarTriangle.java
        ├── Ex04PrimeNumbers.java
        ├── Ex05ArrayStats.java
        ├── Ex06ReverseAndPalindrome.java
        ├── Ex07GuessNumber.java
        ├── Ex08FizzBuzz.java
        ├── Ex09Search2DArray.java
        └── Ex10FindBug.java
```

Quy tắc đặt tên và tổ chức:

- Tên package chỉ dùng chữ thường và phải bắt đầu bằng chữ cái, nên không đặt được `01loops`. Số thứ tự chỉ dùng cho thư mục `docs`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex10` theo đúng số bài, để IDE xếp đúng thứ tự và nhìn tên là biết bài nào.
- Dòng đầu mỗi file khai báo package đầy đủ, ví dụ `package com.backend.javacore.loops.theory;` hoặc `package com.backend.javacore.loops.exercises;`.
- Mỗi file có method `main` riêng để chạy độc lập.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ForLoops.java` | Ghi chú 1 | for đếm xuôi, đếm ngược, bước nhảy 2, hai biến `i` và `j`, duyệt ngược mảng, for-each, gán trong for-each không đổi mảng |
| `WhileLoops.java` | Ghi chú 2 | Đếm chữ số bằng while, tìm ước chung lớn nhất, menu bằng do while, nhập lại tới khi hợp lệ |
| `BreakAndContinue.java` | Ghi chú 3 | break khi tìm thấy, continue lọc phần tử, bảng cửu chương bằng vòng lồng nhau, labeled break tìm trong mảng hai chiều |
| `LoopPatterns.java` | Ghi chú 4 | Tổng, trung bình, đếm, max, min, tìm kiếm, kiểm tra số nguyên tố, đảo ngược số, nối chuỗi bằng `StringBuilder` |

Gợi ý: khi chưa chắc vòng lặp chạy thế nào, in biến đếm ở đầu mỗi lần lặp:

```java
for (int i = 0, j = 9; i < j; i++, j--) {
    System.out.println("i = " + i + ", j = " + j);
}
```

Hoặc đặt breakpoint trong IntelliJ và bấm Step Over để xem từng lần lặp.

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `ArrayIndexOutOfBoundsException` | Điều kiện `i <= a.length` hoặc duyệt ngược bắt đầu từ `a.length` | Dùng `i < a.length`, duyệt ngược từ `a.length - 1` |
| Chương trình treo, không dừng | Vòng lặp vô hạn: quên cập nhật, cập nhật sai chiều, `continue` trước cập nhật | Kiểm tra biến điều kiện thay đổi ở đâu |
| `cannot find symbol` khi dùng `i` sau `for` | Biến đếm chỉ sống trong `for` | Khai báo biến trước vòng lặp |
| `variable i is already defined` | Biến đếm trùng tên biến cục bộ đã có | Đổi tên biến |
| `cannot find symbol` trong điều kiện `do while` | Biến khai báo bên trong khối `do` | Khai báo biến trước `do` |
| `unreachable statement` sau `while (true)` | Không có `break` thoát vòng lặp | Thêm điều kiện `break` |
| Thân vòng lặp chỉ chạy một lần | Dấu `;` ngay sau `for (...)` | Bỏ dấu `;` |
| Kết quả tổng luôn bằng phần tử cuối | Khai báo `sum` bên trong vòng lặp | Khai báo `sum` trước vòng lặp |
| `max` ra 0 với mảng toàn số âm | Khởi tạo `max = 0` | Khởi tạo bằng phần tử đầu hoặc `Integer.MIN_VALUE` |
| `ConcurrentModificationException` | Xóa phần tử List trong for-each | Dùng `removeIf` hoặc `Iterator` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> for (int i = 0; i < 5; i++) System.out.print(i + " ")
jshell> for (int i = 10; i > 0; i -= 3) System.out.print(i + " ")
jshell> for (int i = 0, j = 5; i < j; i++, j--) System.out.print(i + "" + j + " ")
jshell> int n = 0
jshell> while (n > 0) System.out.println("while")
jshell> do System.out.println("do while"); while (n > 0)
jshell> for (int i = 0; i < 10; i++) { if (i == 4) break; System.out.print(i + " "); }
jshell> for (int i = 0; i < 10; i++) { if (i % 3 != 0) continue; System.out.print(i + " "); }
jshell> int[] a = {1, 2, 3}
jshell> for (int x : a) x = x * 10
jshell> a
jshell> outer: for (int i = 0; i < 3; i++) for (int j = 0; j < 3; j++) { if (j == 2) continue outer; System.out.print(i + "" + j + " "); }
```

Dòng `a` cuối cùng vẫn in `[1, 2, 3]`, vì gán trong for-each không đổi mảng.

---

## 5.5 Bài tập

1. **Tổng từ 1 tới n**: tính tổng các số từ 1 tới `n` bằng `for`, sau đó bằng `while`. So sánh với công thức `n * (n + 1) / 2`.

2. **Bảng cửu chương**: in bảng cửu chương từ 2 tới 9, mỗi bảng một cột hoặc một khối, căn thẳng hàng bằng `\t` hoặc `printf`.

3. **Tam giác sao**: với `n = 5`, in ra tam giác vuông, tam giác ngược và tam giác cân:

```text
*          *****          *
**         ****          ***
***        ***          *****
****       **          *******
*****      *          *********
```

4. **Số nguyên tố**: in mọi số nguyên tố nhỏ hơn 100. Đếm xem có bao nhiêu số.

5. **Thống kê mảng**: cho mảng điểm, tính tổng, trung bình, điểm cao nhất, điểm thấp nhất, số học sinh đạt từ 5 trở lên, trong **một lần duyệt**.

6. **Đảo ngược và đối xứng**: cho một số nguyên dương, in số đảo ngược và cho biết nó có phải số đối xứng không, ví dụ `12321`.

7. **Đoán số**: chương trình chọn ngẫu nhiên một số từ 1 tới 100 bằng `new Random().nextInt(100) + 1`. Người dùng nhập số đoán, chương trình báo lớn hơn hoặc nhỏ hơn, lặp lại tới khi đúng và in số lần đoán. Dùng `do while`.

8. **FizzBuzz**: in các số từ 1 tới 100. Số chia hết cho 3 thì in `Fizz`, chia hết cho 5 thì in `Buzz`, chia hết cho cả hai thì in `FizzBuzz`. Đây là câu hỏi phỏng vấn kinh điển để kiểm tra vòng lặp và thứ tự điều kiện.

9. **Tìm trong mảng hai chiều**: cho mảng `int[][]`, tìm vị trí đầu tiên của một giá trị. Viết một lần bằng labeled break, một lần bằng method có `return`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
int[] scores = {7, 9, 5, 8};
int max = 0;
for (int i = 1; i <= scores.length; i++); {
    int sum = 0;
    sum += scores[i];
    if (scores[i] > max) max = scores[i];
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Thứ tự chạy các phần của `for` và số lần điều kiện được kiểm tra.
- Khác biệt giữa `for`, `while`, `do while` và khi nào dùng mỗi loại.
- for-each dùng khi nào và có những hạn chế gì.
- Nguyên nhân và cách tránh lỗi lệch một.
- Nguyên nhân gây vòng lặp vô hạn và cách đảm bảo vòng lặp sẽ dừng.
- `break`, `continue`, labeled break và vì sao `continue` trong `while` dễ gây lặp vô hạn.
- Số lần lặp của vòng lặp lồng nhau và ý nghĩa của `O(n²)`.
- Các mẫu tổng, đếm, max, min, tìm kiếm, kiểm tra mọi phần tử.
- Vì sao nối chuỗi trong vòng lặp nên dùng `StringBuilder`.
