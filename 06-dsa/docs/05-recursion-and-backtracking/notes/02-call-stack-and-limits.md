# 2. Call stack và giới hạn

## Mục lục

1. [Khung stack](#21-khung-stack)
2. [Độ sâu tối đa đo thật](#22-độ-sâu-tối-đa-đo-thật)
3. [Tăng kích thước stack](#23-tăng-kích-thước-stack)
4. [Java không tối ưu đệ quy đuôi](#24-java-không-tối-ưu-đệ-quy-đuôi)
5. [Đổi đệ quy thành vòng lặp](#25-đổi-đệ-quy-thành-vòng-lặp)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Khung stack

Mỗi luồng có một call stack riêng. Mỗi lần gọi method, JVM đẩy một **khung** chứa tham số, biến cục bộ, và chỗ quay về. Method trả về thì khung bị bỏ.

```text
│ factorial(1)  n=1 │  ◄─ đỉnh, đang chạy
│ factorial(2)  n=2 │  chờ
│ factorial(3)  n=3 │  chờ
│ factorial(4)  n=4 │  chờ
│ main              │
└───────────────────┘
```

Vì vậy đệ quy độ sâu `n` tốn `O(n)` bộ nhớ, dù không tạo object nào.

---

## 2.2 Độ sâu tối đa đo thật

Gọi đệ quy không có trường hợp cơ sở và ghi độ sâu lúc gặp `StackOverflowError`. Kết quả thật ba lần chạy cùng một chương trình:

```text
StackOverflowError at depth about 12346
StackOverflowError at depth about 34777
StackOverflowError at depth about 11104
```

Độ sâu tối đa **không cố định**: phụ thuộc kích thước khung, tức số tham số và biến cục bộ, và việc JIT đã biên dịch method hay chưa. Khung của code đã biên dịch thường nhỏ hơn. Đừng thiết kế thuật toán dựa vào con số này. Với stack mặc định, chỉ nên coi vài nghìn tầng là an toàn.

Phần 02 cũng đã gặp lỗi này khi đảo đệ quy danh sách 100 000 node.

---

## 2.3 Tăng kích thước stack

Tùy chọn `-Xss` đặt kích thước stack mỗi luồng. Kết quả thật với `-Xss16m`:

```text
StackOverflowError at depth about 804265
```

| Cách | Khi nào |
|---|---|
| `java -Xss16m ...` | Áp cho mọi luồng, tốn bộ nhớ, ít khi nên dùng |
| `new Thread(null, task, "deep", 256L << 20)` | Một luồng riêng có stack lớn cho tác vụ đặc biệt |
| Đổi sang vòng lặp | Cách nên làm, mục 2.5 |

Kết quả thật khi chạy cùng một hàm trong luồng tạo với stack 256 MB và trong luồng thường:

```text
deep: depth about 16716455
normal: depth about 62516
```

---

## 2.4 Java không tối ưu đệ quy đuôi

Đệ quy đuôi là khi lời gọi đệ quy là việc **cuối cùng**, không còn tính gì sau đó:

```java
long sumTail(long n, long acc) { return n == 0 ? acc : sumTail(n - 1, acc + n); }
```

Một số ngôn ngữ biến dạng này thành vòng lặp, không tốn thêm khung. Java thì không. Kết quả thật, cả với `-Xss16m`:

```text
tail-recursive sum(1e6): StackOverflowError
```

Viết dạng đệ quy đuôi trong Java không giúp tránh tràn stack.

---

## 2.5 Đổi đệ quy thành vòng lặp

| Loại đệ quy | Cách đổi |
|---|---|
| Đệ quy đuôi, một lời gọi | Vòng `while`, biến tích lũy thay cho tham số |
| Nhiều lời gọi: duyệt cây, đồ thị | Tự quản lý một `Deque` làm stack, phần 03 |
| Bài con trùng nhau | Lập bảng từ dưới lên, phần 09 |

```java
long sum(long n) {
    long acc = 0;
    while (n > 0) { acc += n; n--; }
    return acc;
}
```

Backend thường gặp dữ liệu sâu do người dùng tạo: cây danh mục, bình luận lồng nhau, JSON lồng sâu. Dữ liệu càng do bên ngoài quyết định độ sâu thì càng nên dùng vòng lặp với stack tự quản lý, hoặc giới hạn độ sâu.

---

## 2.6 Câu hỏi ôn tập

1. Một khung stack chứa gì? Vì sao đệ quy sâu `n` tốn `O(n)` bộ nhớ?
2. Vì sao độ sâu tối đa thay đổi giữa các lần chạy?
3. `-Xss` làm gì? Vì sao không nên dùng nó như cách sửa chính?
4. Đệ quy đuôi là gì? Java có tối ưu nó không?
5. Kể ba cách đổi đệ quy thành không đệ quy.
6. Kể hai loại dữ liệu backend có thể làm tràn stack nếu duyệt đệ quy.
