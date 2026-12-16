# 4. Đệ quy và thiết kế method

## Mục lục

1. [Đệ quy là gì](#41-đệ-quy-là-gì)
2. [Đệ quy chạy trên call stack](#42-đệ-quy-chạy-trên-call-stack)
3. [StackOverflowError](#43-stackoverflowerror)
4. [Các ví dụ đệ quy kinh điển](#44-các-ví-dụ-đệ-quy-kinh-điển)
5. [Đệ quy và vòng lặp](#45-đệ-quy-và-vòng-lặp)
6. [Viết method tốt](#46-viết-method-tốt)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Đệ quy là gì

**Đệ quy**, tiếng Anh là recursion, là khi một method **gọi lại chính nó** để giải bài toán nhỏ hơn cùng dạng.

Mọi method đệ quy đúng đều có hai phần:

| Phần | Ý nghĩa |
|---|---|
| Trường hợp cơ sở, base case | Bài toán đủ nhỏ để trả lời ngay, không gọi đệ quy |
| Bước đệ quy, recursive case | Gọi lại chính nó với dữ liệu **nhỏ hơn**, tiến dần về base case |

Ví dụ giai thừa `n! = n * (n - 1)!`, với `0! = 1`:

```java
static long factorial(int n) {
    if (n <= 1) return 1;               // base case
    return n * factorial(n - 1);        // bước đệ quy
}
```

---

## 4.2 Đệ quy chạy trên call stack

Mỗi lần gọi tạo một stack frame mới. Với `factorial(4)`:

```text
gọi xuống                          trả về
factorial(4) = 4 * factorial(3)    = 4 * 6 = 24
  factorial(3) = 3 * factorial(2)  = 3 * 2 = 6
    factorial(2) = 2 * factorial(1)= 2 * 1 = 2
      factorial(1) = 1             base case
```

```text
stack khi đang ở đáy
+-----------------+
| factorial(1)    |  <- đỉnh
| factorial(2)    |
| factorial(3)    |
| factorial(4)    |
| main            |
+-----------------+
```

Các phép nhân chỉ được tính **khi quay về**, lần lượt từ đỉnh xuống.

---

## 4.3 StackOverflowError

Stack có kích thước giới hạn, mặc định thường khoảng 512 KB tới 1 MB mỗi thread. Đệ quy quá sâu làm tràn stack:

```java
static int bad(int n) {
    return bad(n - 1);          // không có base case
}
bad(5);                         // java.lang.StackOverflowError
```

Nguyên nhân thường gặp:

- Quên base case.
- Base case không bao giờ tới được: `factorial(-1)` với điều kiện `n == 0`.
- Bước đệ quy không làm bài toán nhỏ đi: gọi `f(n)` thay vì `f(n - 1)`.
- Dữ liệu quá lớn: đệ quy 100 nghìn tầng có thể tràn stack dù code đúng.

`StackOverflowError` là `Error`, không phải `Exception`, không nên bắt mà phải sửa code. Có thể tăng kích thước stack bằng tham số JVM `-Xss`, nhưng đó chỉ là giải pháp tạm.

Java **không** tối ưu đệ quy đuôi, tiếng Anh là tail call optimization, nên đệ quy sâu luôn tốn stack.

---

## 4.4 Các ví dụ đệ quy kinh điển

### Tổng các chữ số

```java
static int digitSum(int n) {
    if (n < 10) return n;
    return n % 10 + digitSum(n / 10);
}
digitSum(1234)      // 10
```

### Lũy thừa nhanh

```java
static long power(long base, int exp) {
    if (exp == 0) return 1;
    long half = power(base, exp / 2);
    return exp % 2 == 0 ? half * half : half * half * base;
}
```

Chỉ cần khoảng `log2(exp)` lần gọi thay vì `exp` lần.

### Tìm kiếm nhị phân

```java
static int search(int[] a, int key, int lo, int hi) {
    if (lo > hi) return -1;
    int mid = lo + (hi - lo) / 2;       // tránh tràn số khi lo + hi quá lớn
    if (a[mid] == key) return mid;
    if (a[mid] < key) return search(a, key, mid + 1, hi);
    return search(a, key, lo, mid - 1);
}
```

### Fibonacci và bẫy tính lặp

```java
static long fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

Code ngắn nhưng **rất chậm**: `fib(5)` gọi `fib(3)` hai lần, `fib(2)` ba lần. Số lần gọi tăng theo hàm mũ, khoảng `O(2^n)`. `fib(50)` mất rất lâu.

Sửa bằng **ghi nhớ**, tiếng Anh là memoization: lưu kết quả đã tính vào mảng.

```java
static long fibMemo(int n, long[] memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
fibMemo(50, new long[51]);      // nhanh, O(n)
```

---

## 4.5 Đệ quy và vòng lặp

Mọi bài đệ quy đều viết lại được bằng vòng lặp và ngược lại.

```java
static long factorialLoop(int n) {
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}
```

| | Đệ quy | Vòng lặp |
|---|---|---|
| Code | Ngắn, gần với định nghĩa toán học | Dài hơn với bài toán dạng cây |
| Bộ nhớ | Mỗi lần gọi tốn một stack frame | Không tốn thêm stack |
| Rủi ro | `StackOverflowError` khi sâu | Không |
| Hợp với | Cây, đồ thị, chia để trị, quay lui | Duyệt tuần tự, tính tích lũy |

Quy tắc thực tế: dùng vòng lặp cho bài toán tuyến tính như giai thừa, tổng. Dùng đệ quy cho cấu trúc dạng cây như duyệt thư mục, cây nhị phân, sắp xếp trộn, sinh hoán vị.

---

## 4.6 Viết method tốt

| Nguyên tắc | Giải thích |
|---|---|
| Làm một việc | Tên method có chữ "và" thường là dấu hiệu nên tách |
| Ngắn | Thường dưới 20 tới 30 dòng, vừa một màn hình |
| Ít tham số | Tối đa khoảng 3 tới 4, nhiều hơn thì gom thành object |
| Tên rõ nghĩa | Đọc tên là biết làm gì, không cần đọc thân |
| Tránh tác dụng phụ ẩn | Method tên `getTotal` không nên sửa dữ liệu |
| Kiểm tra đầu vào | Thoát sớm hoặc ném exception khi tham số không hợp lệ |
| Tránh tham số boolean | `render(true)` khó hiểu, tách thành hai method có tên rõ |

Ví dụ tách method:

```java
// trước: main làm mọi việc
public static void main(String[] args) {
    // 40 dòng đọc dữ liệu, tính toán, in kết quả
}

// sau: main như mục lục
public static void main(String[] args) {
    int[] scores = readScores();
    double avg = average(scores);
    printReport(scores, avg);
}
```

**Hàm thuần**, tiếng Anh là pure function, là method chỉ phụ thuộc vào tham số và không thay đổi gì bên ngoài. Hàm thuần dễ test và dễ hiểu nhất, nên ưu tiên khi có thể.

---

## 4.7 Câu hỏi ôn tập

1. Hai thành phần bắt buộc của method đệ quy là gì?
2. Vẽ call stack khi gọi `factorial(3)`.
3. Nêu ba nguyên nhân gây `StackOverflowError`.
4. Vì sao Fibonacci đệ quy thông thường chậm? Sửa thế nào?
5. Vì sao tính `mid` bằng `lo + (hi - lo) / 2` thay vì `(lo + hi) / 2`?
6. Khi nào nên dùng đệ quy, khi nào nên dùng vòng lặp?
7. Nêu bốn nguyên tắc viết method tốt.
8. Hàm thuần là gì? Vì sao dễ test?
