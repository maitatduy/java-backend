# 4. settings.xml

## Mục lục

1. [settings.xml là gì](#41-settingsxml-là-gì)
2. [Hai vị trí và thứ tự gộp](#42-hai-vị-trí-và-thứ-tự-gộp)
3. [Cấu trúc tổng thể](#43-cấu-trúc-tổng-thể)
4. [servers: tài khoản kho](#44-servers-tài-khoản-kho)
5. [profiles và activeProfiles](#45-profiles-và-activeprofiles)
6. [proxies](#46-proxies)
7. [Mã hóa mật khẩu](#47-mã-hóa-mật-khẩu)
8. [settings.xml trong CI](#48-settingsxml-trong-ci)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 settings.xml là gì

`pom.xml` mô tả **dự án**, đi theo mã nguồn vào git.

`settings.xml` mô tả **môi trường của người chạy Maven**, nằm trên từng máy, **không** commit vào git:

| Để ở `settings.xml` | Lý do |
|---|---|
| Mật khẩu, token của kho | Bí mật, không được lọt vào git |
| Mirror tới Nexus công ty | Thuộc hạ tầng, không thuộc dự án |
| Proxy mạng | Mỗi văn phòng mỗi khác |
| Vị trí local repository | Mỗi máy mỗi khác |

---

## 4.2 Hai vị trí và thứ tự gộp

| File | Phạm vi |
|---|---|
| `${maven.home}/conf/settings.xml` | Toàn cục, mọi người dùng trên máy. Chứa mirror chặn HTTP |
| `~/.m2/settings.xml` | Người dùng. **Không có sẵn**, tự tạo khi cần |

Hai file được **gộp**, file người dùng ưu tiên hơn khi trùng.

Chỉ định file khác bằng dòng lệnh:

```text
mvn -s ci-settings.xml deploy           thay file người dùng
mvn -gs global-settings.xml package     thay file toàn cục
```

Xem kết quả gộp cuối cùng, mật khẩu được ẩn:

```text
mvn help:effective-settings
```

Không sửa file trong thư mục cài đặt Maven: lần nâng cấp Maven sau sẽ mất. Tạo `~/.m2/settings.xml` thay vào đó.

---

## 4.3 Cấu trúc tổng thể

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 https://maven.apache.org/xsd/settings-1.2.0.xsd">

    <localRepository>D:/maven-repo</localRepository>
    <offline>false</offline>

    <servers>...</servers>
    <mirrors>...</mirrors>
    <proxies>...</proxies>
    <profiles>...</profiles>
    <activeProfiles>...</activeProfiles>
</settings>
```

| Thẻ | Dùng để |
|---|---|
| `localRepository` | Đổi vị trí local repository |
| `offline` | Mặc định chạy offline |
| `servers` | Tài khoản đăng nhập kho |
| `mirrors` | Chuyển hướng kho, ghi chú 3 |
| `proxies` | Proxy HTTP |
| `profiles`, `activeProfiles` | Thêm kho, property theo máy |

---

## 4.4 servers: tài khoản kho

Kho nội bộ thường cần đăng nhập để tải và để `deploy`:

```xml
<servers>
    <server>
        <id>company-nexus</id>
        <username>an.nguyen</username>
        <password>{mã hóa}</password>
    </server>
    <server>
        <id>company-releases</id>
        <username>ci-bot</username>
        <password>${env.NEXUS_PASSWORD}</password>
    </server>
</servers>
```

`id` của `server` phải **trùng đúng** `id` của:

- `mirror` trong `settings.xml`, hoặc
- `repository` trong `pom.xml`, hoặc
- kho trong `distributionManagement` khi `deploy`.

Sai `id` là lỗi rất hay gặp, biểu hiện bằng mã lỗi HTTP:

| Mã | Nghĩa |
|---|---|
| `401 Unauthorized` | Không gửi tài khoản, thường do sai `id`, hoặc sai mật khẩu |
| `403 Forbidden` | Đăng nhập được nhưng không có quyền, hoặc đẩy lại bản release đã có |
| `404 Not Found` | Sai URL hoặc artifact không tồn tại |

`${env.NEXUS_PASSWORD}` đọc mật khẩu từ biến môi trường, tiện cho CI.

---

## 4.5 profiles và activeProfiles

Thêm kho cho mọi dự án trên máy mà không sửa từng `pom.xml`:

```xml
<profiles>
    <profile>
        <id>company</id>
        <repositories>
            <repository>
                <id>company-nexus</id>
                <url>https://nexus.company.vn/repository/maven-public/</url>
                <snapshots><enabled>true</enabled></snapshots>
            </repository>
        </repositories>
        <properties>
            <sonar.host.url>https://sonar.company.vn</sonar.host.url>
        </properties>
    </profile>
</profiles>

<activeProfiles>
    <activeProfile>company</activeProfile>
</activeProfiles>
```

Profile trong `settings.xml` chỉ chứa được `repositories`, `pluginRepositories`, `properties` và `activation`. Không chứa được `dependencies` hay `build`. Profile học kỹ ở phần 07.

---

## 4.6 proxies

Mạng công ty bắt đi qua proxy:

```xml
<proxies>
    <proxy>
        <id>office</id>
        <active>true</active>
        <protocol>https</protocol>
        <host>proxy.company.vn</host>
        <port>8080</port>
        <username>an.nguyen</username>
        <password>{mã hóa}</password>
        <nonProxyHosts>localhost|*.company.vn</nonProxyHosts>
    </proxy>
</proxies>
```

Biểu hiện khi thiếu proxy: build treo lâu ở `Downloading from central` rồi báo `Connect timed out` hoặc `Connection refused`.

---

## 4.7 Mã hóa mật khẩu

Không để mật khẩu dạng chữ thường trong `settings.xml`:

```text
1. mvn --encrypt-master-password <mật khẩu chủ>
   -> {jSMOWnoPFgsHVpMvz5VrIt5kRbzGpI8u+9EF1iFQyJQ=}
   lưu vào ~/.m2/settings-security.xml:
   <settingsSecurity><master>{jSMOW...}</master></settingsSecurity>

2. mvn --encrypt-password <mật khẩu kho>
   -> {COQLCE6DU6GtcS5P=}
   dán vào thẻ <password> trong settings.xml
```

Cơ chế này chỉ là **làm rối**: ai có cả hai file vẫn giải mã được. Tốt hơn:

- Dùng **token** của Nexus, Artifactory thay mật khẩu tài khoản, thu hồi được khi lộ.
- Trên CI, lấy từ biến môi trường bí mật `${env.X}`.

---

## 4.8 settings.xml trong CI

Mẫu thường dùng: commit một file `ci-settings.xml` **không chứa bí mật**, mật khẩu lấy từ biến môi trường:

```xml
<settings>
    <servers>
        <server>
            <id>company-nexus</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_TOKEN}</password>
        </server>
    </servers>
    <mirrors>
        <mirror>
            <id>company-nexus</id>
            <url>https://nexus.company.vn/repository/maven-public/</url>
            <mirrorOf>*</mirrorOf>
        </mirror>
    </mirrors>
</settings>
```

```text
mvn -B -s ci-settings.xml deploy
```

`-B`, batch mode, tắt màu và thanh tiến trình tải, log CI gọn hơn. GitHub Actions có `actions/setup-java` tự sinh `settings.xml` với `server-id`, `server-username`, `server-password`.

---

## 4.9 Câu hỏi ôn tập

1. `settings.xml` khác `pom.xml` ở điểm nào? Những gì nên đặt trong `settings.xml`?
2. Hai vị trí của `settings.xml` là gì? Chỉ định file khác bằng tham số nào?
3. Xem `settings.xml` sau khi gộp bằng lệnh nào?
4. `id` của `server` phải khớp với gì? Lỗi `401` khi `deploy` thường do đâu?
5. Profile trong `settings.xml` chứa được những gì?
6. Thiếu cấu hình proxy thì biểu hiện thế nào?
7. Mã hóa mật khẩu Maven có thật sự an toàn không? Nên làm gì tốt hơn?
8. Viết `ci-settings.xml` không chứa bí mật cho máy CI.
