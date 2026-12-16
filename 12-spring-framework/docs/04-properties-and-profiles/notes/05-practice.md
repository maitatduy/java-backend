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

Đặt code của phần này trong package `com.backend.springframework.environment`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
src/main/java/com/backend/springframework/
└── environment/
    ├── theory/
    │   ├── PropertiesConfig.java
    │   ├── MailClient.java
    │   ├── ValueInjectionDemo.java
    │   ├── EnvironmentDemo.java
    │   ├── PrecedenceDemo.java
    │   ├── SpelDemo.java
    │   ├── ResourceDemo.java
    │   ├── profile/
    │   │   ├── EmailSender.java
    │   │   ├── ConsoleEmailSender.java
    │   │   ├── SmtpEmailSender.java
    │   │   └── ProfileApp.java
    │   └── condition/
    │       ├── OnWindows.java
    │       ├── ConditionalOnFeature.java
    │       ├── OnFeatureCondition.java
    │       └── ConditionalApp.java
    └── exercises/
        ├── Ex01ReadProperties.java
        ├── Ex02MissingKey.java
        ├── Ex03Precedence.java
        ├── Ex04DynamicKey.java
        ├── Ex05SpelExpressions.java
        ├── Ex06DevAndProd.java
        ├── Ex07ProfileExpressions.java
        ├── Ex08FeatureToggle.java
        └── Ex09ReadResource.java

src/main/resources/
└── environment/
    ├── app.properties
    ├── app-dev.properties
    ├── app-prod.properties
    └── data/
        └── seed.json
```

Quy tắc đặt tên và tổ chức:

- File cấu hình đặt trong `src/main/resources/environment/` để không lẫn với phần khác, nạp bằng `classpath:environment/app.properties`.
- Với demo profile, tạo context rỗng, đặt profile, rồi mới `register` và `refresh`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `PropertiesConfig.java` | Ghi chú 1 | `@PropertySource` có `encoding`, bean `static` `PropertySourcesPlaceholderConfigurer` và `conversionService` |
| `MailClient.java` | Ghi chú 1 | `@Value` trên tham số constructor, kiểu `int`, `Duration`, `List` |
| `ValueInjectionDemo.java` | Ghi chú 1 | Giá trị mặc định, key thiếu khi có và không có placeholder configurer |
| `EnvironmentDemo.java` | Ghi chú 2 | `getProperty`, `getRequiredProperty`, in danh sách PropertySource |
| `PrecedenceDemo.java` | Ghi chú 2 | Cùng key đặt ở file, biến môi trường, `-D`, in giá trị thắng |
| `SpelDemo.java` | Ghi chú 2 | Phép tính, `T()`, đọc bean khác, kết hợp `${}` và `#{}` |
| `ResourceDemo.java` | Ghi chú 2 | Đọc `seed.json` bằng `getInputStream` |
| `profile/*` | Ghi chú 3 | Hai cài đặt `EmailSender` theo `dev` và `prod` |
| `condition/*` | Ghi chú 4 | `OnWindows`, annotation `@ConditionalOnFeature` |

Gợi ý khi viết:

- Đầu mỗi demo in `env.getActiveProfiles()` để biết đang chạy profile nào.
- Ghi tiếng Việt vào file properties để kiểm tra `encoding = "UTF-8"` có hoạt động.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `class path resource [app.properties] cannot be opened` | Sai đường dẫn, thiếu thư mục `environment/` | Sửa đường dẫn trong `@PropertySource` |
| Giá trị tiêm là `${mail.host}` | Thiếu key và không có placeholder configurer | Thêm key hoặc khai báo bean configurer |
| `Failed to convert value of type 'String' to required type 'int'` | Giá trị không phải số | Sửa giá trị trong file |
| `List` chỉ có một phần tử chứa cả dấu phẩy | Thiếu bean `conversionService` | Xem mục 1.4 của ghi chú 1 |
| `Cannot convert value of type 'java.lang.String' to required type 'java.time.Duration'` | Thiếu `conversionService` hoặc viết `5s` thay vì `PT5S` | Thêm bean, dùng dạng ISO |
| Bean `dev` không được tạo | Đặt profile sau `refresh`, hoặc VM option sai chính tả | Xem ghi chú 3 |
| `-D` không có tác dụng với `mvn exec:java` | Tham số đặt sau tên lớp hoặc thiếu nháy kép | Xem mục 5.4 |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`. Để bật profile, mở Edit Configurations và điền vào ô VM options:

```text
-Dspring.profiles.active=dev
```

Bằng Maven từ thư mục gốc của `12-spring-framework`. Vì `exec:java` chạy trong cùng JVM với Maven, tham số `-D` truyền cho Maven cũng thành system property của chương trình:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.environment.theory.profile.ProfileApp" "-Dspring.profiles.active=prod"
```

Đặt biến môi trường chỉ cho phiên PowerShell hiện tại:

```powershell
$env:MAIL_HOST = "smtp.from-env.com"
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.environment.theory.PrecedenceDemo"
Remove-Item Env:MAIL_HOST
```

---

## 5.5 Bài tập

1. **Đọc properties:** tạo file có `app.name`, `app.version`, `app.max-users`, `app.admins` là danh sách email. Tiêm vào một bean bằng `@Value` trên constructor và in ra, kèm `size` của danh sách. Chạy khi chưa có và khi đã có bean `conversionService`, so sánh `size`.
2. **Thiếu key:** tiêm `${app.missing}` khi không có `PropertySourcesPlaceholderConfigurer`, in giá trị. Thêm configurer và chạy lại, ghi lại lỗi. Cuối cùng thêm giá trị mặc định.
3. **Thứ tự ưu tiên:** đặt `app.name` trong file, trong biến môi trường `APP_NAME` và bằng `-Dapp.name`. Chạy ba lần, mỗi lần bỏ bớt một nguồn, ghi lại giá trị thắng.
4. **Key động:** file có `discount.gold=20`, `discount.silver=10`, `discount.bronze=5`. Viết `DiscountService.percentFor(String tier)` đọc bằng `Environment`, trả 0 nếu không có key.
5. **SpEL:** viết bốn `@Value` dùng SpEL: số phút đổi ra giây, `Math.max` của hai property, tách `app.admins` thành mảng, và lấy `port` từ bean `MailClient`.
6. **Dev và prod:** viết `StorageService` với `LocalStorage` cho `dev` lưu vào thư mục tạm và `CloudStorage` cho `prod` chỉ in ra. Chạy với từng profile.
7. **Biểu thức profile:** viết bean `FakeDataSeeder` với `@Profile("!prod")` và bean `AuditLogger` với `@Profile("prod & !cloud")`. Thử bốn tổ hợp profile và ghi lại bean nào được tạo.
8. **Bật tắt tính năng:** viết annotation `@ConditionalOnFeature` như ghi chú 4 và dùng cho `RecommendationService`. Bật tắt bằng `feature.recommend.enabled` trong file properties.
9. **Đọc resource:** đọc `data/seed.json` bằng `Resource`, in số dòng. Thử thêm `resource.getFile()` và giải thích vì sao cách này sẽ lỗi khi đóng gói thành jar.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Cách nạp file properties và tiêm giá trị, kể cả khi thiếu key.
- Thứ tự ưu tiên giữa file, biến môi trường và `-D`.
- Khác biệt giữa `${...}` và `#{...}`.
- Cách bật profile và thời điểm phải bật.
- `@Conditional` hoạt động thế nào và liên quan gì tới `@Profile` và Spring Boot.
