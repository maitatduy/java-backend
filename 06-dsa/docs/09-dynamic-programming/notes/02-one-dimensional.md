# 2. Quy hoạch động một chiều

## Mục lục

1. [Leo cầu thang](#21-leo-cầu-thang)
2. [Đổi tiền ít xu nhất](#22-đổi-tiền-ít-xu-nhất)
3. [Tham lam sai ở đâu](#23-tham-lam-sai-ở-đâu)
4. [Khôi phục lời giải và trường hợp không thể](#24-khôi-phục-lời-giải-và-trường-hợp-không-thể)
5. [Đếm số cách: tổ hợp và hoán vị](#25-đếm-số-cách-tổ-hợp-và-hoán-vị)
6. [Dãy con tăng dài nhất](#26-dãy-con-tăng-dài-nhất)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Leo cầu thang

Mỗi bước leo 1 hoặc 2 bậc. Có bao nhiêu cách leo `n` bậc? Bước cuối là 1 bậc hoặc 2 bậc, nên:

```text
ways(n) = ways(n - 1) + ways(n - 2),   ways(0) = ways(1) = 1
```

Kết quả thật:

```text
stairs 1 or 2 steps: n=4 -> 5, n=10 -> 89, n=45 -> 1836311903
```

Chính là dãy Fibonacci dịch một vị trí. Nhiều bài DP "mới" thực ra là bài cũ đội lốt: tìm công thức truy hồi rồi nhận ra nó.

---

## 2.2 Đổi tiền ít xu nhất

Có các mệnh giá `coins`, cần đổi số tiền `amount` bằng ít đồng xu nhất, mỗi mệnh giá dùng không giới hạn.

```text
dp[a] = số xu ít nhất để đổi a
dp[0] = 0
dp[a] = min over c in coins, c <= a: dp[a - c] + 1
```

```java
int[] dp = new int[amount + 1];
Arrays.fill(dp, Integer.MAX_VALUE); dp[0] = 0;
for (int a = 1; a <= amount; a++)
    for (int c : coins)
        if (c <= a && dp[a - c] != Integer.MAX_VALUE && dp[a - c] + 1 < dp[a]) {
            dp[a] = dp[a - c] + 1;
            lastCoin[a] = c;
        }
```

Kết quả thật với mệnh giá `[1, 3, 4]` và số tiền 6:

```text
coins [1,3,4] amount 6: greedy 3 coins, DP 2 coins [3, 3], dp table [0, 1, 2, 1, 1, 2, 2]
```

`O(amount * số mệnh giá)`.

---

## 2.3 Tham lam sai ở đâu

Tham lam: luôn lấy đồng lớn nhất còn lấy được. Với 6: lấy 4, còn 2, lấy 1 và 1, tổng 3 xu. Đáp án đúng là 3 cộng 3, chỉ 2 xu.

So sánh tham lam với quy hoạch động cho mọi số tiền từ 1 đến 1000, kết quả thật:

```text
[1, 2, 5, 10, 20, 50]: amounts 1..1000 where greedy is not optimal: 0
[1, 3, 4]: amounts 1..1000 where greedy is not optimal: 249, first 6
```

Tham lam đúng với hệ mệnh giá như tiền thật, nhưng **không đúng tổng quát**: với `[1, 3, 4]` có 249 số tiền tham lam cho kết quả sai. Quy hoạch động xét mọi khả năng một cách có hệ thống, nên luôn đúng.

Quy tắc: muốn dùng tham lam thì phải chứng minh được nó đúng. Không chứng minh được thì thử một phản ví dụ nhỏ như trên, hoặc dùng quy hoạch động.

---

## 2.4 Khôi phục lời giải và trường hợp không thể

- **Khôi phục**: lưu `lastCoin[a]` là đồng xu cuối cùng đã dùng, rồi đi ngược `a -= lastCoin[a]`. Kết quả `[3, 3]` ở trên có được nhờ vậy.
- **Không thể**: giữ `Integer.MAX_VALUE` làm giá trị "chưa đổi được" và kiểm tra trước khi cộng 1, nếu không `MAX_VALUE + 1` tràn thành số âm và thành "tốt nhất".

Kết quả thật với mệnh giá `[2, 5]`:

```text
coins [2,5] amount 3: DP impossible, amount 11: 4
```

---

## 2.5 Đếm số cách: tổ hợp và hoán vị

Có bao nhiêu cách đổi 5 từ `[1, 2, 5]`? Thứ tự hai vòng lặp quyết định đếm cái gì:

```java
for (int c : coins)                      // vòng ngoài: mệnh giá
    for (int a = c; a <= amount; a++) dp[a] += dp[a - c];

for (int a = 1; a <= amount; a++)        // vòng ngoài: số tiền
    for (int c : coins) if (c <= a) dp[a] += dp[a - c];
```

Kết quả thật:

```text
ways to make 5 from [1,2,5]: combinations 4, loop order swapped (counts permutations) 9
```

| Vòng ngoài | Đếm | Với 5 |
|---|---|---|
| Mệnh giá | Tổ hợp: `1+2+2` và `2+1+2` là một | 4 cách |
| Số tiền | Hoán vị: `1+2+2` và `2+1+2` là hai | 9 cách |

Lỗi này không gây exception, chỉ cho số sai. Đọc kỹ đề: thứ tự có quan trọng không.

---

## 2.6 Dãy con tăng dài nhất

Dãy con giữ thứ tự nhưng không cần liên tiếp. `dp[i]` là độ dài dãy con tăng dài nhất **kết thúc tại** `i`:

```java
for (int i = 0; i < a.length; i++) {
    dp[i] = 1;
    for (int j = 0; j < i; j++) if (a[j] < a[i]) dp[i] = Math.max(dp[i], dp[j] + 1);
}
```

Cách `O(n log n)`: giữ mảng `tails`, `tails[k]` là phần tử cuối nhỏ nhất của các dãy tăng độ dài `k + 1`. Mỗi phần tử mới tìm chỗ bằng tìm kiếm nhị phân của phần 06.

Kết quả thật:

```text
LIS [10,9,2,5,3,7,101,18] n^2=4 nlogn=4
LIS n=50000: O(n^2) 438 in 5871 ms, O(n log n) 438 in 12 ms
```

Định nghĩa trạng thái là "kết thúc tại `i`" chứ không phải "trong `i` phần tử đầu" là mẹo quan trọng: nó cho biết phần tử cuối để so sánh với phần tử tiếp theo.

---

## 2.7 Câu hỏi ôn tập

1. Viết công thức truy hồi của bài leo cầu thang. Vì sao nó là Fibonacci?
2. Viết trạng thái, giá trị ban đầu, công thức của bài đổi tiền ít xu nhất.
3. Cho phản ví dụ chứng tỏ tham lam sai với bài đổi tiền.
4. Khôi phục các đồng xu đã dùng thế nào? Xử lý số tiền không đổi được thế nào?
5. Đổi thứ tự hai vòng lặp trong bài đếm số cách thì đếm cái gì?
6. Trạng thái của bài dãy con tăng dài nhất là gì? Vì sao chọn "kết thúc tại `i`"?
