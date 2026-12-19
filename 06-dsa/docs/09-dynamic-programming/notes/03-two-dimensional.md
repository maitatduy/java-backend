# 3. Quy hoạch động hai chiều

## Mục lục

1. [Bài cái túi](#31-bài-cái-túi)
2. [Vét cạn so với bảng](#32-vét-cạn-so-với-bảng)
3. [Giảm bảng xuống một chiều](#33-giảm-bảng-xuống-một-chiều)
4. [Dãy con chung dài nhất](#34-dãy-con-chung-dài-nhất)
5. [Khoảng cách chỉnh sửa](#35-khoảng-cách-chỉnh-sửa)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Bài cái túi

Có các món đồ, món `i` nặng `w[i]`, giá trị `v[i]`. Túi chứa tối đa `W`. Mỗi món lấy hoặc không. Tổng giá trị lớn nhất?

```text
dp[i][c] = giá trị lớn nhất khi chỉ xét i món đầu, sức chứa c
dp[i][c] = max( dp[i-1][c],                          // không lấy món i
                dp[i-1][c - w[i]] + v[i] )            // lấy món i, nếu w[i] <= c
```

Hai chiều vì trạng thái cần **hai** thông tin: đã xét tới món nào, còn bao nhiêu chỗ. Khôi phục: đi ngược từ `dp[n][W]`, ô nào khác ô ngay trên nghĩa là món đó được lấy.

Kết quả thật:

```text
knapsack W=7 w=[1,3,4,5] v=[1,4,5,7]: best 9 items [1, 2], 1D 9, 1D wrong direction 9
```

Lấy món 1 nặng 3 và món 2 nặng 4: tổng nặng 7, giá trị 9. `O(n * W)`.

---

## 3.2 Vét cạn so với bảng

30 món ngẫu nhiên, sức chứa 300. Vét cạn thử lấy hoặc không từng món, như quay lui ở phần 05. Kết quả thật:

```text
n=30 cap=300: brute 1022 calls=335942931 1686 ms, DP 1022 cells=9331 591 us
```

Cùng đáp án, vét cạn hơn 335 triệu lời gọi, bảng chỉ 9 331 ô. Mỗi món thêm vào làm vét cạn có thể gấp đôi, bảng chỉ thêm một hàng.

Lưu ý: `O(n * W)` phụ thuộc **giá trị** của `W`. Sức chứa một tỉ thì bảng không khả thi.

---

## 3.3 Giảm bảng xuống một chiều

Hàng `i` chỉ phụ thuộc hàng `i - 1`, nên dùng một mảng. Nhưng phải duyệt `c` **từ lớn về nhỏ**:

```java
for (int i = 0; i < w.length; i++)
    for (int c = W; c >= w[i]; c--)
        dp[c] = Math.max(dp[c], dp[c - w[i]] + v[i]);
```

Duyệt từ nhỏ lên thì `dp[c - w[i]]` đã là giá trị **của hàng hiện tại**, tức món `i` có thể bị lấy lần nữa. Ví dụ ở mục 3.1 tình cờ vẫn ra 9. Ví dụ khác, kết quả thật:

```text
w=[3,4] v=[5,6] W=6: c from W down -> 6, c from w[i] up -> 10 (item 3 used twice)
```

Đáp án đúng là 6. Duyệt từ nhỏ lên cho 10 vì lấy món nặng 3 hai lần. Duyệt từ nhỏ lên chính là bài cái túi **không giới hạn số lượng**, giống bài đổi tiền ở ghi chú 2.

---

## 3.4 Dãy con chung dài nhất

Dãy con chung dài nhất, viết tắt LCS, của hai chuỗi:

```text
dp[i][j] = LCS của i ký tự đầu của a và j ký tự đầu của b
a[i-1] == b[j-1]:  dp[i][j] = dp[i-1][j-1] + 1
khác nhau:         dp[i][j] = max(dp[i-1][j], dp[i][j-1])
```

Kết quả thật, kèm khôi phục chuỗi bằng cách đi ngược bảng:

```text
LCS(ABCBDAB, BDCABA)=BCBA length 4
```

Công cụ `diff` và hiển thị thay đổi trong pull request dựa trên ý tưởng dãy con chung: các dòng thuộc dãy con chung là không đổi, phần còn lại là thêm hoặc xóa.

---

## 3.5 Khoảng cách chỉnh sửa

Số thao tác ít nhất, gồm thêm, xóa, thay một ký tự, để biến `a` thành `b`:

```text
dp[i][0] = i,  dp[0][j] = j
a[i-1] == b[j-1]:  dp[i][j] = dp[i-1][j-1]
khác nhau:         dp[i][j] = 1 + min(dp[i-1][j-1],   // thay
                                      dp[i-1][j],     // xóa
                                      dp[i][j-1])     // thêm
```

Bảng thật cho `cat` thành `cut`:

```text
      c  u  t
   0  1  2  3
c  1  0  1  2
a  2  1  1  2
t  3  2  2  1
```

Kết quả thật:

```text
edit(kitten, sitting)=3
did you mean: jvaa -> java (distance 2)
did you mean: sprng -> spring (distance 1)
did you mean: mavne -> maven (distance 2)
```

Đây là gợi ý "có phải bạn muốn tìm" khi gõ sai, kiểm tra chính tả, so khớp tên gần đúng khi gộp dữ liệu khách hàng. `O(m * n)` mỗi cặp chuỗi, nên với danh sách lớn cần lọc bớt ứng viên trước, ví dụ theo độ dài hoặc tiền tố.

---

## 3.6 Câu hỏi ôn tập

1. Vì sao bài cái túi cần bảng hai chiều? Viết công thức truy hồi.
2. Khôi phục các món được chọn thế nào?
3. Vì sao `O(n * W)` không khả thi với `W` một tỉ?
4. Khi giảm bài cái túi xuống một chiều, vì sao phải duyệt sức chứa từ lớn về nhỏ? Cho ví dụ sai.
5. Viết công thức của dãy con chung dài nhất. Nó dùng ở đâu?
6. Ba thao tác của khoảng cách chỉnh sửa ứng với ba ô nào trong bảng?
7. Nêu một ứng dụng backend của khoảng cách chỉnh sửa.
