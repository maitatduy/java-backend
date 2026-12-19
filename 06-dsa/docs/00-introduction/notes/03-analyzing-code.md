# 3. Phân tích một đoạn code

## Mục lục

1. [Vòng lặp](#31-vòng-lặp)
2. [Vòng lặp chia đôi](#32-vòng-lặp-chia-đôi)
3. [Trường hợp tốt nhất, trung bình, xấu nhất](#33-trường-hợp-tốt-nhất-trung-bình-xấu-nhất)
4. [Đệ quy](#34-đệ-quy)
5. [Độ phức tạp bộ nhớ](#35-độ-phức-tạp-bộ-nhớ)
6. [Chi phí khấu hao](#36-chi-phí-khấu-hao)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Vòng lặp

| Mẫu code | Độ phức tạp |
|---|---|
| Một vòng `for (i = 0; i < n; i++)` | `O(n)` |
| Hai vòng nối tiếp, mỗi vòng `n` | `O(n + n)` = `O(n)` |
| Hai vòng lồng nhau, mỗi vòng `n` | `O(n^2)` |
| Vòng trong chạy `j` từ `i + 1` tới `n` | `n(n-1)/2` lần, vẫn `O(n^2)` |
| Vòng chạy cố định 26 lần, ví dụ bảng chữ cái | `O(1)` |

Ví dụ đếm cặp có tổng bằng 0:

```java
static int countPairsWithSumZero(int[] a) {
    int count = 0;
    for (int i = 0; i < a.length; i++)
        for (int j = i + 1; j < a.length; j++)
            if (a[i] + a[j] == 0) count++;
    return count;
}
```

Số lần so sánh là `n(n-1)/2`, bỏ hằng số và số hạng nhỏ còn `O(n^2)`. Ghi chú 4 đo thời gian thật của hàm này.

Cẩn thận với method gọi bên trong vòng lặp: `list.contains(x)` trong một vòng `n` lần là `O(n^2)`, không phải `O(n)`.

---

## 3.2 Vòng lặp chia đôi

```java
for (int i = n; i > 1; i /= 2) c++;
```

Mỗi bước `i` giảm một nửa. Số bước là số lần chia đôi `n` tới 1, tức `log2 n`. Kết quả thật ở ghi chú 2: `n = 1000` cho 9 bước, `n = 10 000` cho 13 bước.

Dấu hiệu nhận biết `O(log n)`: mỗi bước **loại bỏ một nửa** phần việc còn lại. Tìm kiếm nhị phân ở phần 06 là ví dụ điển hình.

---

## 3.3 Trường hợp tốt nhất, trung bình, xấu nhất

Tìm kiếm tuần tự trên mảng 1000 phần tử, đếm số phép so sánh:

```java
static int indexOf(int[] a, int target) {
    for (int i = 0; i < a.length; i++) { comparisons++; if (a[i] == target) return i; }
    return -1;
}
```

Kết quả thật:

```text
best  (first element): comparisons=1
middle               : comparisons=500
worst (not found)    : comparisons=1000
```

| Trường hợp | Số bước | Big-O |
|---|---|---|
| Tốt nhất | 1 | `O(1)` |
| Trung bình | Khoảng `n/2` | `O(n)` |
| Xấu nhất | `n` | `O(n)` |

Khi nói "tìm kiếm tuần tự là `O(n)`" là nói trường hợp xấu nhất. Trường hợp tốt nhất ít có ý nghĩa vì không bảo đảm được gì.

---

## 3.4 Đệ quy

Fibonacci đệ quy ngây thơ:

```java
static long fib(int n) { fibCalls++; return n < 2 ? n : fib(n - 1) + fib(n - 2); }
```

Kết quả thật:

```text
fib(10)=55 calls=177
fib(20)=6765 calls=21891
fib(30)=832040 calls=2692537
```

`n` tăng 10 mà số lần gọi tăng khoảng 123 lần. Mỗi lần gọi sinh ra hai lần gọi nữa, nên số lần gọi tăng theo hàm mũ, khoảng `O(1.6^n)`, thường viết gọn là `O(2^n)`. Phần 09 giảm xuống `O(n)` bằng cách ghi nhớ kết quả.

Cách phân tích đệ quy: **số lần gọi** nhân **công việc mỗi lần gọi**.

| Đệ quy | Số lần gọi | Độ phức tạp |
|---|---|---|
| `f(n)` gọi `f(n-1)` một lần | `n` | `O(n)` |
| `f(n)` gọi `f(n/2)` một lần | `log n` | `O(log n)` |
| `f(n)` gọi `f(n-1)` hai lần | `2^n` | `O(2^n)` |
| Sắp xếp trộn: hai lần `f(n/2)`, trộn `O(n)` | | `O(n log n)` |

---

## 3.5 Độ phức tạp bộ nhớ

Bộ nhớ **thêm** mà thuật toán cần, không tính đầu vào.

| Code | Bộ nhớ thêm |
|---|---|
| Vài biến đếm | `O(1)` |
| Tạo mảng mới cỡ `n` | `O(n)` |
| Ma trận `n x n` | `O(n^2)` |
| Đệ quy sâu `n` tầng | `O(n)`, do mỗi tầng chiếm một khung trên stack |

Đệ quy quá sâu gây `StackOverflowError`, phần 05 có ví dụ thật. Nhiều bài toán đánh đổi: dùng thêm bộ nhớ, ví dụ một `HashSet`, để giảm thời gian từ `O(n^2)` xuống `O(n)`.

---

## 3.6 Chi phí khấu hao

`ArrayList` dùng mảng bên trong. Mảng đầy thì cấp mảng lớn hơn và **chép** mọi phần tử sang. Một lần `add` có thể tốn `O(n)`, vậy `add` có chậm không?

Mô phỏng hai cách tăng dung lượng, đếm tổng số lần chép khi thêm `n` phần tử:

```java
if (size == capacity) { copies += size; capacity *= 2; }   // nhân đôi
if (size == capacity) { copies += size; capacity += 10; }  // cộng thêm 10
```

Kết quả thật:

```text
        n        copies x2      per add       copies +10
     1000             1023         1.02            49500
    10000            16383         1.64          4995000
   100000           131071         1.31        499950000
  1000000          1048575         1.05      49999500000
```

- **Nhân đôi**: tổng số lần chép luôn dưới `2n`, trung bình chưa tới 2 lần chép mỗi `add`. Gọi là `O(1)` **khấu hao**.
- **Cộng thêm 10**: tổng số lần chép tăng theo `n^2`, một triệu phần tử cần gần 50 tỉ lần chép.

`ArrayList` của Java tăng khoảng 1,5 lần mỗi lần đầy, cùng tinh thần với nhân đôi. Đọc dung lượng mảng bên trong bằng reflection, chạy với `--add-opens java.base/java.util=ALL-UNNAMED`, kết quả thật khi thêm 2000 phần tử:

```text
capacities: 10 15 22 33 49 73 109 163 244 366 549 823 1234 1851 2776 
```

Mỗi bước bằng dung lượng cũ cộng một nửa, ví dụ 10 thành 15, 15 thành 22. Nếu biết trước số phần tử, tạo `new ArrayList<>(n)` để không phải chép lần nào.

---

## 3.7 Câu hỏi ôn tập

1. Hai vòng lặp nối tiếp và hai vòng lồng nhau có độ phức tạp gì?
2. Vì sao `list.contains(x)` trong vòng lặp có thể biến code thành `O(n^2)`?
3. Dấu hiệu của `O(log n)` là gì?
4. Tìm kiếm tuần tự có trường hợp tốt nhất, trung bình, xấu nhất thế nào?
5. Vì sao Fibonacci đệ quy ngây thơ là hàm mũ? Cách phân tích đệ quy là gì?
6. Đệ quy sâu `n` tầng tốn bao nhiêu bộ nhớ?
7. Vì sao `ArrayList.add` là `O(1)` khấu hao? Tăng dung lượng thêm hằng số thì sao?
