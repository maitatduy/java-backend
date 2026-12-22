# 1. Tấn công chữ ký

## Mục lục

1. [Mục tiêu của kẻ tấn công](#11-mục-tiêu-của-kẻ-tấn-công)
2. [Sửa payload](#12-sửa-payload)
3. [alg none](#13-alg-none)
4. [Nhầm thuật toán](#14-nhầm-thuật-toán)
5. [Spring chặn bằng cách nào](#15-spring-chặn-bằng-cách-nào)
6. [Khi nào vẫn bị](#16-khi-nào-vẫn-bị)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Mục tiêu của kẻ tấn công

Kẻ tấn công có token của chính mình, `alice`, quyền `read`. Mục tiêu: một token có `"sub":"admin"` và `"scope":"read write"` mà máy chủ chấp nhận. Mọi kỹ thuật dưới đây đều thử trên ứng dụng của module, bằng một script Node.js nhỏ.

---

## 1.2 Sửa payload

Giải mã payload, đổi `sub`, `scope`, `roles`, mã hóa lại, giữ nguyên chữ ký cũ:

```javascript
const pl = dec(p);
pl.sub = "admin"; pl.scope = "read write"; pl.roles = ["ADMIN"];
console.log(`${h}.${b64(pl)}.${sig}`);
```

Kết quả thật:

```text
HTTP/1.1 401
error_description="An error occurred while attempting to decode the Jwt: Signed JWT rejected: Invalid signature"
```

Chữ ký tính trên payload cũ, không khớp payload mới. Đây là trường hợp chữ ký được thiết kế để chặn.

---

## 1.3 alg none

RFC 7519 định nghĩa `"alg":"none"` cho token **không ký**. Một số thư viện cũ đọc thuật toán từ header rồi làm theo: header nói không ký thì không kiểm tra chữ ký.

```javascript
console.log(`${b64({ alg: "none" })}.${b64(pl)}.`);
```

Kết quả thật:

```text
HTTP/1.1 401
error_description="Unsupported algorithm of none"
```

Lỗi này đến trước cả bước decode, không có phần đầu chung `An error occurred while attempting to decode the Jwt`. Nimbus và Spring không bao giờ chấp nhận `none` cho resource server.

---

## 1.4 Nhầm thuật toán

Tấn công nổi tiếng với thư viện cũ dùng RS256:

1. Khóa công khai RSA ai cũng tải được từ JWKS.
2. Kẻ tấn công tạo token với `"alg":"HS256"` và **dùng khóa công khai làm khóa bí mật HMAC**.
3. Thư viện cũ đọc `alg` từ header, thấy HS256, lấy "khóa" đang có, tức khóa công khai, kiểm tra HMAC. Chữ ký khớp.

Thử trên ứng dụng chạy RS256, ký HS256 bằng chính nội dung JWKS:

```javascript
const pub = await (await fetch("http://localhost:8080/.well-known/jwks.json")).text();
const s = crypto.createHmac("sha256", pub).update(`${hh}.${pp}`).digest("base64url");
```

Kết quả thật:

```text
HTTP/1.1 401
error_description="... Signed JWT rejected: Another algorithm expected, or no matching key(s) found"
```

---

## 1.5 Spring chặn bằng cách nào

Cả ba tấn công dựa trên một sai lầm: **tin header của token** để chọn cách kiểm tra. Spring làm ngược lại: cách kiểm tra do **cấu hình** quyết định.

| Cấu hình | Chấp nhận |
|---|---|
| `withSecretKey(key).macAlgorithm(HS256)` | Chỉ HS256 với đúng khóa đó |
| `withJwkSetUri(...)` | Mặc định chỉ RS256, khóa lấy từ JWKS theo `kid` |
| `withPublicKey(key)` | Chỉ RS256 với khóa đó, theo tài liệu |

Token có `alg` khác danh sách cho phép bị từ chối trước khi tính chữ ký.

Theo tài liệu, `withJwkSetUri(...).jwsAlgorithm(SignatureAlgorithm.ES256)` dùng để đổi thuật toán. Luôn khai báo **đúng một** thuật toán bạn dùng.

---

## 1.6 Khi nào vẫn bị

Spring chặn đúng các tấn công trên, trừ khi bạn tự mở cửa:

- **Tự viết filter** giải mã token bằng Base64 rồi tin payload, như controller ở bài 10 phần 02.
- **Tự viết decoder** chọn khóa theo `alg` trong header.
- **Lộ khóa bí mật HS256.** Kết quả thật: ký lại token `"sub":"admin"` bằng đúng khóa, resource server trả `"name":"admin","authorities":"[SCOPE_read, SCOPE_write]"`. Không thuật toán nào cứu được khi khóa đã lộ, ghi chú 2.

---

## 1.7 Câu hỏi ôn tập

1. Vì sao sửa payload mà giữ chữ ký bị từ chối?
2. Tấn công `alg none` hoạt động thế nào với thư viện cũ?
3. Giải thích tấn công nhầm thuật toán dùng khóa công khai.
4. Sai lầm chung của ba tấn công là gì? Spring tránh nó thế nào?
5. Kể hai cách bạn tự làm mất bảo vệ mà Spring cung cấp.
