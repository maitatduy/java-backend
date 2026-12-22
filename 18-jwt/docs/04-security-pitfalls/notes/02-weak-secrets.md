# 2. Khóa yếu

## Mục lục

1. [Một token là đủ để dò](#21-một-token-là-đủ-để-dò)
2. [Đo tốc độ thật](#22-đo-tốc-độ-thật)
3. [Khóa thế nào là đủ mạnh](#23-khóa-thế-nào-là-đủ-mạnh)
4. [Khóa bị lộ](#24-khóa-bị-lộ)
5. [Khi nào chuyển sang RS256](#25-khi-nào-chuyển-sang-rs256)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Một token là đủ để dò

Với HS256, kẻ tấn công có một token hợp lệ thì có đủ dữ liệu để thử khóa **ngoại tuyến**:

```text
với mỗi khóa đoán k:
    nếu HMAC-SHA256(k, header.payload) == chữ ký  ->  tìm thấy khóa
```

Không cần gửi request nào tới máy chủ. Không có giới hạn tần suất, không có log, không có khóa tài khoản như module 17 phần 02.

---

## 2.2 Đo tốc độ thật

Script Node.js thử 1 000 000 khóa dạng `bi-mat-0`, `bi-mat-1` và cuối cùng là khóa thật của ví dụ:

```javascript
for (const s of cands) {
    if (crypto.createHmac("sha256", s).update(h + "." + p).digest("base64url") === sig) { found = s; break; }
}
```

Kết quả thật:

```text
tried 1000001 ms 25488 per sec 39234 found day-la-mot-bi-mat-dai-it-nhat-32-byte-cho-hs256
```

Một luồng JavaScript, máy tính cá nhân: gần **40 nghìn** khóa mỗi giây. Theo tài liệu của các công cụ dò mật khẩu chuyên dụng chạy GPU, tốc độ HMAC-SHA256 lên tới hàng tỉ lần mỗi giây.

Khóa ví dụ dài hơn 32 byte, qua được kiểm tra `KeyLengthException`, nhưng là một câu tiếng Việt không dấu: nằm trong mọi từ điển tạo từ câu thông dụng. Độ dài không thay được độ ngẫu nhiên.

---

## 2.3 Khóa thế nào là đủ mạnh

| Khóa | Đánh giá |
|---|---|
| `secret`, `jwt-secret`, tên dự án | Bị dò trong vài giây |
| Câu dài dễ nhớ | Dài nhưng đoán được |
| `openssl rand -base64 48` | 384 bit ngẫu nhiên, không thể dò |

Quy tắc: khóa HS256 là **byte ngẫu nhiên** từ nguồn mật mã, ít nhất 32 byte, không phải chuỗi do người nghĩ ra. Khi đọc từ cấu hình, nên mã hóa Base64 và giải mã ra byte:

```java
byte[] raw = Base64.getDecoder().decode(secretBase64);
SecretKey key = new SecretKeySpec(raw, "HmacSHA256");
```

---

## 2.4 Khóa bị lộ

Những cách khóa hay bị lộ:

- Commit `application.properties` có khóa thật lên Git. Xóa ở commit sau không đủ: lịch sử vẫn còn.
- Khóa giống nhau giữa môi trường thử nghiệm và môi trường thật.
- In cấu hình ra log khi khởi động.
- Bài hướng dẫn trên mạng có khóa mẫu, được chép nguyên vào dự án.

Khi nghi lộ khóa HS256:

1. Đổi khóa ngay. **Mọi** token cũ bị từ chối, mọi người phải đăng nhập lại.
2. Thu hồi mọi refresh token.
3. Xem log những request có `sub` lạ hoặc quyền bất thường.

Không có cách thu hồi từng token bị giả: kẻ tấn công tự tạo được bao nhiêu cũng được.

---

## 2.5 Khi nào chuyển sang RS256

| Dấu hiệu | Vì sao RS256 tốt hơn |
|---|---|
| Nhiều service kiểm tra token | Mỗi service chỉ giữ khóa công khai, lộ cũng không sao |
| Đối tác bên ngoài cần kiểm tra token | Gửi JWKS, không gửi khóa bí mật |
| Muốn xoay khóa không làm gián đoạn | `kid` và JWKS hỗ trợ nhiều khóa cùng lúc, ghi chú 3 |

Khóa riêng RSA cũng phải được giữ kỹ như khóa HS256, nhưng chỉ ở **một** nơi.

---

## 2.6 Câu hỏi ôn tập

1. Vì sao dò khóa HS256 không cần gửi request tới máy chủ?
2. Tốc độ thử khóa đo được là bao nhiêu? Công cụ chuyên dụng nhanh hơn thế nào?
3. Vì sao khóa dài nhưng là câu dễ nhớ vẫn yếu?
4. Phải làm gì khi nghi lộ khóa HS256?
5. Kể ba dấu hiệu nên chuyển sang RS256.
