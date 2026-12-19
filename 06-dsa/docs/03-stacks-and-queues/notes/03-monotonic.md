# 3. Stack và deque đơn điệu

## Mục lục

1. [Ý tưởng](#31-ý-tưởng)
2. [Phần tử lớn hơn kế tiếp](#32-phần-tử-lớn-hơn-kế-tiếp)
3. [Số ngày chờ trời ấm hơn](#33-số-ngày-chờ-trời-ấm-hơn)
4. [Lớn nhất trong cửa sổ trượt](#34-lớn-nhất-trong-cửa-sổ-trượt)
5. [Nhận diện bài toán](#35-nhận-diện-bài-toán)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Ý tưởng

Stack đơn điệu giữ các phần tử theo thứ tự **luôn giảm** hoặc **luôn tăng** từ đáy lên đỉnh. Khi phần tử mới phá vỡ thứ tự, pop các phần tử ở đỉnh ra, và chính lúc pop là lúc trả lời được câu hỏi cho chúng.

Thường lưu **chỉ số** trong stack thay vì giá trị, để tính được khoảng cách và ghi kết quả đúng vị trí.

---

## 3.2 Phần tử lớn hơn kế tiếp

Với mỗi phần tử, tìm phần tử đầu tiên ở bên phải lớn hơn nó, không có thì `-1`.

Vét cạn: với mỗi `i`, quét sang phải, `O(n^2)`.

Stack đơn điệu giảm:

```java
Deque<Integer> st = new ArrayDeque<>();
for (int i = 0; i < a.length; i++) {
    while (!st.isEmpty() && a[st.peek()] < a[i]) res[st.pop()] = a[i];
    st.push(i);
}
```

Các phần tử trong stack là những phần tử **chưa tìm được** câu trả lời. Phần tử mới lớn hơn đỉnh thì nó chính là câu trả lời cho đỉnh.

```text
a = [4, 5, 2, 25, 7, 8]
i=1  5 > 4: res[0]=5                   stack: 5
i=2  2 < 5: push                        stack: 5 2
i=3  25 > 2: res[2]=25, 25 > 5: res[1]=25   stack: 25
i=4  7 < 25: push                       stack: 25 7
i=5  8 > 7: res[4]=8                    stack: 25 8
còn lại 25, 8: -1
```

Kết quả thật, kèm số bước trên mảng giảm dần 50 000 phần tử:

```text
next greater brute: [5, 25, 25, -1, 8, -1] steps=7
next greater stack: [5, 25, 25, -1, 8, -1] steps=10
decreasing n=50000 brute steps=1249975000
decreasing n=50000 stack steps=50000
```

Mảng nhỏ thì vét cạn còn ít bước hơn. Mảng giảm dần là trường hợp xấu nhất của vét cạn: hơn một tỉ bước so với 50 000. Stack đơn điệu luôn `O(n)` vì mỗi chỉ số được push một lần và pop tối đa một lần.

---

## 3.3 Số ngày chờ trời ấm hơn

Với nhiệt độ mỗi ngày, cần chờ bao nhiêu ngày để có ngày ấm hơn. Cùng mẫu, chỉ ghi **khoảng cách** chỉ số thay vì giá trị:

```java
while (!st.isEmpty() && t[st.peek()] < t[i]) { int j = st.pop(); wait[j] = i - j; }
st.push(i);
```

Kết quả thật:

```text
daily temperatures [73,74,75,71,69,72,76,73] -> [1, 1, 4, 2, 1, 1, 0, 0]
```

Ngày thứ ba 75 độ phải chờ 4 ngày tới 76 độ. Hai ngày cuối không có ngày ấm hơn nên là 0.

---

## 3.4 Lớn nhất trong cửa sổ trượt

Phần 01 trượt cửa sổ để tính **tổng**. Với **giá trị lớn nhất**, không trừ phần tử cũ ra được, nên dùng deque đơn điệu giảm chứa chỉ số:

```java
for (int i = 0; i < a.length; i++) {
    if (!dq.isEmpty() && dq.peekFirst() <= i - k) dq.pollFirst();      // 1. bỏ chỉ số đã ra khỏi cửa sổ
    while (!dq.isEmpty() && a[dq.peekLast()] <= a[i]) dq.pollLast();   // 2. bỏ phần tử nhỏ hơn, không bao giờ là max nữa
    dq.offerLast(i);
    if (i >= k - 1) res[i - k + 1] = a[dq.peekFirst()];                // 3. đầu deque là max
}
```

Kết quả thật:

```text
window max k=3 of [1,3,-1,-3,5,3,6,7] -> [3, 3, 5, 5, 6, 7]
```

Lý lẽ ở bước 2: một phần tử nhỏ hơn mà lại đứng **trước** phần tử mới thì sẽ rời cửa sổ trước, nên không bao giờ còn là lớn nhất. `O(n)`, so với `O(n * k)` nếu tìm lớn nhất lại cho từng cửa sổ.

---

## 3.5 Nhận diện bài toán

| Câu hỏi trong đề | Cấu trúc |
|---|---|
| Phần tử lớn hơn hoặc nhỏ hơn **gần nhất** bên phải hoặc bên trái | Stack đơn điệu |
| Bao xa tới phần tử lớn hơn | Stack đơn điệu lưu chỉ số |
| Lớn nhất hoặc nhỏ nhất của mọi cửa sổ độ dài `k` | Deque đơn điệu |
| Hình chữ nhật lớn nhất trong biểu đồ cột | Stack đơn điệu tăng |

---

## 3.6 Câu hỏi ôn tập

1. Stack đơn điệu là gì? Vì sao thường lưu chỉ số?
2. Trong bài phần tử lớn hơn kế tiếp, các phần tử còn trong stack có ý nghĩa gì?
3. Vì sao stack đơn điệu là `O(n)` dù có vòng `while` lồng?
4. Vì sao vét cạn rất chậm với mảng giảm dần?
5. Bài số ngày chờ khác bài phần tử lớn hơn kế tiếp ở điểm nào?
6. Giải thích ba bước của deque đơn điệu trong bài lớn nhất cửa sổ trượt.
7. Vì sao không dùng được cách "trừ phần tử cũ" như với tổng?
