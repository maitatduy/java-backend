# 1. Từ đệ quy tới quy hoạch động

## Mục lục

1. [Quy hoạch động là gì](#11-quy-hoạch-động-là-gì)
2. [Hai điều kiện](#12-hai-điều-kiện)
3. [Ghi nhớ từ trên xuống](#13-ghi-nhớ-từ-trên-xuống)
4. [Lập bảng từ dưới lên](#14-lập-bảng-từ-dưới-lên)
5. [Tiết kiệm bộ nhớ](#15-tiết-kiệm-bộ-nhớ)
6. [Đếm đường đi trên lưới](#16-đếm-đường-đi-trên-lưới)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Quy hoạch động là gì

Quy hoạch động, viết tắt DP, giải bài toán lớn bằng cách giải các bài con, **lưu lại** kết quả, và không bao giờ giải một bài con hai lần.

Phần 05 đã thấy: `fib(40)` đệ quy thường gọi hơn 331 triệu lần, có ghi nhớ chỉ 79 lần. Quy hoạch động chính là biến ý tưởng ghi nhớ đó thành một phương pháp có hệ thống.

---

## 1.2 Hai điều kiện

| Điều kiện | Nghĩa | Thiếu thì |
|---|---|---|
| Bài con trùng nhau | Cùng một bài con xuất hiện nhiều lần | Ghi nhớ không giúp gì, như tháp Hà Nội hay sắp xếp trộn |
| Cấu trúc con tối ưu | Đáp án tối ưu của bài lớn ghép từ đáp án tối ưu của bài con | Không có công thức truy hồi đúng |

Chia để trị cũng chia thành bài con, nhưng các bài con **không trùng nhau**. Quy hoạch động dành cho trường hợp chúng trùng.

---

## 1.3 Ghi nhớ từ trên xuống

Viết đệ quy như bình thường, thêm một bảng lưu kết quả:

```java
long fibMemo(int n, long[] memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}
```

| Ưu điểm | Nhược điểm |
|---|---|
| Viết thẳng từ công thức đệ quy | Tốn stack, có thể tràn với `n` lớn |
| Chỉ tính các bài con thật sự cần | Chi phí lời gọi hàm |

---

## 1.4 Lập bảng từ dưới lên

Tính bài con nhỏ trước, điền bảng theo thứ tự sao cho khi cần `dp[i]` thì mọi giá trị nó phụ thuộc đã có:

```java
long[] dp = new long[n + 1];
dp[1] = 1;
for (int i = 2; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
```

Kết quả thật:

```text
fib(50) tab=12586269025 O(1)=12586269025, fib(92)=7540113804746346429, fib(93)=-6246583658587674878 (overflow)
```

Không đệ quy nên không tràn stack. Chú ý giá trị DP thường tăng rất nhanh: `fib(93)` vượt `Long.MAX_VALUE` và thành số âm, không có lỗi nào báo. Bài đếm số cách thường yêu cầu lấy modulo, ví dụ `1_000_000_007`, hoặc dùng `BigInteger`.

---

## 1.5 Tiết kiệm bộ nhớ

`dp[i]` chỉ cần hai giá trị trước, nên không cần cả mảng:

```java
long a = 0, b = 1;
for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }
return a;
```

Từ `O(n)` bộ nhớ xuống `O(1)`. Quy tắc chung: nếu hàng `i` chỉ phụ thuộc vài hàng trước, chỉ giữ vài hàng đó. Ghi chú 3 áp dụng cho bảng hai chiều.

Nhưng tối ưu bộ nhớ thì **mất bảng**, không khôi phục được lời giải cụ thể như "chọn những đồng xu nào". Chỉ tối ưu khi chỉ cần con số cuối cùng.

---

## 1.6 Đếm đường đi trên lưới

Đi từ góc trên trái tới góc dưới phải, chỉ sang phải hoặc xuống. Số cách tới một ô bằng số cách tới ô bên trên cộng ô bên trái:

```java
dp[i][j] = (i == 0 || j == 0) ? 1 : dp[i - 1][j] + dp[i][j - 1];
```

Kết quả thật với lưới 16 x 16:

```text
grid 16x16 paths recursive=155117520 calls=310235039, table=155117520 cells=256
```

Đệ quy thường gọi hơn 310 triệu lần, bảng chỉ điền 256 ô. Số trạng thái khác nhau mới là thứ quyết định độ phức tạp: `O(r * c)`.

---

## 1.7 Câu hỏi ôn tập

1. Quy hoạch động là gì? Liên hệ thế nào với ghi nhớ ở phần 05?
2. Nêu hai điều kiện để dùng quy hoạch động. Vì sao sắp xếp trộn không phải quy hoạch động?
3. So sánh ghi nhớ từ trên xuống và lập bảng từ dưới lên.
4. Vì sao `fib(93)` âm? Xử lý thế nào?
5. Khi nào giảm được bộ nhớ? Mất gì khi giảm?
6. Với lưới 16 x 16, bảng điền bao nhiêu ô, đệ quy thường gọi bao nhiêu lần?
