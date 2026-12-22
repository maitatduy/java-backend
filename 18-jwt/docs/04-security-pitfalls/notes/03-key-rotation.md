# 3. Xoay khóa và JWKS

## Mục lục

1. [Vì sao phải xoay khóa](#31-vì-sao-phải-xoay-khóa)
2. [Decoder tải JWKS khi nào](#32-decoder-tải-jwks-khi-nào)
3. [Thí nghiệm xoay khóa](#33-thí-nghiệm-xoay-khóa)
4. [Bộ nhớ đệm giữ khóa đã gỡ](#34-bộ-nhớ-đệm-giữ-khóa-đã-gỡ)
5. [Quy trình xoay khóa an toàn](#35-quy-trình-xoay-khóa-an-toàn)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao phải xoay khóa

- Khóa dùng càng lâu, càng nhiều cơ hội bị lộ mà không biết.
- Nhân viên có quyền truy cập khóa nghỉ việc.
- Khi khóa bị lộ, quy trình xoay khóa đã quen tay giúp xử lý nhanh.

Với RS256 và JWKS, xoay khóa không cần mọi người đăng nhập lại, nếu làm đúng thứ tự.

---

## 3.2 Decoder tải JWKS khi nào

Ví dụ của module: ứng dụng chạy profile `rs`, decoder đọc JWKS từ chính nó, mỗi lần JWKS được tải thì in một dòng log. Kết quả thật:

| Thời điểm | Số lần tải JWKS |
|---|---|
| Sau khởi động, chưa có request nào mang token | 0 |
| Request đầu tiên có token `kid` `k1` | 1 |
| Request thứ hai cùng `kid` | Vẫn 1 |

Decoder tải JWKS **lười**, ở request đầu tiên, rồi giữ trong bộ nhớ đệm. Theo tài liệu, bộ nhớ đệm mặc định giữ 5 phút.

Hệ quả: máy chủ cấp token tạm thời không truy cập được thì resource server vẫn chạy với khóa đã đệm. Nhưng nếu request đầu tiên đến lúc máy chủ cấp token đang tắt, request đó thất bại.

---

## 3.3 Thí nghiệm xoay khóa

Ứng dụng có hai khóa `k1` và `k2`. Một endpoint chỉ dùng khi học, `POST /dev/keys`, đổi khóa đang ký và danh sách khóa công bố.

| Bước | Ký bằng | JWKS công bố | Token | Kết quả thật |
|---|---|---|---|---|
| 1 | `k1` | `k1` | T1 có `kid` `k1` | 200 |
| 2 | `k2` | `k1` | T2 có `kid` `k2` | 401, `no matching key(s) found`, JWKS được tải lại |
| 3 | `k2` | `k1`, `k2` | T2 | 200, JWKS được tải lại |
| 3 | `k2` | `k1`, `k2` | T1 | 200, không tải lại |

Bước 2: gặp `kid` lạ, decoder **tự tải lại** JWKS ngay, không chờ hết bộ nhớ đệm. Vẫn không thấy `k2` nên từ chối.

Bước 3: `k2` đã được công bố, `kid` lạ lại kích hoạt tải lại, lần này tìm thấy. Token cũ ký bằng `k1` vẫn hợp lệ vì `k1` còn trong JWKS.

Bài học từ bước 2: **công bố khóa mới trước, rồi mới ký bằng nó**.

---

## 3.4 Bộ nhớ đệm giữ khóa đã gỡ

Bước 4: gỡ `k1` khỏi JWKS, chỉ còn `k2`. Kết quả thật:

| Token | Kết quả | Số lần tải JWKS |
|---|---|---|
| T1, `kid` `k1` | **200** | Không đổi |
| T2, `kid` `k2` | 200 | Không đổi |

T1 vẫn được chấp nhận dù `k1` đã bị gỡ: decoder thấy `k1` trong bộ nhớ đệm nên không tải lại. Cơ chế tải lại chỉ chạy khi gặp `kid` **lạ**, không chạy khi khóa **bị gỡ**.

Hệ quả khi khóa bị lộ: gỡ khỏi JWKS **chưa đủ** để chặn ngay. Token giả ký bằng khóa đã lộ còn được chấp nhận tới khi bộ nhớ đệm hết hạn, theo tài liệu là 5 phút, hoặc tới khi khởi động lại resource server.

---

## 3.5 Quy trình xoay khóa an toàn

Xoay khóa định kỳ:

| Bước | Việc | Chờ |
|---|---|---|
| 1 | Thêm `k2` vào JWKS, vẫn ký bằng `k1` | Lâu hơn thời gian đệm JWKS |
| 2 | Chuyển sang ký bằng `k2` | Lâu hơn thời gian sống của access token |
| 3 | Gỡ `k1` khỏi JWKS | |

Xoay khẩn cấp khi lộ khóa: gỡ ngay khóa bị lộ, ký bằng khóa mới, **khởi động lại** hoặc làm mới bộ nhớ đệm của mọi resource server, thu hồi refresh token.

Với HS256 không có `kid` và JWKS: đổi khóa là mọi token cũ bị từ chối cùng lúc. Theo tài liệu, có thể tự cài nhiều khóa HS256 với `kid` bằng `JWKSource`, nhưng khi cần đến mức đó thì nên chuyển sang RS256.

---

## 3.6 Câu hỏi ôn tập

1. Decoder tải JWKS lần đầu khi nào?
2. Gặp `kid` lạ thì decoder làm gì?
3. Vì sao phải công bố khóa mới trước khi ký bằng nó?
4. Vì sao gỡ khóa bị lộ khỏi JWKS chưa chặn được token giả ngay?
5. Liệt kê ba bước xoay khóa định kỳ và thời gian chờ giữa các bước.
