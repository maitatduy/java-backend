# 3. Xoay vòng và phát hiện dùng lại

## Mục lục

1. [Refresh token bị đánh cắp](#31-refresh-token-bị-đánh-cắp)
2. [Xoay vòng](#32-xoay-vòng)
3. [Họ token](#33-họ-token)
4. [Kịch bản thật](#34-kịch-bản-thật)
5. [Hai request cùng lúc](#35-hai-request-cùng-lúc)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Refresh token bị đánh cắp

Refresh token sống lâu. Nếu nó không đổi, kẻ trộm được token có thể lấy access token mới **mỗi 5 phút** trong suốt thời gian refresh token còn hạn, và chủ tài khoản không hề biết.

Xoay vòng làm cho việc trộm bị lộ.

---

## 3.2 Xoay vòng

Mỗi lần `/auth/refresh` thành công:

1. Đánh dấu refresh token cũ là **đã dùng**.
2. Cấp refresh token **mới** cùng họ.
3. Trả cả access token mới và refresh token mới.

```java
public synchronized Result rotate(String token) {
    String h = hash(token);
    Entry e = byHash.get(h);
    if (e == null) return new Fail("unknown");
    if (e.used()) {
        revokeFamily(e.family());
        return new Fail("reused, family revoked");
    }
    if (e.expiresAt().isBefore(Instant.now())) return new Fail("expired");
    byHash.put(h, new Entry(e.username(), e.family(), e.expiresAt(), true));
    return new Ok(e.username(), issue(e.username(), e.family()));
}
```

Token đã dùng **không bị xóa ngay**, mà giữ lại với cờ `used`. Nhờ vậy khi nó xuất hiện lần nữa, máy chủ biết đây là dùng lại, không phải token lạ.

---

## 3.3 Họ token

```text
đăng nhập  ->  R1  ─refresh─►  R2  ─refresh─►  R3      cùng family = F
```

Chỉ token mới nhất của họ còn dùng được. Nếu một token **cũ** của họ được gửi lên, chắc chắn có hai bên đang giữ token:

| Ai gửi R1 lần hai | Hệ quả |
|---|---|
| Kẻ trộm, sau khi chủ đã refresh | Máy chủ thu hồi cả họ, kẻ trộm bị chặn |
| Chủ tài khoản, sau khi kẻ trộm đã refresh | Máy chủ thu hồi cả họ, kẻ trộm cũng mất R2 |

Máy chủ không phân biệt được ai là ai, nên thu hồi **cả họ**. Cả hai bên phải đăng nhập lại, nhưng chỉ chủ tài khoản biết mật khẩu.

---

## 3.4 Kịch bản thật

```text
đăng nhập admin                          -> R1
POST /auth/refresh R1                    -> 200, R2
R1 và R2 giống nhau?                     -> no
POST /auth/refresh R1, lần hai           -> 401 {"error":"invalid_grant","detail":"reused, family revoked"}
POST /auth/refresh R2                    -> 401 {"error":"invalid_grant","detail":"unknown"}
```

Dòng cuối là điểm chính: R2 hợp lệ ngay trước đó, nhưng việc dùng lại R1 đã xóa cả họ. Kẻ trộm đang giữ R2 cũng bị chặn.

Đăng xuất dùng cùng cơ chế: `revoke` xóa cả họ. Kết quả thật:

```text
POST /auth/logout {"refresh_token":"..."}  -> {"revoked":true,"stored":0}
```

`stored` là số refresh token còn trong kho: 0 vì họ của lần đăng nhập trước đã bị thu hồi khi phát hiện dùng lại.

---

## 3.5 Hai request cùng lúc

Giao diện mở hai tab, cả hai thấy access token hết hạn và cùng gửi R1. Request thứ hai bị coi là dùng lại và thu hồi cả họ: người dùng bị đăng xuất dù không ai trộm gì.

`rotate` được đánh dấu `synchronized` để hai request không cùng thấy `used = false`, nhưng điều đó không giải quyết vấn đề trên. Cách xử lý phổ biến:

| Cách | Ý tưởng |
|---|---|
| Giao diện chỉ refresh ở một chỗ | Một promise refresh dùng chung cho mọi request đang chờ |
| Thời gian ân hạn | Cho phép token vừa dùng được dùng lại trong vài giây và trả lại cùng kết quả, theo tài liệu của nhiều máy chủ xác thực |

---

## 3.6 Câu hỏi ôn tập

1. Vì sao refresh token không xoay vòng nguy hiểm?
2. Sau khi refresh, token cũ bị xóa hay giữ lại? Vì sao?
3. Họ token là gì? Vì sao thu hồi cả họ?
4. Trong kịch bản thật, vì sao R2 cũng bị từ chối?
5. Hai tab cùng refresh gây ra chuyện gì và xử lý thế nào?
