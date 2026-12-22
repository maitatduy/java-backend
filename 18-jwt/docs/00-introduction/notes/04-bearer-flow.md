# 4. Luồng Bearer

## Mục lục

1. [Toàn bộ luồng](#41-toàn-bộ-luồng)
2. [Lấy token](#42-lấy-token)
3. [Gửi token](#43-gửi-token)
4. [Resource server trả lời](#44-resource-server-trả-lời)
5. [Những cách gửi không được chấp nhận](#45-những-cách-gửi-không-được-chấp-nhận)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Toàn bộ luồng

```text
Client                         Máy chủ
  │ POST /auth/token + Basic     │
  │ ───────────────────────────► │ kiểm tra mật khẩu, ký token
  │ ◄─────────────────────────── │ {"access_token":"eyJ...","expires_in":300,...}
  │                              │
  │ GET /api/me                  │
  │ Authorization: Bearer eyJ... │
  │ ───────────────────────────► │ kiểm tra chữ ký, hạn, issuer
  │ ◄─────────────────────────── │ 200 {"name":"alice",...}
```

Bearer nghĩa là người cầm. Ai **cầm** token thì được coi là chủ token. Không có bước chứng minh nào khác, nên token bị lộ là tài khoản bị lộ cho tới khi token hết hạn.

---

## 4.2 Lấy token

Kết quả thật:

```text
curl -u alice:matkhau1 -X POST http://localhost:8080/auth/token

{"refresh_token":"LFixMtvymblBf46a44MIuFq-vmbHd2yy8tXfz2nmMcg","expires_in":300,
 "token_type":"Bearer","access_token":"eyJhbGciOiJIUzI1NiJ9...."}
```

| Trường | Ý nghĩa |
|---|---|
| `access_token` | JWT dùng gọi API |
| `token_type` | Luôn là `Bearer` |
| `expires_in` | Số giây còn sống |
| `refresh_token` | Dùng lấy access token mới, phần 03 |

Tên các trường theo RFC 6749 của OAuth2 để client quen thuộc.

---

## 4.3 Gửi token

```text
GET /api/me
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9....
```

Kết quả thật:

```text
{"name":"alice","type":"JwtAuthenticationToken","authorities":"[SCOPE_read]",
 "claims":"[sub, scope, roles, iss, exp, iat, jti]"}
```

| Trường | Giải thích |
|---|---|
| `name` | Lấy từ claim `sub` |
| `type` | `JwtAuthenticationToken`, không phải `UsernamePasswordAuthenticationToken` như module 17 |
| `authorities` | Claim `scope` thành `SCOPE_read`, phần 02 |

Không có `Set-Cookie`: chain resource server đặt `STATELESS`, mỗi request đều phải mang token.

---

## 4.4 Resource server trả lời

| Request | Kết quả thật |
|---|---|
| Không có header | `401`, `WWW-Authenticate: Bearer` |
| Token rác `abc.def.ghi` | `401`, `error="invalid_token"`, `Malformed token` |
| Token đúng, thiếu quyền | `403`, `error="insufficient_scope"` |
| Token đúng, đủ quyền | `200` |

Ví dụ 403 đầy đủ:

```text
HTTP/1.1 403
WWW-Authenticate: Bearer error="insufficient_scope", error_description="The request requires higher
  privileges than provided by the access token.", error_uri="https://tools.ietf.org/html/rfc6750#section-3.1"
```

Header `WWW-Authenticate` theo RFC 6750 cho client biết vì sao bị từ chối. Phần 02 liệt kê mọi thông báo lỗi.

---

## 4.5 Những cách gửi không được chấp nhận

| Cách gửi | Kết quả thật | Giải thích |
|---|---|---|
| `GET /auth/token` thay vì `POST` | 405 | Endpoint chỉ nhận `POST` |
| HTTP Basic vào `/api/me` | 401, `WWW-Authenticate: Bearer` | Chain API chỉ nhận Bearer |
| Token trong query `?access_token=...` | 401 | Mặc định tắt, URL hay bị ghi vào log |
| `Authorization: bearer ...` chữ thường | 200 | Spring không phân biệt hoa thường ở chữ Bearer |

Theo tài liệu, có thể bật nhận token từ query hay form bằng `DefaultBearerTokenResolver`, nhưng không nên: URL xuất hiện trong log máy chủ, lịch sử trình duyệt và header `Referer`.

---

## 4.6 Câu hỏi ôn tập

1. Bearer nghĩa là gì? Hệ quả khi token bị lộ?
2. Response của endpoint cấp token có những trường nào?
3. `Authentication` khi dùng JWT có kiểu gì, tên lấy từ claim nào?
4. 401 và 403 của resource server khác nhau ở header `WWW-Authenticate` thế nào?
5. Vì sao không nên gửi token trong query string?
