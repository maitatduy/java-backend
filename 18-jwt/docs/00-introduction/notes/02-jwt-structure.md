# 2. Cấu trúc JWT

## Mục lục

1. [Ba phần cách nhau bởi dấu chấm](#21-ba-phần-cách-nhau-bởi-dấu-chấm)
2. [Giải mã một token thật](#22-giải-mã-một-token-thật)
3. [Base64URL không phải mã hóa](#23-base64url-không-phải-mã-hóa)
4. [Các claim chuẩn](#24-các-claim-chuẩn)
5. [Claim tự đặt](#25-claim-tự-đặt)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Ba phần cách nhau bởi dấu chấm

```text
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbGljZSIsInNjb3BlIjoicmVhZCIs....Xk3v9...
└──── header ────────┘ └──────────── payload ─────────────────┘ └ chữ ký ┘
```

| Phần | Chứa gì |
|---|---|
| Header | Thuật toán ký `alg`, có thể có `kid` là mã khóa, `typ` |
| Payload | Các claim: ai, quyền gì, hết hạn khi nào |
| Chữ ký | Kết quả ký `header.payload` bằng khóa |

Chữ ký được tính trên **chuỗi** `header.payload` đã mã hóa Base64URL. Sửa một ký tự ở header hay payload thì chữ ký không còn khớp.

---

## 2.2 Giải mã một token thật

Lấy token của `alice` từ ứng dụng ở phần 01, rồi giải mã header và payload bằng một đoạn Node.js ngắn:

```javascript
const [h, p, sig] = token.split(".");
const dec = (s) => JSON.parse(Buffer.from(s, "base64url").toString());
console.log(dec(h));
console.log(dec(p));
console.log(Buffer.from(sig, "base64url").length);
```

Kết quả thật:

```text
length 265
{"alg":"HS256"}
{"sub":"alice","scope":"read","roles":[],"iss":"http://localhost:8080","exp":1797931145,"iat":1797930845,"jti":"11093b9a-fbb4-4196-b779-baf7186d5362"}
sig bytes 32
```

Ba điều đáng chú ý:

- Header chỉ có `alg`, `NimbusJwtEncoder` không tự thêm `typ`.
- Không cần khóa để đọc payload.
- Chữ ký HS256 dài đúng 32 byte, bằng độ dài đầu ra của SHA-256.

---

## 2.3 Base64URL không phải mã hóa

Base64URL là Base64 thay `+` bằng `-`, `/` bằng `_` và bỏ dấu `=` ở cuối để dùng được trong URL. Nó chỉ đổi cách biểu diễn byte, giống Base64 của HTTP Basic ở module 17.

Hệ quả:

- **Không đặt dữ liệu nhạy cảm vào payload:** mật khẩu, số thẻ, số căn cước. Ai chặn được token đều đọc được.
- Token lưu ở trình duyệt, log, công cụ giám sát đều lộ nội dung.
- Muốn che nội dung phải dùng JWE, ghi chú 3 mục 3.5.

---

## 2.4 Các claim chuẩn

RFC 7519 định nghĩa các claim đăng ký sẵn, tên ngắn ba ký tự để token gọn:

| Claim | Tên đầy đủ | Ý nghĩa | Spring kiểm tra mặc định |
|---|---|---|---|
| `iss` | issuer | Ai phát hành token | Chỉ khi cấu hình, phần 02 |
| `sub` | subject | Token nói về ai, thường là username hoặc id | Không, dùng làm tên |
| `aud` | audience | Token dành cho service nào | Chỉ khi cấu hình |
| `exp` | expiration | Hết hạn lúc nào, tính bằng giây từ 1970 | Có |
| `nbf` | not before | Chưa được dùng trước lúc nào | Có, nếu có claim |
| `iat` | issued at | Phát hành lúc nào | Không |
| `jti` | JWT id | Mã duy nhất của token | Không, dùng cho thu hồi ở phần 03 |

Trong ví dụ trên `exp - iat = 1797931145 - 1797930845 = 300` giây, tức token sống 5 phút.

---

## 2.5 Claim tự đặt

Ngoài claim chuẩn, bạn thêm claim riêng. Ví dụ trên có:

| Claim | Giá trị | Dùng để |
|---|---|---|
| `scope` | `"read"` hoặc `"read write"` | Spring chuyển thành authority `SCOPE_read`, phần 02 |
| `roles` | `[]` hoặc `["ADMIN"]` | Cần converter tự viết mới thành `ROLE_ADMIN`, phần 02 |

Nguyên tắc chọn claim:

- Chỉ đặt thứ service nhận token **cần** để quyết định quyền.
- Không đặt thứ thay đổi thường xuyên, vì token cũ vẫn mang giá trị cũ tới khi hết hạn.
- Giữ token nhỏ: mỗi claim đi kèm mọi request.

---

## 2.6 Câu hỏi ôn tập

1. JWT gồm mấy phần, mỗi phần chứa gì?
2. Chữ ký được tính trên dữ liệu nào?
3. Vì sao không được đặt mật khẩu vào payload?
4. `exp`, `iat`, `jti` là gì? Spring kiểm tra claim nào mặc định?
5. Vì sao không nên đặt dữ liệu hay thay đổi vào token?
