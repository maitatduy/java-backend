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

```text
src/main/java/com/backend/jwt/
├── token/
│   ├── TokenService.java
│   ├── RefreshStore.java          sinh, băm, xoay vòng, thu hồi họ
│   └── Denylist.java              jti bị thu hồi
├── config/
│   └── SecurityConfig.java        permitAll /auth/refresh, /auth/logout, validator thu hồi
└── web/
    ├── AuthController.java        /auth/token, /auth/refresh, /auth/logout
    └── ApiController.java         /api/logout
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `RefreshStore.java` | Ghi chú 2, 3 | `SecureRandom` 32 byte, lưu SHA-256, `family`, `used`, `rotate`, `revoke` |
| `Denylist.java` | Ghi chú 4 | Map `jti` sang hạn, tự dọn mục hết hạn |
| `SecurityConfig.java` | Ghi chú 2, 4 | Mở `/auth/refresh`, `/auth/logout`, thêm validator thu hồi |
| `AuthController.java` | Ghi chú 2, 3 | Trả `invalid_grant` khi refresh hỏng |
| `ApiController.java` | Ghi chú 4 | Đưa `jti` của token hiện tại vào danh sách |

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `/auth/refresh` trả 401 `WWW-Authenticate: Bearer` | Đường dẫn chưa `permitAll` trong chain resource server | Ghi chú 2 mục 2.4 |
| Refresh lần hai bằng token cũ vẫn 200 | Chưa xoay vòng, token cũ không bị đánh dấu | Ghi chú 3 mục 3.2 |
| Đăng xuất xong access token vẫn 200 | Bình thường nếu không có danh sách thu hồi | Ghi chú 1, 4 |
| `Invalid token` thay vì `Token has been revoked` | Thông báo validator có dấu | Phần 02 ghi chú 2 mục 2.4 |
| Người dùng bị đăng xuất bất ngờ | Hai request refresh cùng lúc bị coi là dùng lại | Ghi chú 3 mục 3.5 |
| Mọi người phải đăng nhập lại sau khi khởi động | Kho refresh token trong bộ nhớ | Lưu vào cơ sở dữ liệu hoặc Redis |

---

## 5.4 Cách chạy

```bash
R=$(curl -s -u admin:matkhau1 -X POST localhost:8080/auth/token)
RT=...lấy refresh_token từ R...
curl -s -H "Content-Type: application/json" -d "{\"refresh_token\":\"$RT\"}" localhost:8080/auth/refresh
curl -s -H "Content-Type: application/json" -d "{\"refresh_token\":\"$RT\"}" localhost:8080/auth/refresh
```

Kết quả thật của lệnh thứ hai và thứ ba:

```text
{"token_type":"Bearer","expires_in":300,"refresh_token":"tFip1NktId79IzmJaMvoIY_68zgV2T4yJ...","access_token":"..."}
{"error":"invalid_grant","detail":"reused, family revoked"}
```

---

## 5.5 Bài tập

1. **Đăng xuất chưa đủ:** chỉ thu hồi refresh token, đo access token cũ còn dùng được bao lâu.
2. **RefreshStore:** cài đặt sinh token, lưu bản băm, kiểm tra hạn. Kiểm tra trong kho không có token gốc.
3. **Xoay vòng:** mỗi lần refresh trả token mới. Kiểm tra token cũ bị từ chối.
4. **Họ token:** cài đặt phát hiện dùng lại. Chạy lại kịch bản ở ghi chú 3 mục 3.4.
5. **Cơ sở dữ liệu:** chuyển `RefreshStore` sang bảng với Spring Data JPA. Thiết kế index cho cột băm.
6. **Dọn dẹp:** viết tác vụ `@Scheduled` xóa refresh token hết hạn mỗi giờ.
7. **Danh sách jti:** cài đặt `POST /api/logout` và validator. Kiểm tra token sau đăng xuất nhận 401 với thông báo đúng.
8. **Đăng xuất mọi thiết bị:** cài đặt phiên bản token theo user với claim `ver`.
9. **Hai tab:** viết một đoạn JavaScript gửi hai refresh cùng lúc. Quan sát và đề xuất cách sửa phía giao diện.
10. **Tìm lỗi:** đoạn code dưới đây có đúng năm lỗi. Tìm và sửa cả năm.

```properties
app.jwt.ttl=2592000
```

```java
@Component
public class RefreshStore {
    private final Map<String, String> tokens = new ConcurrentHashMap<>();
    private final Random random = new Random();

    public String issue(String username) {
        String token = Long.toHexString(random.nextLong());
        tokens.put(token, username);
        return token;
    }

    public Optional<String> refresh(String token) {
        return Optional.ofNullable(tokens.get(token));
    }
}

@PostMapping("/auth/refresh")
ResponseEntity<?> refresh(@RequestBody Map<String, String> body) {
    String rt = body.get("refresh_token");
    return store.refresh(rt)
            .<ResponseEntity<?>>map(user -> ResponseEntity.ok(Map.of(
                    "access_token", tokens.accessToken(user),
                    "refresh_token", rt)))
            .orElse(ResponseEntity.status(401).body(Map.of("error", "invalid_grant")));
}
```

Gợi ý: thời gian sống access token, nguồn ngẫu nhiên, thứ được lưu trong kho, hạn của refresh token, token cũ sau khi refresh.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Vì sao cần hai loại token và mỗi loại sống bao lâu.
- Cách sinh, lưu và kiểm tra refresh token an toàn.
- Xoay vòng, họ token và phát hiện dùng lại.
- Các cách thu hồi access token và chi phí của mỗi cách.
