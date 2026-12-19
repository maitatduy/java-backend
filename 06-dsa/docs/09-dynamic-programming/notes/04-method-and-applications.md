# 4. Phương pháp và ứng dụng

## Mục lục

1. [Năm bước thiết kế](#41-năm-bước-thiết-kế)
2. [Áp dụng cho bài đổi tiền](#42-áp-dụng-cho-bài-đổi-tiền)
3. [Nhận diện bài quy hoạch động](#43-nhận-diện-bài-quy-hoạch-động)
4. [Tính độ phức tạp](#44-tính-độ-phức-tạp)
5. [Các dạng thường gặp](#45-các-dạng-thường-gặp)
6. [Quy hoạch động trong backend](#46-quy-hoạch-động-trong-backend)
7. [Tổng kết module DSA](#47-tổng-kết-module-dsa)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Năm bước thiết kế

| Bước | Câu hỏi |
|---|---|
| 1. Trạng thái | `dp[...]` nghĩa là gì, bằng lời, thật chính xác? |
| 2. Công thức chuyển | `dp[...]` tính từ các trạng thái nhỏ hơn thế nào? Thường bằng cách xét **lựa chọn cuối cùng** |
| 3. Giá trị ban đầu | Trạng thái nhỏ nhất bằng bao nhiêu? Trạng thái không hợp lệ đánh dấu thế nào? |
| 4. Thứ tự tính | Điền bảng theo thứ tự nào để mọi giá trị cần dùng đã có? |
| 5. Đáp án | Đáp án nằm ở ô nào: ô cuối, hay lớn nhất của cả bảng? |

Bước 1 là khó nhất. Viết trạng thái thành câu đầy đủ, như "`dp[i]` là độ dài dãy con tăng dài nhất **kết thúc tại** `i`", tránh được phần lớn lỗi.

---

## 4.2 Áp dụng cho bài đổi tiền

| Bước | Bài đổi tiền ít xu nhất |
|---|---|
| Trạng thái | `dp[a]` là số xu ít nhất để đổi đúng số tiền `a` |
| Công thức | Đồng xu cuối là `c`: `dp[a] = min(dp[a - c] + 1)` |
| Ban đầu | `dp[0] = 0`, còn lại là "không thể" |
| Thứ tự | `a` tăng dần |
| Đáp án | `dp[amount]`, vẫn "không thể" thì trả `-1` |

Kết quả thật ở ghi chú 2: `dp table [0, 1, 2, 1, 1, 2, 2]` với mệnh giá `[1, 3, 4]`.

---

## 4.3 Nhận diện bài quy hoạch động

| Dấu hiệu trong đề | Ví dụ |
|---|---|
| Lớn nhất, nhỏ nhất, dài nhất, ít nhất | Ít xu nhất, giá trị lớn nhất |
| Đếm số cách | Số cách leo cầu thang, số đường đi |
| Có làm được không | Chia mảng thành hai phần tổng bằng nhau |
| Mỗi bước có vài lựa chọn, và lựa chọn ảnh hưởng tới bước sau | Lấy hay không lấy món đồ |
| Vét cạn hoặc quay lui ra đúng nhưng quá chậm | Bài cái túi `n = 30` |

Nếu đề yêu cầu **liệt kê mọi** lời giải, đó thường là quay lui, không phải quy hoạch động: số lời giải có thể là hàm mũ.

---

## 4.4 Tính độ phức tạp

```text
thời gian = số trạng thái  x  số lựa chọn cho mỗi trạng thái
bộ nhớ    = số trạng thái, hoặc ít hơn nếu chỉ giữ vài hàng
```

| Bài | Trạng thái | Lựa chọn | Thời gian |
|---|---|---|---|
| Leo cầu thang | `n` | 2 | `O(n)` |
| Đổi tiền | `amount` | số mệnh giá `k` | `O(amount * k)` |
| Dãy con tăng dài nhất | `n` | `n` | `O(n^2)` |
| Cái túi | `n * W` | 2 | `O(n * W)` |
| Dãy con chung, khoảng cách chỉnh sửa | `m * n` | tối đa 3 | `O(m * n)` |

---

## 4.5 Các dạng thường gặp

| Dạng | Trạng thái điển hình | Ví dụ |
|---|---|---|
| Tuyến tính | `dp[i]`: xét tới phần tử `i` | Cầu thang, cướp nhà không liền kề |
| Kết thúc tại | `dp[i]`: đáp án kết thúc tại `i` | Dãy con tăng, mảng con tổng lớn nhất |
| Tổng mục tiêu | `dp[s]`: đạt tổng `s` | Đổi tiền, chia tập |
| Hai chuỗi | `dp[i][j]`: tiền tố `i` của `a`, tiền tố `j` của `b` | Dãy con chung, khoảng cách chỉnh sửa |
| Lưới | `dp[i][j]`: tới ô `i j` | Số đường đi, đường đi tổng nhỏ nhất |
| Đoạn | `dp[l][r]`: xét đoạn từ `l` tới `r` | Chuỗi đối xứng dài nhất |

---

## 4.6 Quy hoạch động trong backend

Ít khi bạn viết quy hoạch động mỗi ngày, nhưng nó nằm bên trong nhiều thứ quen thuộc:

| Ở đâu | Bài toán bên trong |
|---|---|
| Hiển thị thay đổi giữa hai phiên bản, `diff` | Dãy con chung, khoảng cách chỉnh sửa |
| Gợi ý khi gõ sai, so khớp tên gần đúng | Khoảng cách chỉnh sửa |
| Chọn gói khuyến mãi, combo tối ưu trong ngân sách | Bài cái túi |
| Chia nhỏ số tiền thanh toán, đổi điểm thưởng | Đổi tiền |
| Bộ tối ưu truy vấn của cơ sở dữ liệu chọn thứ tự join | Quy hoạch động trên tập các bảng |
| Ghi nhớ kết quả tốn kém, cache | Cùng tinh thần: không tính lại một việc hai lần |

---

## 4.7 Tổng kết module DSA

| Phần | Ý chính mang theo |
|---|---|
| 00 | Big-O, đo thật, khởi động JIT |
| 01 | Mảng liên tiếp nhanh, hai con trỏ, cửa sổ trượt, `StringBuilder` |
| 02 | Danh sách liên kết: đừng `get(i)` trong vòng lặp |
| 03 | `ArrayDeque` cho stack và queue, stack đơn điệu |
| 04 | `equals` đi với `hashCode`, khóa bất biến |
| 05 | Đệ quy, call stack, quay lui, cắt nhánh |
| 06 | Comparator đúng, tìm kiếm nhị phân và các lỗi lệch một |
| 07 | BST suy biến, `TreeMap`, heap cho `k` phần tử |
| 08 | BFS, DFS, sắp xếp tô pô, Dijkstra |
| 09 | Bài con trùng nhau thì lưu lại |

Câu hỏi nên tự hỏi trước mỗi đoạn code: dữ liệu lớn cỡ nào, thao tác nào lặp nhiều nhất, cấu trúc nào làm thao tác đó rẻ nhất?

---

## 4.8 Câu hỏi ôn tập

1. Nêu năm bước thiết kế lời giải quy hoạch động.
2. Áp dụng năm bước cho bài leo cầu thang.
3. Kể bốn dấu hiệu nhận diện bài quy hoạch động.
4. Khi nào bài "tìm mọi lời giải" không nên dùng quy hoạch động?
5. Công thức tính độ phức tạp của lời giải quy hoạch động là gì? Áp dụng cho bài cái túi.
6. Kể ba nơi trong backend có quy hoạch động bên trong.
