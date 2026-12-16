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

Đặt code của phần này trong package `com.backend.javacore.methods`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── ...
├── strings/
└── methods/
    ├── theory/
    │   ├── MethodBasics.java
    │   ├── PassByValue.java
    │   ├── OverloadingAndScope.java
    │   └── Recursion.java
    └── exercises/
        ├── Ex01MathUtils.java
        ├── Ex02IsPrime.java
        ├── Ex03GradeReport.java
        ├── Ex04SwapPuzzle.java
        ├── Ex05VarargsStats.java
        ├── Ex06OverloadedArea.java
        ├── Ex07RecursiveBasics.java
        ├── Ex08FibonacciMemo.java
        ├── Ex09TowerOfHanoi.java
        └── Ex10Refactor.java
```

Mỗi file có method `main` riêng để chạy độc lập.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `MethodBasics.java` | Ghi chú 1 | Method có và không có giá trị trả về, `return` sớm, trả về `record` hai giá trị, gọi method `static` và method của object |
| `PassByValue.java` | Ghi chú 2 | Truyền `int`, truyền mảng rồi sửa phần tử, gán tham số sang mảng mới, truyền `StringBuilder` và `String`, varargs |
| `OverloadingAndScope.java` | Ghi chú 3 | Ba bản `max`, thứ tự chọn với `f(long)`, `f(Integer)`, `f(int...)`, `g(null)`, biến trong khối `if`, shadowing |
| `Recursion.java` | Ghi chú 4 | Giai thừa đệ quy và vòng lặp, tổng chữ số, Fibonacci thường và có memo, đo thời gian với `System.nanoTime` |

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `missing return statement` | Có nhánh không `return` | Thêm `return` ở cuối method |
| `unreachable statement` | Code sau `return` | Xóa hoặc chuyển lên trước |
| `non-static method cannot be referenced from a static context` | Gọi method không `static` từ `main` | Thêm `static` hoặc tạo object |
| `method ... in class ... cannot be applied to given types` | Sai số lượng hoặc kiểu đối số | Kiểm tra chữ ký method |
| `method ... is already defined` | Hai method trùng chữ ký, chỉ khác kiểu trả về | Đổi tên hoặc đổi tham số |
| `reference to ... is ambiguous` | Overload ngang nhau | Ép kiểu đối số hoặc đổi tên method |
| Biến không đổi sau khi gọi method | Java truyền tham trị | Trả về giá trị mới và gán lại |
| `StackOverflowError` | Đệ quy thiếu hoặc không tới base case | Kiểm tra base case và bước đệ quy |
| Đệ quy chạy cực chậm | Tính lặp lại, ví dụ Fibonacci | Dùng memo hoặc vòng lặp |
| `cannot find symbol` | Dùng biến ngoài phạm vi của nó | Khai báo ở phạm vi rộng hơn |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> void addTen(int x) { x += 10; }
jshell> int n = 5
jshell> addTen(n)
jshell> n
jshell> void setFirst(int[] a) { a[0] = 99; }
jshell> int[] arr = {1, 2}
jshell> setFirst(arr)
jshell> arr
jshell> void f(long x) { System.out.println("long"); }
jshell> void f(Integer x) { System.out.println("Integer"); }
jshell> f(5)
jshell> int sum(int... xs) { int s = 0; for (int x : xs) s += x; return s; }
jshell> sum()
jshell> sum(1, 2, 3)
jshell> long fact(int n) { return n <= 1 ? 1 : n * fact(n - 1); }
jshell> fact(20)
jshell> fact(21)
```

`fact(21)` cho số âm vì tràn `long`. Muốn tính số lớn, dùng `BigInteger`.

---

## 5.5 Bài tập

1. **Tiện ích toán học**: viết các method `static` gồm `isEven`, `max` của ba số, `abs`, `gcd` tìm ước chung lớn nhất, `lcm` tìm bội chung nhỏ nhất. Mỗi method một dòng gọi thử trong `main`.

2. **Số nguyên tố**: viết `isPrime(int n)` chỉ kiểm tra tới căn bậc hai của `n`. Dùng nó để viết `printPrimes(int limit)` và `countPrimes(int limit)`.

3. **Báo cáo điểm**: tách chương trình nhập điểm thành các method `readScores`, `average`, `max`, `classify`, `printReport`. `main` chỉ gọi các method này.

4. **Câu đố hoán đổi**: viết `swap(int a, int b)` và giải thích vì sao không chạy. Sau đó viết `swap(int[] arr, int i, int j)` chạy được.

5. **Varargs**: viết `stats(double... values)` trả về `record Stats(double min, double max, double avg)`. Xử lý trường hợp không có đối số.

6. **Overload diện tích**: viết `area(double r)` cho hình tròn, `area(double w, double h)` cho chữ nhật, `area(double a, double b, double c)` cho tam giác theo công thức Heron. Thử gọi với đối số `int` và giải thích vì sao chạy được.

7. **Đệ quy cơ bản**: viết đệ quy cho tổng từ 1 tới `n`, đảo ngược chuỗi, đếm số chữ số, kiểm tra chuỗi đối xứng.

8. **Fibonacci**: viết `fib` đệ quy thường, có memo và vòng lặp. Đo thời gian tính `fib(40)` của từng cách bằng `System.nanoTime`.

9. **Tháp Hà Nội**: in các bước chuyển `n` đĩa từ cột A sang cột C qua cột B. Đếm tổng số bước và so sánh với `2^n - 1`.

10. **Refactor**: đoạn code sau làm mọi việc trong `main`. Hãy tách thành các method hợp lý, đặt tên rõ nghĩa:

```java
public static void main(String[] args) {
    int[] a = {7, 3, 9, 1};
    int s = 0;
    for (int x : a) s += x;
    double avg = (double) s / a.length;
    int m = a[0];
    for (int x : a) if (x > m) m = x;
    System.out.println("Tổng " + s + ", trung bình " + avg + ", lớn nhất " + m);
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cú pháp khai báo method và thế nào là chữ ký method.
- Quy tắc `return`, method `void`, thoát sớm.
- Khác biệt giữa method `static` và method của object.
- Java luôn truyền tham trị, hệ quả với primitive và với object.
- Varargs và quy tắc của nó.
- Quy tắc overloading và thứ tự Java chọn method.
- Phạm vi biến cục bộ và shadowing.
- Đệ quy, call stack, `StackOverflowError`, memoization.
- Các nguyên tắc viết method ngắn, rõ ràng, dễ test.
