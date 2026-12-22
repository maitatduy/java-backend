# 2. Refresh token

## Mục lục

1. [Vì sao không dùng JWT làm refresh token](#21-vì-sao-không-dùng-jwt-làm-refresh-token)
2. [Sinh token ngẫu nhiên](#22-sinh-token-ngẫu-nhiên)
3. [Lưu bản băm](#23-lưu-bản-băm)
4. [Endpoint refresh](#24-endpoint-refresh)
5. [Kết quả thật](#25-kết-quả-thật)
6. [Lưu ở đâu khi chạy thật](#26-lưu-ở-đâu-khi-chạy-thật)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Vì sao không dùng JWT làm refresh token

Refresh token **luôn** phải tra kho lưu trữ, vì cần thu hồi được. Khi đã tra kho thì chữ ký và claim không thêm gì, chỉ làm token dài hơn và lộ thông tin. Một chuỗi ngẫu nhiên đủ dài là đủ.

| | JWT làm refresh | Chuỗi ngẫu nhiên |
|---|---|---|
| Thu hồi | Vẫn cần kho lưu trữ | Kho lưu trữ |
| Đọc được nội dung | Có | Không có nội dung |
| Độ dài | Vài trăm ký tự | 43 ký tự |

---

## 2.2 Sinh token ngẫu nhiên

```java
private final SecureRandom random = new SecureRandom();

String newToken() {
    byte[] raw = new byte[32];
    random.nextBytes(raw);
    return Base64.getUrlEncoder().withoutPadding().encodeToString(raw);
}
```

Kết quả thật: token dài **43** ký tự, ví dụ `LFixMtvymblBf46a44MIuFq-vmbHd2yy8tXfz2nmMcg`. 32 byte ngẫu nhiên là 256 bit, không thể đoán.

Không dùng `new Random()` hay `UUID.randomUUID().toString()` thay thế mà không suy nghĩ: `Random` đoán được, UUID chỉ có 122 bit ngẫu nhiên và dễ nhầm với id công khai.

---

## 2.3 Lưu bản băm

Kho lưu trữ giữ **bản băm SHA-256** của token, không giữ token gốc:

```java
static String hash(String token) {
    return HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(token.getBytes()));
}

byHash.put(hash(token), new Entry(username, family, Instant.now().plusSeconds(ttl), false));
```

Lộ cơ sở dữ liệu thì kẻ tấn công chỉ có bản băm, không dùng được để gọi `/auth/refresh`. Giống mật khẩu ở module 17, nhưng ở đây dùng SHA-256 nhanh chứ không BCrypt chậm: token có 256 bit ngẫu nhiên nên không thể dò bằng từ điển, không cần làm chậm.

| Trường | Dùng để |
|---|---|
| `username` | Cấp access token mới cho ai |
| `family` | Gom các token sinh ra từ cùng một lần đăng nhập, ghi chú 3 |
| `expiresAt` | Refresh token cũng hết hạn |
| `used` | Đã đổi lấy token mới chưa, ghi chú 3 |

---

## 2.4 Endpoint refresh

```java
@PostMapping("/refresh")
ResponseEntity<?> refresh(@RequestBody Map<String, String> body) {
    RefreshStore.Result r = refresh.rotate(body.getOrDefault("refresh_token", ""));
    if (r instanceof RefreshStore.Ok ok) {
        return ResponseEntity.ok(Map.of(
                "access_token", tokens.accessToken(ok.username()),
                "token_type", "Bearer",
                "expires_in", tokens.ttl(),
                "refresh_token", ok.newToken()));
    }
    return ResponseEntity.status(401).body(Map.of("error", "invalid_grant",
            "detail", ((RefreshStore.Fail) r).reason()));
}
```

- Đường dẫn `/auth/refresh` là `permitAll`: người gọi chưa có access token hợp lệ, refresh token chính là bằng chứng.
- `tokens.accessToken(username)` tải lại user từ `UserDetailsService`. Quyền mới được cập nhật mỗi lần refresh, khác với token cũ mang quyền cũ.
- `invalid_grant` là mã lỗi của RFC 6749 cho refresh token không hợp lệ.

Trong ví dụ, `detail` trả lý do để dễ học. Khi chạy thật chỉ trả `invalid_grant`, ghi lý do vào log.

---

## 2.5 Kết quả thật

| Request | Kết quả |
|---|---|
| `POST /auth/refresh` với refresh token vừa cấp | 200, access token mới **và** refresh token mới |
| Refresh token mới có giống cũ không | Không |
| `POST /auth/refresh` với `"abc"` | 401 `{"error":"invalid_grant","detail":"unknown"}` |
| Sau `POST /auth/logout` | 401 `{"error":"invalid_grant","detail":"unknown"}` |

---

## 2.6 Lưu ở đâu khi chạy thật

| Kho | Ghi chú |
|---|---|
| `ConcurrentHashMap` | Chỉ để học. Khởi động lại là mọi người phải đăng nhập lại, nhiều máy chủ không chia sẻ được |
| Bảng trong cơ sở dữ liệu | Cột `token_hash` có index duy nhất, `user_id`, `family`, `expires_at`, `used_at` |
| Redis | Dùng TTL của Redis để tự xóa token hết hạn |

Dù dùng kho nào, nhớ dọn token hết hạn định kỳ.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao refresh token không cần là JWT?
2. Sinh refresh token thế nào để không đoán được?
3. Vì sao lưu SHA-256 mà không cần BCrypt?
4. Vì sao `/auth/refresh` là `permitAll`?
5. Quyền mới của user có hiệu lực khi nào?
