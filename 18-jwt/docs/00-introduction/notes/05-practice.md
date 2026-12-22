# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Phần này chưa viết code Spring. Bạn dùng ứng dụng của phần 01 và một vài công cụ nhỏ để quan sát token.

```text
18-jwt/
├── src/main/java/com/backend/jwt/      code của phần 01 đến 03
└── tools/
    ├── jwt-decode.js                   giải mã header và payload
    └── calls.sh                        các lệnh curl của ghi chú 4
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `jwt-decode.js` | Ghi chú 2 | Tách ba phần, giải mã Base64URL, in độ dài chữ ký |
| `calls.sh` | Ghi chú 4 | Lấy token, gọi API có và không có token, đọc `WWW-Authenticate` |

`jwt-decode.js` chỉ cần Node.js:

```javascript
const [h, p, sig] = process.argv[2].split(".");
const dec = (s) => JSON.parse(Buffer.from(s, "base64url").toString());
console.log(JSON.stringify(dec(h)));
console.log(JSON.stringify(dec(p)));
console.log("sig bytes", Buffer.from(sig, "base64url").length);
```

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `SyntaxError: Unexpected token` khi giải mã | Biến chứa cả JSON response, không phải riêng token | Lấy trường `access_token` trước |
| `401` dù vừa lấy token | Thiếu chữ `Bearer ` hoặc thiếu dấu cách | `Authorization: Bearer <token>` |
| `405` khi lấy token | Gọi `GET` | Dùng `POST` |
| `401` sau 5 phút | Token hết hạn | Lấy token mới hoặc dùng refresh token, phần 03 |
| Giải mã ra ký tự lạ | Dùng Base64 thường thay vì Base64URL | `Buffer.from(s, "base64url")` |

---

## 5.4 Cách chạy

```powershell
.\mvnw.cmd spring-boot:run
```

Ở cửa sổ khác:

```bash
T=$(curl -s -u alice:matkhau1 -X POST localhost:8080/auth/token | node -e 'let s="";process.stdin.on("data",d=>s+=d).on("end",()=>console.log(JSON.parse(s).access_token))')
node tools/jwt-decode.js "$T"
curl -i -H "Authorization: Bearer $T" localhost:8080/api/me
```

Kết quả thật của lệnh giải mã:

```text
{"alg":"HS256"}
{"sub":"alice","scope":"read","roles":[],"iss":"http://localhost:8080","exp":1797931145,"iat":1797930845,"jti":"11093b9a-..."}
sig bytes 32
```

---

## 5.5 Bài tập

1. **Giải mã:** lấy token của `alice` và `admin`, giải mã payload. Ghi lại claim nào khác nhau.
2. **Thời gian:** đổi `exp` và `iat` sang ngày giờ dễ đọc. Token sống bao lâu?
3. **Sửa một ký tự:** đổi một ký tự trong payload, gửi lên `/api/me`. Ghi lại thông báo trong `WWW-Authenticate`.
4. **Không có token:** gọi `/api/me` không header, với Basic, với token rác. So sánh ba response.
5. **Thiếu quyền:** dùng token của `alice` gọi `POST /api/write`. Giải thích `insufficient_scope`.
6. **So sánh độ dài:** chạy ứng dụng với HS256 và RS256 ở phần 01, so sánh độ dài token và chữ ký.
7. **JWKS:** mở `/.well-known/jwks.json` khi chạy RS256. Chỉ ra phần nào là khóa công khai, có phần nào bí mật không.
8. **Session hay JWT:** với ba hệ thống sau, chọn session hay JWT và giải thích: blog cá nhân một máy chủ, ứng dụng di động gọi năm service, trang quản trị ngân hàng cần khóa tài khoản ngay.
9. **Claim:** thiết kế payload cho một API bán hàng. Claim nào nên có, claim nào không, vì sao.
10. **Tìm lỗi:** thiết kế dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```text
1. Đăng nhập:   POST https://api.shop.example/auth/token?username=alice&password=matkhau1
2. Header:      {"alg":"none"}
3. Payload:     {"sub":"alice","scope":"read","password":"matkhau1",
                 "iat":1797930845,"exp":1800522845}
4. Gọi API:     GET https://api.shop.example/api/orders?access_token=eyJ...
```

Gợi ý: mật khẩu nằm ở đâu, thuật toán, nội dung payload, thời gian sống, cách gửi token.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- JWT gồm những phần nào và ai cũng đọc được phần nào.
- HS256 và RS256 khác nhau thế nào và chọn khi nào.
- Luồng lấy token và gọi API bằng header `Authorization: Bearer`.
- Ý nghĩa các response 401 và 403 của resource server.
