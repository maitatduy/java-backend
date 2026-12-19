# 1. Các thuật toán sắp xếp đơn giản

## Mục lục

1. [Vì sao học sắp xếp](#11-vì-sao-học-sắp-xếp)
2. [Sắp xếp nổi bọt](#12-sắp-xếp-nổi-bọt)
3. [Sắp xếp chọn](#13-sắp-xếp-chọn)
4. [Sắp xếp chèn](#14-sắp-xếp-chèn)
5. [Đo thật trên dữ liệu ngẫu nhiên](#15-đo-thật-trên-dữ-liệu-ngẫu-nhiên)
6. [Dữ liệu gần sắp xếp](#16-dữ-liệu-gần-sắp-xếp)
7. [Tính ổn định](#17-tính-ổn-định)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao học sắp xếp

Trong code thật bạn gần như luôn gọi `Arrays.sort` hoặc `List.sort`. Học sắp xếp để:

- Hiểu vì sao các method đó nhanh và khi nào chúng chậm.
- Nhận ra các ý tưởng dùng lại ở nơi khác: chia để trị, hai con trỏ, phân hoạch.
- Biết rằng dữ liệu đã sắp xếp mở ra tìm kiếm nhị phân, hai con trỏ, loại trùng dễ dàng.

Mọi thí nghiệm trong phần này đều so kết quả với `Arrays.sort` để chắc chắn cài đặt đúng.

---

## 1.2 Sắp xếp nổi bọt

So sánh từng cặp kề nhau, đổi chỗ nếu sai thứ tự. Sau mỗi vòng, phần tử lớn nhất "nổi" về cuối.

```java
for (int i = 0; i < a.length - 1; i++) {
    boolean swapped = false;
    for (int j = 0; j < a.length - 1 - i; j++)
        if (a[j] > a[j + 1]) { swap(a, j, j + 1); swapped = true; }
    if (!swapped) break;          // không đổi chỗ lần nào: đã sắp xếp
}
```

`O(n^2)`. Gần như chỉ dùng để dạy học.

---

## 1.3 Sắp xếp chọn

Mỗi vòng tìm phần tử nhỏ nhất trong phần chưa sắp xếp, đặt nó vào đầu phần đó.

```java
for (int i = 0; i < a.length - 1; i++) {
    int m = i;
    for (int j = i + 1; j < a.length; j++) if (a[j] < a[m]) m = j;
    swap(a, i, m);
}
```

Luôn đúng `n * (n - 1) / 2` phép so sánh, dù dữ liệu thế nào. Ưu điểm duy nhất: chỉ `n - 1` lần đổi chỗ.

---

## 1.4 Sắp xếp chèn

Giống xếp bài trên tay: lấy từng phần tử, dời các phần tử lớn hơn sang phải, chèn nó vào đúng chỗ.

```java
for (int i = 1; i < a.length; i++) {
    int x = a[i], j = i - 1;
    while (j >= 0 && a[j] > x) { a[j + 1] = a[j]; j--; }
    a[j + 1] = x;
}
```

Kết quả thật:

```text
insertion [5, 2, 9, 1, 5, 6] -> [1, 2, 5, 5, 6, 9]
```

Vòng `while` dừng ngay khi gặp phần tử không lớn hơn, nên với dữ liệu gần sắp xếp nó gần như không chạy.

---

## 1.5 Đo thật trên dữ liệu ngẫu nhiên

Đếm số phép so sánh và đo thời gian, đã khởi động JIT. Kết quả thật:

```text
random n=20000
  bubble     cmp=  199,978,524   1221 ms
  selection  cmp=  199,990,000    513 ms
  insertion  cmp=  100,741,881    257 ms
  merge      cmp=      261,011      3 ms
  quick      cmp=      355,152      2 ms
random n=40000
  bubble     cmp=  799,946,070   3320 ms
  selection  cmp=  799,980,000    890 ms
  insertion  cmp=  400,595,278    836 ms
  merge      cmp=      561,808      8 ms
  quick      cmp=      735,285      4 ms
```

- `n` gấp đôi, ba thuật toán đơn giản tăng số phép so sánh **gấp bốn**: đúng `O(n^2)`.
- Sắp xếp chèn so sánh khoảng một nửa so với hai thuật toán kia, vì trung bình chỉ dời nửa đoạn đã sắp.
- Sắp xếp trộn và sắp xếp nhanh, ghi chú 2, chỉ cần vài trăm nghìn phép so sánh: `O(n log n)`.

---

## 1.6 Dữ liệu gần sắp xếp

Mảng 40 000 phần tử đã sắp xếp, đổi chỗ ngẫu nhiên 20 cặp kề nhau. Kết quả thật:

```text
nearly sorted n=40000 (20 adjacent swaps)
  insertion  cmp=       40,019      0 ms
  selection  cmp=  799,980,000    877 ms
```

Sắp xếp chèn là `O(n)` với dữ liệu gần sắp xếp, sắp xếp chọn vẫn `O(n^2)`. Vì vậy các thuật toán sắp xếp thực tế, kể cả của Java, dùng sắp xếp chèn cho các đoạn nhỏ.

| Thuật toán | Tốt nhất | Trung bình | Xấu nhất | Bộ nhớ thêm | Ổn định |
|---|---|---|---|---|---|
| Nổi bọt có cờ dừng | `O(n)` | `O(n^2)` | `O(n^2)` | `O(1)` | Có |
| Chọn | `O(n^2)` | `O(n^2)` | `O(n^2)` | `O(1)` | Không |
| Chèn | `O(n)` | `O(n^2)` | `O(n^2)` | `O(1)` | Có |

---

## 1.7 Tính ổn định

Thuật toán **ổn định** giữ nguyên thứ tự ban đầu của các phần tử bằng nhau. Với số nguyên thì không quan trọng. Với object thì rất quan trọng: sắp xếp đơn hàng theo số tiền, các đơn cùng số tiền vẫn phải giữ thứ tự cũ, ví dụ thứ tự thời gian. Ghi chú 3 kiểm tra tính ổn định của `List.sort`.

- Chèn ổn định vì dùng `a[j] > x`, không dời phần tử bằng `x`.
- Chọn không ổn định vì phép đổi chỗ xa có thể đưa một phần tử vượt qua phần tử bằng nó.

---

## 1.8 Câu hỏi ôn tập

1. Vì sao vẫn nên học sắp xếp dù đã có `Arrays.sort`?
2. Mô tả ý tưởng của nổi bọt, chọn, chèn trong một câu mỗi thuật toán.
3. Theo kết quả đo, khi `n` gấp đôi thì số phép so sánh của ba thuật toán đơn giản tăng bao nhiêu lần?
4. Vì sao sắp xếp chèn nhanh với dữ liệu gần sắp xếp còn sắp xếp chọn thì không?
5. Thuật toán ổn định là gì? Cho một ví dụ trong backend cần tính ổn định.
6. Vì sao sắp xếp chọn không ổn định?
