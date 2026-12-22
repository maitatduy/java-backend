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

Mọi thử nghiệm tấn công chỉ chạy trên ứng dụng của chính bạn.

```text
18-jwt/
├── src/main/java/com/backend/jwt/
│   ├── config/RsKeysConfig.java       hai khóa k1, k2
│   └── web/KeysController.java        JWKS và /dev/keys, chỉ profile rs
└── tools/
    ├── attack.js                      tamper, none, confuse, resign
    └── brute.js                       đo tốc độ dò khóa HS256
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `attack.js` | Ghi chú 1 | Bốn loại token tấn công, mỗi loại một lệnh |
| `brute.js` | Ghi chú 2 | Thử một triệu khóa, in tốc độ |
| `RsKeysConfig.java` | Ghi chú 3 | Kho khóa trong bộ nhớ, khóa đang ký, danh sách công bố |
| `KeysController.java` | Ghi chú 3 | `/dev/keys` đổi khóa, chỉ bật ở profile học, log mỗi lần JWKS được tải |

`/dev/keys` không bao giờ được có mặt ở môi trường thật. Đặt `@Profile("rs")` hoặc một profile riêng chỉ dùng khi học.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Token sửa payload vẫn 200 | Ứng dụng tự giải mã payload, không dùng `JwtDecoder` | Ghi chú 1 mục 1.6 |
| Token mới ký bằng `k2` bị 401 | `k2` chưa có trong JWKS | Ghi chú 3 mục 3.3 |
| Token ký bằng khóa đã gỡ vẫn 200 | Bộ nhớ đệm JWKS | Ghi chú 3 mục 3.4 |
| `brute.js` không tìm thấy khóa | Khóa thật không có trong danh sách thử, đúng như mong muốn | Ghi chú 2 |
| `/dev/keys` trả 401 | Chưa `permitAll` cho đường dẫn học | Chỉ mở ở profile học |

---

## 5.4 Cách chạy

```bash
T=...token của alice...
node tools/attack.js tamper "$T"
node tools/attack.js none "$T"
curl -s -i -H "Authorization: Bearer $(node tools/attack.js none "$T")" localhost:8080/api/me
node tools/brute.js
```

Kết quả thật:

```text
tamper:   401 Signed JWT rejected: Invalid signature
none:     401 Unsupported algorithm of none
confuse:  401 Signed JWT rejected: Another algorithm expected, or no matching key(s) found
brute:    tried 1000001 ms 25488 per sec 39234 found day-la-mot-bi-mat-dai-it-nhat-32-byte-cho-hs256
```

---

## 5.5 Bài tập

1. **Sửa payload:** đổi `sub` thành `admin`. Ghi lại response.
2. **alg none:** tạo token không ký. Ghi lại thông báo và giải thích vì sao không có phần đầu chung.
3. **Nhầm thuật toán:** chạy profile `rs`, ký HS256 bằng nội dung JWKS. Giải thích vì sao Spring không bị lừa.
4. **Dò khóa:** đo tốc độ trên máy bạn. Tính thời gian dò hết mọi khóa 8 ký tự chữ thường.
5. **Khóa mạnh:** đổi khóa sang 48 byte ngẫu nhiên Base64, giải mã ra byte khi nạp. Chạy lại `brute.js`.
6. **Xoay khóa:** làm lại bảng ở ghi chú 3 mục 3.3 và 3.4. Đếm số lần JWKS được tải.
7. **Quy trình:** viết tài liệu xoay khóa cho nhóm của bạn, ghi rõ thời gian chờ mỗi bước.
8. **Log:** viết filter ghi log request nhưng che `Authorization`. Kiểm tra log không còn `eyJ`.
9. **Lưu token:** viết trang HTML nhỏ giữ access token trong bộ nhớ, refresh token trong cookie `HttpOnly`. Kiểm tra JavaScript không đọc được refresh token.
10. **Tìm lỗi:** filter tự viết dưới đây có đúng năm lỗi bảo mật. Tìm và sửa cả năm, rồi giải thích vì sao nên thay cả filter bằng `oauth2ResourceServer`.

```java
public class JwtFilter extends OncePerRequestFilter {
    private static final String SECRET = "jwt-secret";
    private static final Logger log = LoggerFactory.getLogger(JwtFilter.class);

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String token = req.getParameter("token");
        if (token != null) {
            String[] parts = token.split("\.");
            Map<String, Object> header = parseJson(parts[0]);
            Map<String, Object> claims = parseJson(parts[1]);
            if (!"none".equals(header.get("alg"))) {
                verifySignature((String) header.get("alg"), parts, SECRET);
            }
            log.info("Token hợp lệ: {}", token);
            List<GrantedAuthority> authorities = Arrays.stream(((String) claims.get("scope")).split(" "))
                    .map(s -> (GrantedAuthority) new SimpleGrantedAuthority("SCOPE_" + s)).toList();
            var auth = new UsernamePasswordAuthenticationToken(claims.get("sub"), null, authorities);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        chain.doFilter(req, res);
    }
}
```

Gợi ý: khóa, nơi lấy token, ai quyết định thuật toán, claim thời gian, thứ được ghi vào log.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Ba tấn công chữ ký và vì sao Spring chặn được.
- Vì sao khóa HS256 phải ngẫu nhiên và cách xử lý khi lộ.
- Cách decoder dùng JWKS, `kid` và bộ nhớ đệm, quy trình xoay khóa.
- Nên và không nên lưu token ở đâu.
