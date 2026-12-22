# 4. Thu hồi access token

## Mục lục

1. [Khi nào cần thu hồi ngay](#41-khi-nào-cần-thu-hồi-ngay)
2. [Danh sách jti bị thu hồi](#42-danh-sách-jti-bị-thu-hồi)
3. [Kết quả thật](#43-kết-quả-thật)
4. [Phiên bản token theo user](#44-phiên-bản-token-theo-user)
5. [So sánh các cách](#45-so-sánh-các-cách)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Khi nào cần thu hồi ngay

Ghi chú 1 cho thấy access token cũ vẫn chạy sau khi đăng xuất. Thường chấp nhận được vì token chỉ sống 5 phút. Nhưng có lúc không chờ được:

- Phát hiện tài khoản bị chiếm.
- Nhân viên nghỉ việc, phải mất quyền ngay.
- Người dùng bấm đăng xuất khỏi mọi thiết bị.

Muốn thu hồi ngay thì resource server phải **nhớ** điều gì đó. Câu hỏi là nhớ ít nhất có thể.

---

## 4.2 Danh sách jti bị thu hồi

Mỗi access token có `jti` duy nhất. Khi đăng xuất, đưa `jti` vào danh sách, giữ tới khi token hết hạn:

```java
@Component
public class Denylist {
    private final Map<String, Instant> revoked = new ConcurrentHashMap<>();

    public void revoke(String jti, Instant exp) {
        revoked.put(jti, exp);
    }

    public boolean isRevoked(String jti) {
        revoked.values().removeIf(exp -> exp.isBefore(Instant.now()));
        return jti != null && revoked.containsKey(jti);
    }
}
```

```java
@PostMapping("/api/logout")
Map<String, Object> logout(@AuthenticationPrincipal Jwt jwt) {
    denylist.revoke(jwt.getId(), jwt.getExpiresAt());
    return Map.of("revokedJti", jwt.getId(), "denylistSize", denylist.size());
}
```

Validator ở phần 02 ghi chú 3 mục 3.4 kiểm tra danh sách ở mọi request.

Danh sách chỉ giữ token **chưa hết hạn**. Token hết hạn bị validator thời gian chặn rồi, không cần nhớ. Với token 5 phút, danh sách luôn nhỏ.

---

## 4.3 Kết quả thật

```text
GET  /api/me     với token T        -> 200
POST /api/logout với token T        -> {"revokedJti":"05491761-26e0-44d2-9e2b-cd1187d5c508","denylistSize":1}
GET  /api/me     với token T        -> 401
WWW-Authenticate: Bearer error="invalid_token",
  error_description="An error occurred while attempting to decode the Jwt: Token has been revoked"
```

So với ghi chú 1: cùng thao tác đăng xuất, trước đó access token vẫn 200, giờ là 401.

Danh sách trong bộ nhớ chỉ đúng với **một** máy chủ. Nhiều máy chủ phải dùng kho chung như Redis, và mỗi request phải hỏi Redis: bạn đã quay lại có trạng thái, chỉ là trạng thái nhỏ hơn session.

---

## 4.4 Phiên bản token theo user

Cách khác: mỗi user có một số phiên bản trong cơ sở dữ liệu, ghi vào token:

```text
bảng users:  alice  token_version = 3
token:       {"sub":"alice","ver":3,...}
```

- Validator so `ver` của token với số trong kho, nên đặt sau bộ nhớ đệm.
- Đăng xuất khỏi mọi thiết bị: tăng `token_version` lên 4. Mọi token cũ của `alice` bị từ chối.
- Không cần nhớ từng `jti`, nhưng không thu hồi được **một** token riêng lẻ.

Cách này theo tài liệu và kinh nghiệm phổ biến, ví dụ của module không cài đặt.

---

## 4.5 So sánh các cách

| Cách | Thu hồi | Mỗi request tốn | Phù hợp |
|---|---|---|---|
| Chỉ chờ hết hạn | Sau tối đa `ttl` cộng 60 giây | Không gì | Phần lớn ứng dụng, với token 5 đến 15 phút |
| Danh sách `jti` | Ngay, từng token | Một lần tra kho | Đăng xuất một thiết bị cần hiệu lực ngay |
| Phiên bản theo user | Ngay, mọi token của user | Một lần tra kho, có thể đệm | Đăng xuất mọi thiết bị, khóa tài khoản |
| Session thay vì JWT | Ngay | Một lần tra session | Khi gần như mọi request cần kiểm tra trạng thái |

Nếu thấy mình kiểm tra kho ở **mọi** request cho **mọi** user, hãy cân nhắc lại vì sao dùng JWT, ghi chú 1 phần 00 mục 1.4.

---

## 4.6 Câu hỏi ôn tập

1. Kể hai tình huống cần thu hồi access token ngay.
2. Danh sách `jti` cần giữ mỗi mục bao lâu? Vì sao danh sách luôn nhỏ?
3. Vì sao danh sách trong bộ nhớ không đủ khi có nhiều máy chủ?
4. Phiên bản token theo user làm việc thế nào? Nhược điểm là gì?
5. Khi nào nên quay lại dùng session?
