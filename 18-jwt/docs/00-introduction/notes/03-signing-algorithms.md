# 3. Thuật toán ký

## Mục lục

1. [Hai họ thuật toán](#31-hai-họ-thuật-toán)
2. [HS256: một khóa bí mật](#32-hs256-một-khóa-bí-mật)
3. [RS256: cặp khóa](#33-rs256-cặp-khóa)
4. [So sánh kết quả thật](#34-so-sánh-kết-quả-thật)
5. [JWS và JWE](#35-jws-và-jwe)
6. [Chọn thuật toán nào](#36-chọn-thuật-toán-nào)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Hai họ thuật toán

| Họ | Ví dụ | Khóa ký | Khóa kiểm tra |
|---|---|---|---|
| HMAC, đối xứng | HS256, HS384, HS512 | Khóa bí mật | Cùng khóa bí mật đó |
| Chữ ký số, bất đối xứng | RS256, ES256, PS256 | Khóa riêng | Khóa công khai |

Số 256 là độ dài đầu ra của hàm băm SHA-256 dùng bên trong.

---

## 3.2 HS256: một khóa bí mật

```text
chữ ký = HMAC-SHA256(khóa bí mật, header + "." + payload)
```

- Ai có khóa bí mật thì vừa **kiểm tra** vừa **tạo** được token.
- Mọi service kiểm tra token đều phải giữ khóa bí mật. Một service bị lộ là kẻ tấn công tự cấp được token cho bất kỳ ai.
- Khóa phải dài ít nhất 256 bit, tức 32 byte. Kết quả thật ở phần 01: khóa ngắn hơn gây `KeyLengthException: The secret length must be at least 256 bits`.

Kết quả thật ở phần 04: ký lại một token với `"sub":"admin"` bằng đúng khóa bí mật, resource server chấp nhận và trả `"name":"admin","authorities":"[SCOPE_read, SCOPE_write]"`. Khóa bí mật là chìa khóa vạn năng.

---

## 3.3 RS256: cặp khóa

```text
chữ ký = RSA-SHA256(khóa riêng, header + "." + payload)
kiểm tra bằng khóa công khai
```

- Chỉ máy chủ cấp token giữ khóa riêng.
- Các service kiểm tra chỉ cần khóa công khai. Lộ khóa công khai không sao, nó vốn được công bố.
- Khóa công khai thường được công bố ở dạng JWKS, một JSON chứa danh sách khóa, tại một URL như `/.well-known/jwks.json`.

Kết quả thật, JWKS do ứng dụng ở phần 01 công bố:

```text
{"keys":[{"kty":"RSA","e":"AQAB","kid":"k1","n":"s0Y5WVa8uH6ye82MPVFNfHik-xZOA1KJ..."}]}
```

Chỉ có `n` và `e`, hai thành phần công khai. Header của token RS256 có thêm `kid` để biết dùng khóa nào:

```text
{"kid":"k1","alg":"RS256"}
```

---

## 3.4 So sánh kết quả thật

| | HS256 | RS256, khóa 2048 bit |
|---|---|---|
| Header | `{"alg":"HS256"}` | `{"kid":"k1","alg":"RS256"}` |
| Độ dài chữ ký | 32 byte | 256 byte |
| Độ dài cả token | 265 ký tự | 579 ký tự |
| Service kiểm tra cần | Khóa bí mật | Khóa công khai hoặc URL JWKS |

Cùng payload, token RS256 dài hơn gấp đôi vì chữ ký RSA 2048 bit dài 256 byte.

---

## 3.5 JWS và JWE

| Dạng | Tên | Bảo vệ |
|---|---|---|
| JWS | JSON Web Signature | Toàn vẹn: không sửa được. Ai cũng đọc được |
| JWE | JSON Web Encryption | Bí mật: chỉ người có khóa đọc được |

Khi người ta nói JWT, gần như luôn là JWS. Spring Security hỗ trợ JWS cho resource server. Theo tài liệu, JWE cần cấu hình riêng và hiếm khi cần: nếu dữ liệu nhạy cảm, đừng đặt nó vào token.

---

## 3.6 Chọn thuật toán nào

| Tình huống | Chọn |
|---|---|
| Một ứng dụng vừa cấp vừa kiểm tra token | HS256 đủ dùng, khóa 32 byte trở lên |
| Nhiều service kiểm tra, một nơi cấp | RS256 hoặc ES256, công bố JWKS |
| Dùng máy chủ xác thực bên ngoài như Keycloak | Theo máy chủ đó, thường là RS256 |

Phần 01 làm cả hai cách. Phần 04 cho thấy các tấn công nhắm vào thuật toán và cách Spring chặn.

---

## 3.7 Câu hỏi ôn tập

1. HS256 và RS256 khác nhau ở khóa ký và khóa kiểm tra thế nào?
2. Vì sao lộ khóa bí mật HS256 nguy hiểm hơn lộ khóa công khai RS256?
3. JWKS là gì, chứa những thành phần nào của khóa RSA?
4. `kid` trong header dùng để làm gì?
5. JWS và JWE khác nhau thế nào?
