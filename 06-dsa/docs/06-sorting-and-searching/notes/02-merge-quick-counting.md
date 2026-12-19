# 2. Sắp xếp trộn, sắp xếp nhanh, đếm

## Mục lục

1. [Sắp xếp trộn](#21-sắp-xếp-trộn)
2. [Sắp xếp nhanh](#22-sắp-xếp-nhanh)
3. [Chọn pivot tệ](#23-chọn-pivot-tệ)
4. [Giới hạn n log n](#24-giới-hạn-n-log-n)
5. [Sắp xếp đếm](#25-sắp-xếp-đếm)
6. [So sánh tổng hợp](#26-so-sánh-tổng-hợp)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Sắp xếp trộn

Chia đôi mảng, sắp xếp từng nửa bằng đệ quy, rồi **trộn** hai nửa đã sắp bằng hai con trỏ, giống bài trộn hai danh sách ở phần 02.

```java
void mergeSort(int[] a, int[] tmp, int lo, int hi) {
    if (hi - lo < 1) return;
    int mid = (lo + hi) >>> 1;
    mergeSort(a, tmp, lo, mid);
    mergeSort(a, tmp, mid + 1, hi);
    int i = lo, j = mid + 1, k = lo;
    while (i <= mid && j <= hi) tmp[k++] = a[i] <= a[j] ? a[i++] : a[j++];   // <= giữ ổn định
    while (i <= mid) tmp[k++] = a[i++];
    while (j <= hi)  tmp[k++] = a[j++];
    System.arraycopy(tmp, lo, a, lo, hi - lo + 1);
}
```

```text
[5 2 9 1 | 5 6 3 8]          chia
[5 2 | 9 1] [5 6 | 3 8]      chia
[2 5] [1 9] [5 6] [3 8]      trộn
[1 2 5 9]   [3 5 6 8]        trộn
[1 2 3 5 5 6 8 9]            trộn
```

- `log n` tầng, mỗi tầng trộn tổng cộng `n` phần tử: luôn `O(n log n)`, kể cả xấu nhất.
- Cần mảng phụ `O(n)`.
- Ổn định nhờ `a[i] <= a[j]` ưu tiên nửa trái.

---

## 2.2 Sắp xếp nhanh

Chọn một **pivot**, phân hoạch để phần tử nhỏ hơn pivot sang trái, còn lại sang phải, rồi đệ quy hai bên. Phân hoạch dùng hai con trỏ:

```java
int pivot = a[hi], i = lo;
for (int j = lo; j < hi; j++)
    if (a[j] < pivot) swap(a, i++, j);
swap(a, i, hi);                  // pivot về đúng vị trí cuối cùng
quick(a, lo, i - 1); quick(a, i + 1, hi);
```

- Trung bình `O(n log n)`, không cần mảng phụ, chỉ tốn stack đệ quy.
- Không ổn định.
- Trong đo thật ở ghi chú 1, nhanh nhất dù số phép so sánh nhiều hơn sắp xếp trộn: ít sao chép dữ liệu, truy cập bộ nhớ liên tiếp.

---

## 2.3 Chọn pivot tệ

Pivot là phần tử cuối. Nếu mảng **đã sắp xếp**, mỗi lần phân hoạch chỉ bớt đúng một phần tử. Kết quả thật:

```text
already sorted n=10000, quick last-element pivot vs random pivot
  quick-last cmp=   49,995,000    157 ms
  quick-rand cmp=      153,022      1 ms
quick-last on sorted n=100000: StackOverflowError
```

| Pivot | Mảng đã sắp xếp |
|---|---|
| Phần tử cuối | `O(n^2)` thời gian, độ sâu đệ quy `n`, tràn stack |
| Ngẫu nhiên | `O(n log n)` kỳ vọng |

Dữ liệu đã sắp xếp hoặc gần sắp xếp rất phổ biến trong thực tế, ví dụ dữ liệu theo thời gian. Luôn chọn pivot ngẫu nhiên, hoặc trung vị của ba phần tử.

---

## 2.4 Giới hạn n log n

Mọi thuật toán sắp xếp **chỉ dựa trên so sánh** cần ít nhất khoảng `n log n` phép so sánh trong trường hợp xấu nhất. Lý do ngắn gọn: có `n!` thứ tự có thể, mỗi phép so sánh chỉ loại được tối đa một nửa số khả năng, nên cần ít nhất `log2(n!)` phép so sánh, xấp xỉ `n log n`.

Với `n = 20 000`, `n log2 n` khoảng 286 000. Sắp xếp trộn đo được 261 011 phép so sánh, sát giới hạn này.

Muốn nhanh hơn thì phải **không so sánh**: tận dụng đặc điểm của dữ liệu, như sắp xếp đếm.

---

## 2.5 Sắp xếp đếm

Khi giá trị nằm trong khoảng nhỏ `0..k`, đếm số lần xuất hiện của mỗi giá trị rồi viết lại theo thứ tự:

```java
int[] c = new int[max + 1];
for (int x : a) c[x]++;
int k = 0;
for (int v = 0; v <= max; v++) while (c[v]-- > 0) out[k++] = v;
```

Kết quả thật với một triệu tuổi trong khoảng 0 đến 119:

```text
1e6 ages 0..119: counting sort 16 ms, Arrays.sort 96 ms, equal=true
```

`O(n + k)`. Chỉ hợp khi `k` nhỏ: tuổi, điểm thi, mã trạng thái, số sao đánh giá. Với `int` bất kỳ thì `k` quá lớn.

---

## 2.6 So sánh tổng hợp

| Thuật toán | Trung bình | Xấu nhất | Bộ nhớ thêm | Ổn định | Ghi chú |
|---|---|---|---|---|---|
| Chèn | `O(n^2)` | `O(n^2)` | `O(1)` | Có | Nhanh với đoạn nhỏ, gần sắp xếp |
| Trộn | `O(n log n)` | `O(n log n)` | `O(n)` | Có | Bảo đảm thời gian, sắp xếp danh sách liên kết, dữ liệu ngoài bộ nhớ |
| Nhanh | `O(n log n)` | `O(n^2)` | `O(log n)` stack | Không | Nhanh nhất thực tế nếu pivot tốt |
| Đếm | `O(n + k)` | `O(n + k)` | `O(k)` | Có thể | Chỉ với khoảng giá trị nhỏ |

---

## 2.7 Câu hỏi ôn tập

1. Mô tả ba bước của sắp xếp trộn. Vì sao luôn `O(n log n)`?
2. Vì sao dùng `<=` khi trộn?
3. Phân hoạch trong sắp xếp nhanh hoạt động thế nào?
4. Vì sao pivot là phần tử cuối lại tệ với mảng đã sắp xếp? Hậu quả đo được là gì?
5. Giải thích ngắn gọn vì sao sắp xếp bằng so sánh không thể nhanh hơn `n log n`.
6. Khi nào dùng sắp xếp đếm? Độ phức tạp?
