# 1. Thời gian sống của token

## Mục lục

1. [Mâu thuẫn của thời gian sống](#11-mâu-thuẫn-của-thời-gian-sống)
2. [Đăng xuất mà token vẫn chạy](#12-đăng-xuất-mà-token-vẫn-chạy)
3. [Hai loại token](#13-hai-loại-token)
4. [Chọn thời gian sống](#14-chọn-thời-gian-sống)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Mâu thuẫn của thời gian sống

| Access token sống | Ưu | Nhược |
|---|---|---|
| Lâu, ví dụ 30 ngày | Người dùng ít phải đăng nhập lại | Lộ token là lộ tài khoản 30 ngày, bỏ quyền không có hiệu lực |
| Ngắn, ví dụ 5 phút | Lộ token chỉ nguy hiểm 5 phút | Phải đăng nhập lại mỗi 5 phút |

Không chọn được một giá trị thỏa cả hai. Cách giải là tách thành hai token với hai nhiệm vụ.

---

## 1.2 Đăng xuất mà token vẫn chạy

Kịch bản thật: đăng nhập `admin`, gọi `POST /auth/logout` để thu hồi refresh token, rồi dùng access token cũ.

```text
POST /auth/logout {"refresh_token":"..."}   -> {"revoked":true,"stored":0}
POST /auth/refresh cùng refresh token        -> {"error":"invalid_grant","detail":"unknown"}
GET  /api/me với access token cũ             -> 200
```

Refresh token đã chết, nhưng access token vẫn được chấp nhận. Resource server không hỏi ai: nó chỉ kiểm tra chữ ký và hạn. Access token sống tới đúng `exp`, cộng thêm 60 giây độ lệch như phần 02 ghi chú 3.

Đây là lý do access token phải ngắn: đăng xuất thật sự chỉ có hiệu lực sau tối đa `ttl` cộng 60 giây.

---

## 1.3 Hai loại token

| | Access token | Refresh token |
|---|---|---|
| Dạng | JWT có chữ ký | Chuỗi ngẫu nhiên, không có nghĩa |
| Sống | 5 đến 15 phút | Vài ngày tới vài tuần |
| Gửi tới | Mọi API, mọi request | Chỉ `/auth/refresh` |
| Kiểm tra bằng | Khóa, không cần cơ sở dữ liệu | Tra trong kho lưu trữ |
| Thu hồi | Khó, phải chờ hết hạn | Xóa khỏi kho là xong |

Refresh token có trạng thái **có chủ đích**. Nó chỉ được dùng vài phút một lần nên tra kho lưu trữ không tốn kém, còn access token dùng ở mọi request vẫn không trạng thái.

Phần 03 tự làm refresh token cho ứng dụng của module. Khi dùng máy chủ xác thực OAuth2 ở module 19, máy chủ đó cấp và quản lý refresh token thay bạn.

---

## 1.4 Chọn thời gian sống

| Loại ứng dụng | Access | Refresh |
|---|---|---|
| Ngân hàng, quản trị | 5 phút | Vài giờ, đòi đăng nhập lại mỗi ngày |
| Ứng dụng thông thường | 15 phút | 7 đến 30 ngày |
| Ứng dụng di động ít nhạy cảm | 15 đến 60 phút | 30 đến 90 ngày |

Ví dụ của module: access 300 giây, refresh 86400 giây, cấu hình bằng `app.jwt.ttl` và `app.jwt.refresh-ttl`.

---

## 1.5 Câu hỏi ôn tập

1. Vì sao không chọn được một thời gian sống phù hợp cho mọi nhu cầu?
2. Sau khi đăng xuất, access token cũ còn dùng được bao lâu?
3. Access token và refresh token khác nhau ở những điểm nào?
4. Vì sao refresh token có trạng thái không làm mất ưu điểm của JWT?
5. Chọn thời gian sống cho một trang quản trị nội bộ.
