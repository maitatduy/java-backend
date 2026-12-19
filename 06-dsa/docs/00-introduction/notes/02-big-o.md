# 2. Ký hiệu Big-O

## Mục lục

1. [Big-O mô tả điều gì](#21-big-o-mô-tả-điều-gì)
2. [Các bậc thường gặp](#22-các-bậc-thường-gặp)
3. [Đếm số phép toán](#23-đếm-số-phép-toán)
4. [Quy tắc rút gọn](#24-quy-tắc-rút-gọn)
5. [Kích thước đầu vào và giới hạn thực tế](#25-kích-thước-đầu-vào-và-giới-hạn-thực-tế)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Big-O mô tả điều gì

Big-O mô tả **số bước tăng thế nào khi đầu vào lớn lên**, không phải số giây. Kích thước đầu vào thường gọi là `n`: số phần tử của mảng, số ký tự của chuỗi, số đỉnh của đồ thị.

- `O(n)`: đầu vào gấp đôi thì số bước gấp đôi.
- `O(n^2)`: đầu vào gấp đôi thì số bước gấp bốn.
- `O(1)`: số bước không đổi dù `n` lớn bao nhiêu.

Big-O thường nói về **trường hợp xấu nhất** và **khi `n` đủ lớn**.

---

## 2.2 Các bậc thường gặp

| Big-O | Tên | Ví dụ |
|---|---|---|
| `O(1)` | Hằng số | Truy cập `a[i]`, `HashMap.get` trung bình |
| `O(log n)` | Logarit | Tìm kiếm nhị phân, thao tác trên cây cân bằng |
| `O(n)` | Tuyến tính | Duyệt mảng một lần, `ArrayList.contains` |
| `O(n log n)` | Tuyến tính nhân logarit | Sắp xếp trộn, `Arrays.sort` cho object |
| `O(n^2)` | Bình phương | Hai vòng lặp lồng nhau trên cùng mảng |
| `O(2^n)` | Mũ | Liệt kê mọi tập con, Fibonacci đệ quy ngây thơ |
| `O(n!)` | Giai thừa | Liệt kê mọi hoán vị |

Thứ tự từ nhanh tới chậm: `1 < log n < n < n log n < n^2 < 2^n < n!`.

---

## 2.3 Đếm số phép toán

Mỗi hàm dưới đây đếm số lần thân vòng lặp chạy:

```java
static long logarithmic(int n) { long c = 0; for (int i = n; i > 1; i /= 2) c++; return c; }
static long linear(int n)      { long c = 0; for (int i = 0; i < n; i++) c++; return c; }
static long nLogN(int n)       { long c = 0; for (int i = 0; i < n; i++) for (int j = n; j > 1; j /= 2) c++; return c; }
static long quadratic(int n)   { long c = 0; for (int i = 0; i < n; i++) for (int j = 0; j < n; j++) c++; return c; }
```

Kết quả thật:

```text
       n   O(1) O(log n)       O(n)   O(n log n)         O(n^2)
      10      1        3         10           30            100
     100      1        6        100          600          10000
    1000      1        9       1000         9000        1000000
   10000      1       13      10000       130000      100000000
```

- `n` tăng 1000 lần từ 10 lên 10 000, `O(log n)` chỉ tăng từ 3 lên 13.
- `O(n^2)` tăng một triệu lần, từ 100 lên 100 triệu.

---

## 2.4 Quy tắc rút gọn

| Quy tắc | Ví dụ |
|---|---|
| Bỏ hằng số nhân | `O(3n)` thành `O(n)` |
| Giữ số hạng lớn nhất | `O(n^2 + n + 100)` thành `O(n^2)` |
| Hai đầu vào khác nhau giữ cả hai | Duyệt `a` rồi duyệt `b` là `O(a + b)`, lồng nhau là `O(a * b)` |
| Cơ số logarit không quan trọng | `log2 n` và `log10 n` chỉ khác hằng số |

Vì sao được bỏ hằng số: khi `n` đủ lớn, `100n` vẫn thua `n^2`. Tuy vậy, với `n` nhỏ hằng số có ý nghĩa thật, nên Big-O chỉ là bước đầu để chọn cách làm.

---

## 2.5 Kích thước đầu vào và giới hạn thực tế

Máy tính thông thường làm khoảng 10^8 đến 10^9 phép toán đơn giản mỗi giây. Ước lượng `n` tối đa để chạy trong khoảng một giây:

| Độ phức tạp | `n` tối đa ước lượng |
|---|---|
| `O(n!)` | Khoảng 10 |
| `O(2^n)` | Khoảng 25 |
| `O(n^3)` | Khoảng 500 |
| `O(n^2)` | Khoảng 10^4 |
| `O(n log n)` | Khoảng 10^6 đến 10^7 |
| `O(n)` | Khoảng 10^8 |

Đây là con số ước lượng để đoán nhanh. Ghi chú 4 cho thấy cách đo thật.

---

## 2.6 Câu hỏi ôn tập

1. Big-O đo số giây hay đo điều gì?
2. Sắp xếp bảy bậc độ phức tạp từ nhanh tới chậm.
3. `n` từ 10 lên 10 000 thì `O(log n)` và `O(n^2)` tăng thế nào?
4. Rút gọn `O(5n^2 + 3n + 7)`.
5. Duyệt mảng `a` rồi duyệt mảng `b` có độ phức tạp gì? Lồng nhau thì sao?
6. Vì sao được bỏ hằng số nhân? Khi nào hằng số vẫn quan trọng?
7. Với `n = 100 000`, thuật toán `O(n^2)` có chạy kịp một giây không?
