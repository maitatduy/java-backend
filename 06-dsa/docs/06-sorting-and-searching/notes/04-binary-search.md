# 4. Tìm kiếm nhị phân

## Mục lục

1. [Ý tưởng](#41-ý-tưởng)
2. [Cài đặt](#42-cài-đặt)
3. [Lỗi tràn số khi tính mid](#43-lỗi-tràn-số-khi-tính-mid)
4. [Arrays.binarySearch](#44-arraysbinarysearch)
5. [Cận dưới và phần tử lặp](#45-cận-dưới-và-phần-tử-lặp)
6. [Tìm kiếm trên đáp án](#46-tìm-kiếm-trên-đáp-án)
7. [Đo thật](#47-đo-thật)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Ý tưởng

Với mảng **đã sắp xếp**, so sánh với phần tử giữa rồi bỏ đi một nửa. Mỗi bước giảm một nửa nên `O(log n)`.

```text
tìm 9 trong [1, 3, 5, 7, 9, 11, 13]
bước 1: mid=7    9 > 7, bỏ nửa trái     [9, 11, 13]
bước 2: mid=11   9 < 11, bỏ nửa phải    [9]
bước 3: mid=9    tìm thấy ở chỉ số 4
```

Một triệu phần tử chỉ cần khoảng 20 bước, một tỉ phần tử khoảng 30 bước.

---

## 4.2 Cài đặt

```java
int lo = 0, hi = a.length - 1;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (a[mid] == target) return mid;
    if (a[mid] < target) lo = mid + 1;
    else hi = mid - 1;
}
return -1;
```

Kết quả thật:

```text
binarySearch 9 -> 4 steps=3, 4 -> -1
n=1e6 worst steps=20
```

| Chi tiết | Sai thì |
|---|---|
| `lo <= hi`, đoạn đóng `[lo, hi]` | Dùng `<` bỏ sót trường hợp còn một phần tử |
| `lo = mid + 1`, `hi = mid - 1` | Dùng `lo = mid` có thể lặp vô hạn |

Chọn một quy ước đoạn và giữ nhất quán. Đa số lỗi tìm kiếm nhị phân là lệch một đơn vị.

---

## 4.3 Lỗi tràn số khi tính mid

Kết quả thật với `lo = 1 500 000 000`, `hi = 2 000 000 000`:

```text
(lo + hi) / 2 = -397483648, lo + (hi - lo) / 2 = 1750000000, (lo + hi) >>> 1 = 1750000000
```

`lo + hi` vượt `Integer.MAX_VALUE` thành số âm. Mảng hơn một tỉ phần tử hiếm gặp, nhưng lỗi này xuất hiện ngay khi tìm kiếm nhị phân trên **khoảng giá trị** lớn như mục 4.6. Viết `lo + (hi - lo) / 2` hoặc `(lo + hi) >>> 1`.

---

## 4.4 Arrays.binarySearch

Kết quả thật với `a = [1, 3, 5, 7, 9, 11, 13]`:

```text
Arrays.binarySearch 7 -> 3, 4 -> -3, 100 -> -8
```

Không tìm thấy thì trả `-(vị trí chèn) - 1`. Số 4 lẽ ra nằm ở chỉ số 2, nên trả `-3`. Vị trí chèn lấy lại bằng `-(kết quả) - 1`. Trừ thêm 1 để không nhầm với 0 khi vị trí chèn là 0.

Mảng **chưa sắp xếp** thì kết quả vô nghĩa, không có lỗi nào báo. Kết quả thật:

```text
Arrays.binarySearch on unsorted [9,1,7,3,5] for 9 -> -6
```

Số 9 có trong mảng nhưng báo không tìm thấy.

---

## 4.5 Cận dưới và phần tử lặp

Khi có phần tử lặp, `Arrays.binarySearch` trả về **một** vị trí bất kỳ của nó. Muốn vị trí đầu tiên, dùng **cận dưới**: vị trí đầu tiên có giá trị `>= target`.

```java
int lo = 0, hi = a.length;                // đoạn nửa mở [lo, hi)
while (lo < hi) {
    int mid = (lo + hi) >>> 1;
    if (a[mid] < target) lo = mid + 1; else hi = mid;
}
return lo;
```

Kết quả thật với `[1, 2, 2, 2, 3, 5]`:

```text
dup [1,2,2,2,3,5]: Arrays.binarySearch 2 -> 2, lowerBound 2 -> 1, lowerBound 3 -> 4, count of 2 = 3, lowerBound 4 -> 5
```

- Số lần xuất hiện của `x` bằng `lowerBound(x + 1) - lowerBound(x)`.
- `lowerBound(4) = 5`: 4 không có, nhưng biết được nó nên chèn ở đâu.
- `TreeMap.ceilingKey`, `floorKey` trả lời cùng loại câu hỏi trên cây, phần 07.

---

## 4.6 Tìm kiếm trên đáp án

Tìm kiếm nhị phân không chỉ dùng cho mảng. Nó dùng được cho mọi câu hỏi dạng: "giá trị nhỏ nhất thỏa điều kiện", khi điều kiện **đơn điệu**: sai, sai, ..., sai, đúng, đúng, ..., đúng.

Ví dụ: các kiện hàng nặng `1..10` phải chở **theo thứ tự** trong 5 ngày. Sức chở nhỏ nhất của xe là bao nhiêu?

- Sức chở `c` chở được trong 5 ngày thì mọi `c' > c` cũng chở được: đơn điệu.
- Khoảng tìm: từ kiện nặng nhất tới tổng khối lượng.

```java
int lo = max(w), hi = sum(w);
while (lo < hi) {
    int mid = (lo + hi) >>> 1;
    if (canShip(w, days, mid)) hi = mid; else lo = mid + 1;
}
return lo;
```

Kết quả thật, kèm căn bậc hai nguyên tính cùng cách:

```text
ship [1..10] in 5 days: capacity 15
isqrt 17=4 1e18=1000000000 Long.MAX=3037000499
```

Trong backend, ý tưởng này dùng để tìm cấu hình nhỏ nhất đạt yêu cầu: số luồng, kích thước batch, khi có cách kiểm tra "đạt hay không". `git bisect` ở module Git cũng là tìm kiếm nhị phân trên lịch sử commit.

---

## 4.7 Đo thật

2000 lần tìm trong mảng một triệu phần tử đã sắp xếp. Kết quả thật:

```text
2000 searches in 1e6: linear 1436 ms, binary 2582 us, found 4000
```

Nhanh hơn khoảng 500 lần. Nhưng phải sắp xếp trước, tốn `O(n log n)`. Đáng làm khi tìm nhiều lần trên cùng dữ liệu. Chỉ tìm một lần thì duyệt tuyến tính `O(n)` rẻ hơn. Còn nếu dữ liệu thay đổi liên tục, cân nhắc `HashSet` hoặc `TreeSet`.

---

## 4.8 Câu hỏi ôn tập

1. Điều kiện để dùng tìm kiếm nhị phân là gì? Một triệu phần tử cần bao nhiêu bước?
2. Vì sao `(lo + hi) / 2` có thể sai? Kể hai cách sửa.
3. `Arrays.binarySearch` trả gì khi không tìm thấy? Lấy lại vị trí chèn thế nào?
4. Chuyện gì xảy ra khi gọi `Arrays.binarySearch` trên mảng chưa sắp xếp?
5. Cận dưới là gì? Đếm số lần xuất hiện của `x` bằng cận dưới thế nào?
6. Điều kiện để tìm kiếm nhị phân trên đáp án là gì? Cho một ví dụ.
7. Khi nào sắp xếp rồi tìm kiếm nhị phân không đáng?
