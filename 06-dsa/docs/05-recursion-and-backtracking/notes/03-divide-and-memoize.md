# 3. Chia để trị và ghi nhớ

## Mục lục

1. [Đếm lời gọi để tính độ phức tạp](#31-đếm-lời-gọi-để-tính-độ-phức-tạp)
2. [Lũy thừa nhanh](#32-lũy-thừa-nhanh)
3. [Tháp Hà Nội](#33-tháp-hà-nội)
4. [Bài con trùng nhau và ghi nhớ](#34-bài-con-trùng-nhau-và-ghi-nhớ)
5. [Ba dạng cây lời gọi](#35-ba-dạng-cây-lời-gọi)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Đếm lời gọi để tính độ phức tạp

Thời gian của hàm đệ quy xấp xỉ:

```text
số lời gọi  x  công việc trong mỗi lời gọi, không tính lời gọi con
```

Bộ nhớ là **độ sâu** lớn nhất của cây lời gọi, nhân kích thước khung. Đếm lời gọi bằng một biến tăng dần là cách kiểm tra nhanh nhất, các mục sau đều làm vậy.

---

## 3.2 Lũy thừa nhanh

Cách thường: `x^n = x * x^(n-1)`, `n` lời gọi. Chia để trị: `x^n = (x^(n/2))^2`, nhân thêm `x` nếu `n` lẻ.

```java
long powFast(long x, int n) {
    if (n == 0) return 1;
    long h = powFast(x, n / 2);          // gọi một lần, dùng hai lần
    return n % 2 == 0 ? h * h : h * h * x;
}
```

Kết quả thật:

```text
2^30 naive=1073741824 calls=31, fast=1073741824 calls=6
```

`n` giảm một nửa mỗi lần nên `O(log n)`. Lưu ý: viết `powFast(x, n / 2) * powFast(x, n / 2)` sẽ gọi hai lần và quay về `O(n)`. Ý tưởng này dùng trong mã hóa RSA, tính lũy thừa theo modulo.

---

## 3.3 Tháp Hà Nội

Chuyển `n` đĩa từ cọc `A` sang `C`: chuyển `n - 1` đĩa sang `B`, chuyển đĩa lớn nhất sang `C`, rồi chuyển `n - 1` đĩa từ `B` sang `C`.

```java
void hanoi(int n, char from, char to, char via, List<String> moves) {
    if (n == 0) return;
    hanoi(n - 1, from, via, to, moves);
    moves.add(from + "->" + to);
    hanoi(n - 1, via, to, from, moves);
}
```

Kết quả thật:

```text
hanoi 3: 7 moves [A->C, A->B, C->B, A->C, B->A, B->C, A->C]
hanoi 10: 1023 moves
hanoi 20: 1048575 moves
```

Số bước là `2^n - 1`: mỗi lời gọi sinh hai lời gọi con. Đây là `O(2^n)` thật sự, không có cách nào nhanh hơn vì phải in ra từng bước.

---

## 3.4 Bài con trùng nhau và ghi nhớ

Phần 00 đã đếm số lời gọi của `fib`. Kết quả thật với `fib(40)`:

```text
fib(40)=102334155 calls=331160281 1312 ms
fibMemo(40)=102334155 calls=79 17 us
```

`fib(38)` được tính lại ở cả nhánh `fib(39)` và nhánh `fib(40)`. Ghi nhớ kết quả vào mảng, gặp lại thì trả ngay:

```java
long fibMemo(int n, long[] memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
```

Từ hơn 331 triệu lời gọi xuống 79, từ hơn một giây xuống micro giây. Mỗi giá trị `n` chỉ tính một lần nên `O(n)`. Đây là cửa vào của quy hoạch động ở phần 09.

---

## 3.5 Ba dạng cây lời gọi

| Dạng | Ví dụ | Số lời gọi | Độ sâu |
|---|---|---|---|
| Một nhánh, giảm 1 | `factorial`, `powNaive` | `n` | `n` |
| Một nhánh, chia đôi | `powFast`, tìm kiếm nhị phân | `log n` | `log n` |
| Hai nhánh, giảm 1 | `hanoi`, `fib` không ghi nhớ | khoảng `2^n` | `n` |
| Hai nhánh, chia đôi, `O(n)` mỗi tầng | Sắp xếp trộn, phần 06 | `n` | `log n`, tổng `O(n log n)` |

Dấu hiệu nguy hiểm: hai lời gọi đệ quy, mỗi lời gọi chỉ giảm `n` một chút. Khi đó hãy hỏi các bài con có trùng nhau không. Trùng thì ghi nhớ, không trùng như `hanoi` thì chấp nhận.

---

## 3.6 Câu hỏi ôn tập

1. Công thức xấp xỉ thời gian của hàm đệ quy là gì? Bộ nhớ thì sao?
2. Vì sao `powFast` chỉ cần 6 lời gọi cho `2^30`?
3. Viết `powFast(x, n / 2) * powFast(x, n / 2)` thì độ phức tạp thành bao nhiêu?
4. Vì sao tháp Hà Nội `n` đĩa cần `2^n - 1` bước?
5. Ghi nhớ giảm số lời gọi của `fib(40)` từ bao nhiêu xuống bao nhiêu?
6. Khi nào ghi nhớ giúp được, khi nào không?
