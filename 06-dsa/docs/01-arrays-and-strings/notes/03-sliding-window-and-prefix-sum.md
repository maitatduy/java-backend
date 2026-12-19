# 3. Cửa sổ trượt và tổng tiền tố

## Mục lục

1. [Cửa sổ kích thước cố định](#31-cửa-sổ-kích-thước-cố-định)
2. [Cửa sổ co giãn](#32-cửa-sổ-co-giãn)
3. [Chuỗi con dài nhất không lặp ký tự](#33-chuỗi-con-dài-nhất-không-lặp-ký-tự)
4. [Tổng tiền tố](#34-tổng-tiền-tố)
5. [Chọn kỹ thuật nào](#35-chọn-kỹ-thuật-nào)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Cửa sổ kích thước cố định

Bài toán: doanh thu tám ngày, tìm tổng lớn nhất của ba ngày liên tiếp.

Vét cạn tính lại từng cửa sổ, `O(n * k)`:

```java
for (int i = 0; i + k <= a.length; i++) {
    int sum = 0;
    for (int j = i; j < i + k; j++) sum += a[j];
    best = Math.max(best, sum);
}
```

Cửa sổ trượt: khi trượt sang phải một ô, **cộng phần tử mới vào, trừ phần tử cũ ra**, `O(n)`:

```java
for (int i = 0; i < k; i++) sum += a[i];
int best = sum;
for (int i = k; i < a.length; i++) {
    sum += a[i] - a[i - k];
    best = Math.max(best, sum);
}
```

```text
 3  8  2  7  4  9  1  6
[3  8  2] 7              tổng 13
 3 [8  2  7] 4           tổng 13 + 7 - 3 = 17
```

Kết quả thật với `{3, 8, 2, 7, 4, 9, 1, 6}`, rồi với một triệu phần tử và `k = 1000`:

```text
brute  max 3-day sum = 20 steps=18
window max 3-day sum = 20 steps=8
n=1e6 k=1000 brute steps=999001000
n=1e6 k=1000 window steps=1000000
```

Gần một tỉ bước so với một triệu bước.

---

## 3.2 Cửa sổ co giãn

Khi độ dài cửa sổ không cố định: mở rộng `right` từng bước, và **co `left`** khi cửa sổ vi phạm hoặc đã thỏa điều kiện.

Bài toán: độ dài ngắn nhất của đoạn con có tổng ít nhất 7 trong `[2, 3, 1, 2, 4, 3]`:

```java
for (int right = 0; right < a.length; right++) {
    sum += a[right];
    while (sum >= target) {
        best = Math.min(best, right - left + 1);
        sum -= a[left++];
    }
}
```

Kết quả thật:

```text
min length sum>=7 in [2,3,1,2,4,3] -> 2
```

Đoạn `[4, 3]`. Có vòng `while` bên trong nhưng vẫn `O(n)`: mỗi phần tử được thêm vào một lần và lấy ra tối đa một lần. Lưu ý: cách co này đúng khi mọi phần tử **không âm**.

---

## 3.3 Chuỗi con dài nhất không lặp ký tự

Ghi nhớ vị trí xuất hiện gần nhất của mỗi ký tự. Gặp ký tự đã có trong cửa sổ thì nhảy `left` qua vị trí cũ:

```java
for (int right = 0; right < s.length(); right++) {
    char c = s.charAt(right);
    if (last.containsKey(c) && last.get(c) >= left) left = last.get(c) + 1;
    last.put(c, right);
    if (right - left + 1 > bestLen) { bestLen = right - left + 1; bestStart = left; }
}
```

Kết quả thật:

```text
longest unique of abcabcbb -> abc
longest unique of bbbbb -> b
longest unique of pwwkew -> wke
```

Điều kiện `last.get(c) >= left` quan trọng: ký tự xuất hiện trước cửa sổ hiện tại thì không được kéo `left` lùi lại.

---

## 3.4 Tổng tiền tố

Cần trả lời **nhiều lần** câu hỏi "tổng từ vị trí `i` tới `j` là bao nhiêu". Tính trước mảng `p` với `p[i]` là tổng `i` phần tử đầu:

```java
int[] p = new int[a.length + 1];
for (int i = 0; i < a.length; i++) p[i + 1] = p[i] + a[i];
// tổng a[i..j] = p[j + 1] - p[i]
```

Kết quả thật:

```text
prefix = [0, 3, 11, 13, 20, 24, 33, 34, 40]
sum of sales[2..5] = p[6] - p[2] = 22
check by loop = 22
```

| | Mỗi câu hỏi | `q` câu hỏi |
|---|---|---|
| Cộng bằng vòng lặp | `O(n)` | `O(q * n)` |
| Tổng tiền tố | `O(1)` sau khi chuẩn bị `O(n)` | `O(n + q)` |

Phần tử đầu `p[0] = 0` giúp công thức không cần trường hợp đặc biệt khi `i = 0`. Tổng tiền tố dùng cho báo cáo doanh thu theo khoảng ngày, tổng điểm theo khoảng thời gian.

---

## 3.5 Chọn kỹ thuật nào

| Dấu hiệu trong đề | Kỹ thuật |
|---|---|
| Mảng đã sắp xếp, tìm cặp | Hai con trỏ hai đầu |
| Lọc, xóa tại chỗ | Con trỏ đọc và ghi |
| Đoạn con liên tiếp độ dài `k` | Cửa sổ cố định |
| Đoạn con liên tiếp ngắn nhất hoặc dài nhất thỏa điều kiện | Cửa sổ co giãn |
| Nhiều câu hỏi tổng trên một đoạn | Tổng tiền tố |

---

## 3.6 Câu hỏi ôn tập

1. Cửa sổ trượt cố định cập nhật tổng thế nào khi dịch một ô?
2. Với một triệu phần tử và `k = 1000`, vét cạn và cửa sổ trượt chênh nhau bao nhiêu bước?
3. Vì sao cửa sổ co giãn có `while` lồng nhưng vẫn `O(n)`?
4. Cách co cửa sổ theo tổng đúng với điều kiện gì của dữ liệu?
5. Vì sao cần điều kiện `last.get(c) >= left` trong bài chuỗi con không lặp?
6. Tổng đoạn `a[i..j]` tính từ mảng tiền tố thế nào? Vì sao `p[0] = 0`?
7. Nhận diện kỹ thuật từ đề bài thế nào?
