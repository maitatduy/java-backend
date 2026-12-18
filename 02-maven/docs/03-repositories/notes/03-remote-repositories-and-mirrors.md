# 3. Remote repository và mirror

## Mục lục

1. [Khai báo kho trong pom.xml](#31-khai-báo-kho-trong-pomxml)
2. [pluginRepositories](#32-pluginrepositories)
3. [Bật tắt release, snapshot và chính sách cập nhật](#33-bật-tắt-release-snapshot-và-chính-sách-cập-nhật)
4. [Mirror](#34-mirror)
5. [Cú pháp mirrorOf](#35-cú-pháp-mirrorof)
6. [Chặn kho HTTP](#36-chặn-kho-http)
7. [Nên khai báo kho ở đâu](#37-nên-khai-báo-kho-ở-đâu)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Khai báo kho trong pom.xml

Cần thư viện không có trên Maven Central, ví dụ bản milestone của Spring:

```xml
<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
    </repository>
</repositories>
```

| Thẻ | Ý nghĩa |
|---|---|
| `id` | Tên định danh, **duy nhất**. Dùng để ghép với `servers` và `mirrors` trong `settings.xml` |
| `url` | Địa chỉ gốc của kho |
| `releases`, `snapshots` | Bật tắt và chính sách cập nhật, xem mục 3.3 |

`central` vẫn luôn có từ Super POM, không cần khai báo lại. Khai báo một kho có `id` là `central` sẽ **ghi đè** kho mặc định.

---

## 3.2 pluginRepositories

Plugin được tìm ở danh sách **riêng**:

```xml
<pluginRepositories>
    <pluginRepository>
        <id>spring-milestones</id>
        <url>https://repo.spring.io/milestone</url>
    </pluginRepository>
</pluginRepositories>
```

Lỗi hay gặp: đã khai báo `repositories` nhưng plugin vẫn báo không tìm thấy, vì quên khai báo `pluginRepositories`.

---

## 3.3 Bật tắt release, snapshot và chính sách cập nhật

```xml
<repository>
    <id>company-snapshots</id>
    <url>https://nexus.company.vn/repository/maven-snapshots/</url>
    <releases>
        <enabled>false</enabled>
    </releases>
    <snapshots>
        <enabled>true</enabled>
        <updatePolicy>always</updatePolicy>
    </snapshots>
</repository>
```

| `updatePolicy` | Maven kiểm tra bản mới |
|---|---|
| `daily` | Mỗi ngày một lần. **Mặc định** |
| `always` | Mỗi lần build. Chậm hơn |
| `interval:60` | Mỗi 60 phút |
| `never` | Không bao giờ, chỉ tải khi chưa có |

Áp dụng cho SNAPSHOT, cho `maven-metadata.xml` và cho **lỗi tải đã cache**. Đó là lý do lỗi `was not found ... during a previous attempt` tự hết sau một ngày, và `-U` có tác dụng như `always` cho một lần chạy.

Tắt `snapshots` cho kho chỉ chứa release giúp Maven không hỏi kho đó những câu vô ích, build nhanh hơn.

---

## 3.4 Mirror

**Mirror** chuyển hướng yêu cầu tới một kho thay cho kho gốc. Khai báo trong `settings.xml`, **không** trong `pom.xml`:

```xml
<!-- ~/.m2/settings.xml -->
<mirrors>
    <mirror>
        <id>company-nexus</id>
        <name>Nexus công ty</name>
        <url>https://nexus.company.vn/repository/maven-public/</url>
        <mirrorOf>*</mirrorOf>
    </mirror>
</mirrors>
```

Từ giờ mọi yêu cầu, kể cả tới Maven Central, đều đi tới Nexus công ty.

Dùng khi:

- Công ty bắt buộc đi qua Nexus vì bảo mật, tốc độ.
- Mạng tới Maven Central chậm, dùng một mirror gần hơn.
- Máy CI không có internet, chỉ thấy Nexus nội bộ.

Mỗi kho gốc chỉ được một mirror phục vụ. Mirror **thay thế** kho gốc chứ không thêm vào: nếu mirror không có artifact, Maven **không** quay lại kho gốc.

---

## 3.5 Cú pháp mirrorOf

| Giá trị | Mirror cho |
|---|---|
| `*` | Mọi kho |
| `central` | Chỉ kho có `id` là `central` |
| `central,spring-milestones` | Danh sách kho theo `id` |
| `*,!company-snapshots` | Mọi kho trừ `company-snapshots` |
| `external:*` | Mọi kho không nằm trên máy, không phải `localhost` hay `file://` |
| `external:http:*` | Mọi kho bên ngoài dùng HTTP thường |

Mẫu thường dùng trong công ty: một mirror `*` trỏ tới kho group như `maven-public`, vì kho group đã gộp sẵn Central và các kho nội bộ.

---

## 3.6 Chặn kho HTTP

Từ Maven 3.8.1, `settings.xml` toàn cục có sẵn mirror này:

```xml
<mirror>
    <id>maven-default-http-blocker</id>
    <mirrorOf>external:http:*</mirrorOf>
    <url>http://0.0.0.0/</url>
    <blocked>true</blocked>
</mirror>
```

Nghĩa là mọi kho bên ngoài dùng `http://` bị **chặn**, vì tải thư viện qua HTTP không mã hóa có thể bị chèn mã độc.

Kết quả thật khi khai báo một kho `http://`:

```text
Could not transfer artifact org.apache.commons:commons-lang3:pom:7.77.0 from/to maven-default-http-blocker (http://0.0.0.0/):
Blocked mirror for repositories: [old (http://repo.example.com/maven2)]
```

Cách sửa đúng: đổi sang `https://`. Nếu kho nội bộ thật sự chỉ có HTTP, khai báo mirror riêng cho kho đó trong `settings.xml` của máy, và đề nghị bật HTTPS cho kho.

---

## 3.7 Nên khai báo kho ở đâu

| Cách | Ưu | Nhược |
|---|---|---|
| `repositories` trong `pom.xml` | Ai clone dự án cũng build được | Ràng buộc dự án vào URL cụ thể, build chậm nếu nhiều kho |
| `mirrors` và `profiles` trong `settings.xml` | Tách cấu hình hạ tầng khỏi dự án, đổi Nexus không cần sửa code | Mỗi máy phải cấu hình |

Lời khuyên:

- Thư viện mã nguồn mở công bố: **không** khai báo kho riêng, chỉ dùng Central.
- Dự án nội bộ công ty: cấu hình mirror trong `settings.xml`, chép `settings.xml` mẫu cho cả nhóm.
- Chỉ khai báo trong POM khi thật sự cần kho đặc biệt như `spring-milestones`, và xóa khi không còn cần.

---

## 3.8 Câu hỏi ôn tập

1. Khai báo một kho trong `pom.xml` cần những thẻ nào? `id` dùng để làm gì?
2. Vì sao đã khai báo `repositories` mà plugin vẫn không tìm thấy?
3. Các giá trị `updatePolicy` và mặc định là gì? Liên quan gì tới lỗi tải đã cache?
4. Mirror là gì? Khai báo ở đâu? Mirror không có artifact thì Maven có quay lại kho gốc không?
5. Giải thích `*`, `central`, `*,!x`, `external:*` trong `mirrorOf`.
6. Vì sao Maven chặn kho HTTP? Sửa lỗi `Blocked mirror for repositories` thế nào?
7. Nên khai báo kho trong `pom.xml` hay `settings.xml`? Vì sao?
