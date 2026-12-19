# 4. Heap và trie

## Mục lục

1. [Heap là gì](#41-heap-là-gì)
2. [Lưu heap trong mảng](#42-lưu-heap-trong-mảng)
3. [Vun lên khi thêm](#43-vun-lên-khi-thêm)
4. [Vun xuống khi lấy](#44-vun-xuống-khi-lấy)
5. [k phần tử lớn nhất](#45-k-phần-tử-lớn-nhất)
6. [Sắp xếp vun đống](#46-sắp-xếp-vun-đống)
7. [Trie cho tìm theo tiền tố](#47-trie-cho-tìm-theo-tiền-tố)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Heap là gì

Heap nhỏ nhất là cây nhị phân thỏa hai điều:

| Điều kiện | Ý nghĩa |
|---|---|
| Cây đầy đủ | Mọi tầng đầy, trừ tầng cuối được lấp từ trái sang |
| Tính chất heap | Mọi node nhỏ hơn hoặc bằng các con của nó |

Hệ quả: gốc luôn nhỏ nhất. Khác với BST, heap **không** sắp xếp anh em trái phải, nên không tìm kiếm được nhanh. Heap chỉ giỏi một việc: lấy phần tử nhỏ nhất. `PriorityQueue` ở phần 03 là một heap nhỏ nhất.

---

## 4.2 Lưu heap trong mảng

Vì cây đầy đủ, lưu theo tầng vào mảng, không cần con trỏ:

```text
              1                  chỉ số:  0  1  2  3  4  5
            /   \                mảng:   [1, 3, 2, 5, 9, 8]
           3     2
          / \   /                con của i:  2i + 1 và 2i + 2
         5   9 8                 cha của i:  (i - 1) / 2
```

Không có object node, dữ liệu liên tiếp trong bộ nhớ: nhanh như `ArrayList`.

---

## 4.3 Vun lên khi thêm

Đặt phần tử mới vào cuối mảng, rồi đổi chỗ với cha chừng nào còn nhỏ hơn cha:

```java
a[size] = v; int i = size++;
while (i > 0 && a[(i - 1) / 2] > a[i]) {
    int p = (i - 1) / 2;
    swap(a, p, i);
    i = p;
}
```

Kết quả thật khi thêm lần lượt 5, 3, 8, 1, 9, 2:

```text
offer 5 -> [5]
offer 3 -> [3, 5]
offer 8 -> [3, 5, 8]
offer 1 -> [1, 3, 8, 5]
offer 9 -> [1, 3, 8, 5, 9]
offer 2 -> [1, 3, 2, 5, 9, 8]
```

Thêm 1: vào chỉ số 3, nhỏ hơn cha 3 nên đổi, rồi nhỏ hơn gốc 3 nên đổi tiếp lên gốc. Tối đa `log n` lần đổi: `O(log n)`.

---

## 4.4 Vun xuống khi lấy

Lấy gốc ra, đưa phần tử cuối lên gốc, rồi đổi chỗ với con **nhỏ hơn** chừng nào còn lớn hơn con:

```java
int top = a[0];
a[0] = a[--size];
int i = 0;
while (true) {
    int l = 2 * i + 1, r = l + 1, m = i;
    if (l < size && a[l] < a[m]) m = l;
    if (r < size && a[r] < a[m]) m = r;
    if (m == i) break;
    swap(a, m, i); i = m;
}
```

Kết quả thật khi lấy hết:

```text
poll order: 1 2 3 5 8 9
```

Heap lớn nhất trong Java: `new PriorityQueue<>(Comparator.reverseOrder())`. Kết quả thật với cùng dữ liệu:

```text
max-heap peek=9
```

---

## 4.5 k phần tử lớn nhất

Giữ một heap **nhỏ nhất** kích thước `k`. Phần tử mới lớn hơn đỉnh heap thì thay đỉnh. Cuối cùng heap chứa `k` phần tử lớn nhất.

```java
for (int x : data) {
    if (top.size() < k) top.offer(x);
    else if (x > top.peek()) { top.poll(); top.offer(x); }
}
```

Kết quả thật, tìm 5 số lớn nhất trong 10 triệu số, hai lần chạy:

```text
top 5 of 1e7: heap with peek check 32 ms, full sort 1707 ms
top 5 of 1e7: heap with peek check 24 ms, full sort 1450 ms
```

`O(n log k)` thời gian, `O(k)` bộ nhớ, so với `O(n log n)` khi sắp xếp toàn bộ. Dữ liệu đến dạng luồng như log, sự kiện thì không sắp xếp toàn bộ được, heap kích thước `k` vẫn làm được.

Dùng heap **nhỏ nhất** để tìm `k` phần tử **lớn nhất**: đỉnh là phần tử yếu nhất trong nhóm, dễ bị loại.

---

## 4.6 Sắp xếp vun đống

Dựng heap lớn nhất ngay trên mảng, rồi lặp: đổi gốc về cuối, thu nhỏ heap, vun xuống.

```java
for (int i = n / 2 - 1; i >= 0; i--) sift(a, i, n);         // dựng heap O(n)
for (int end = n - 1; end > 0; end--) { swap(a, 0, end); sift(a, 0, end); }
```

Kết quả thật:

```text
heapSort [10, 11, 20, 45, 52, 78, 80, 83, 86, 98] equals Arrays.sort=true
```

Luôn `O(n log n)`, không cần mảng phụ, nhưng không ổn định và truy cập bộ nhớ nhảy cóc nên thực tế chậm hơn sắp xếp nhanh.

---

## 4.7 Trie cho tìm theo tiền tố

Trie là cây mà mỗi cạnh là một ký tự. Các từ chung tiền tố dùng chung node.

```text
gốc ─ j ─┬─ a ─┬─ r                               jar
          │     └─ v ─ a                           java
          │              └─ s ─ c ─ r ─ i ─ p ─ t   javascript
          ├─ d ─ b ─ c                             jdbc
          ├─ s ─ o ─ n                             json
          ├─ u ─ n ─ i ─ t                         junit
          └─ v ─ m                                 jvm
```

Kết quả thật với 7 từ:

```text
words=7 total chars=33 trie nodes=24
startsWith ja -> [jar, java, javascript], j -> [jar, java, javascript, jdbc, json, junit, jvm], py -> []
```

- Tìm theo tiền tố tốn `O(độ dài tiền tố)`, không phụ thuộc số từ, cộng thời gian liệt kê kết quả.
- Dùng cho gợi ý tự động khi gõ tìm kiếm, định tuyến URL theo đường dẫn, lọc theo tiền tố IP.
- Tốn bộ nhớ: mỗi node một map con. Với tập từ nhỏ, `TreeSet.subSet(prefix, prefix + Character.MAX_VALUE)` cũng làm được. Kết quả thật:

```text
subSet ja -> [jar, java, javascript]
```

---

## 4.8 Câu hỏi ôn tập

1. Hai điều kiện của heap nhỏ nhất là gì? Heap khác BST thế nào?
2. Với phần tử ở chỉ số `i`, chỉ số của cha và hai con là gì?
3. Mô tả vun lên và vun xuống. Vì sao cả hai `O(log n)`?
4. Tạo heap lớn nhất trong Java thế nào?
5. Vì sao dùng heap nhỏ nhất để tìm `k` phần tử lớn nhất? Độ phức tạp?
6. Ưu và nhược điểm của sắp xếp vun đống?
7. Trie hợp với bài toán nào? Nhược điểm của nó?
