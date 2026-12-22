# 2. Lỗi khi kiểm tra token

## Mục lục

1. [Định dạng lỗi](#21-định-dạng-lỗi)
2. [Bảng lỗi thật](#22-bảng-lỗi-thật)
3. [Decode và validate](#23-decode-và-validate)
4. [Thông báo tiếng Việt bị thay](#24-thông-báo-tiếng-việt-bị-thay)
5. [Có nên trả chi tiết cho client](#25-có-nên-trả-chi-tiết-cho-client)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Định dạng lỗi

Resource server báo lỗi trong header theo RFC 6750, body rỗng:

```text
HTTP/1.1 401
WWW-Authenticate: Bearer error="invalid_token",
  error_description="An error occurred while attempting to decode the Jwt: Malformed token",
  error_uri="https://tools.ietf.org/html/rfc6750#section-3.1"
```

| Thuộc tính | Giá trị có thể có |
|---|---|
| `error` | `invalid_token` cho 401, `insufficient_scope` cho 403 |
| `error_description` | Câu mô tả, phụ thuộc lỗi |
| `error_uri` | Luôn trỏ tới RFC 6750 |

Không có token thì header chỉ là `WWW-Authenticate: Bearer`, không có `error`.

---

## 2.2 Bảng lỗi thật

Mỗi dòng là một lần thử thật, `error_description` chép nguyên văn, đã bỏ phần đầu chung `An error occurred while attempting to decode the Jwt:`.

| Token gửi lên | Mã | `error_description` |
|---|---|---|
| Không có | 401 | không có `error` |
| `abc.def.ghi` | 401 | `Malformed token` |
| Sửa payload, giữ chữ ký | 401 | `Signed JWT rejected: Invalid signature` |
| Ký lại bằng khóa khác | 401 | `Signed JWT rejected: Invalid signature` |
| Header `{"alg":"none"}` | 401 | `Unsupported algorithm of none`, không có phần đầu chung |
| RS256, `kid` không có trong JWKS | 401 | `Signed JWT rejected: Another algorithm expected, or no matching key(s) found` |
| HS256 gửi tới decoder RS256 | 401 | `Signed JWT rejected: Another algorithm expected, or no matching key(s) found` |
| Hết hạn quá 60 giây | 401 | `Jwt expired at 2026-12-22T09:24:41Z` |
| `iss` sai | 401 | `The iss claim is not valid` |
| `jti` đã bị thu hồi, phần 03 | 401 | `Token has been revoked` |
| Token đúng, thiếu scope | 403 | `insufficient_scope`, `The request requires higher privileges than provided by the access token.` |

Ba dòng đầu và dòng `alg none` xảy ra trước khi đọc được claim. Phần 04 phân tích các dòng liên quan tới tấn công.

---

## 2.3 Decode và validate

`JwtDecoder.decode` làm hai bước:

| Bước | Kiểm tra | Lỗi điển hình |
|---|---|---|
| Decode | Đúng định dạng, thuật toán được phép, chữ ký đúng | `Malformed token`, `Invalid signature` |
| Validate | Các `OAuth2TokenValidator` trên claim | `Jwt expired`, `The iss claim is not valid` |

Chữ ký luôn được kiểm tra **trước**. Kết quả thật với hai token cùng payload, hết hạn từ năm 2001 và `iss` sai:

| Ký bằng | `error_description` |
|---|---|
| Khóa khác | `Signed JWT rejected: Invalid signature` |
| Đúng khóa | `Jwt expired at 2001-09-09T01:46:40Z` |

Token giả không cho kẻ tấn công biết gì về claim. Token thật có hai lỗi chỉ hiện lỗi đầu tiên, nên sửa xong hạn có thể gặp tiếp lỗi issuer.

Ngoại lệ tương ứng khi gọi decoder trực tiếp, kết quả thật trong test ở phần 05:

```java
assertThatThrownBy(() -> decoder.decode(token + "x")).isInstanceOf(BadJwtException.class);
```

---

## 2.4 Thông báo tiếng Việt bị thay

Validator thu hồi ở phần 03, phiên bản đầu dùng thông báo tiếng Việt:

```java
OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token đã bị thu hồi", null));
```

Kết quả thật:

```text
WWW-Authenticate: Bearer error="invalid_token", error_description="Invalid token", ...
```

Đổi sang `"Token has been revoked"`, kết quả thật:

```text
WWW-Authenticate: Bearer error="invalid_token",
  error_description="An error occurred while attempting to decode the Jwt: Token has been revoked", ...
```

RFC 6750 chỉ cho phép ký tự ASCII in được trong `error_description`, vì header HTTP không mang được ký tự có dấu một cách an toàn. Spring thay câu không hợp lệ bằng `Invalid token`. Thông báo trong validator nên viết tiếng Anh, không dấu, không ngoặc kép.

---

## 2.5 Có nên trả chi tiết cho client

| Ý kiến | Lý do |
|---|---|
| Giữ nguyên mặc định | Client cần biết token hết hạn để gọi refresh, chuẩn RFC 6750 |
| Rút gọn | Thông báo như `Invalid signature` giúp kẻ tấn công biết đang đoán sai khóa |

Theo tài liệu, có thể thay entry point bằng một lớp tự viết trả `application/problem+json` như module 17 phần 03. Cách phổ biến: giữ `error="invalid_token"` để client biết phải lấy token mới, ghi chi tiết vào log máy chủ.

---

## 2.6 Câu hỏi ôn tập

1. Lỗi của resource server nằm ở đâu trong response?
2. Phân biệt `invalid_token` và `insufficient_scope`.
3. Vì sao token giả hết hạn báo `Invalid signature` chứ không báo hết hạn?
4. Vì sao thông báo tiếng Việt trong validator thành `Invalid token`?
5. Client nên làm gì khi nhận `Jwt expired at ...`?
