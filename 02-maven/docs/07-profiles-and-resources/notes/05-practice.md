# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
02-maven/practice/
├── ...
├── 06-multi-module/
└── 07-profiles-and-resources/
    ├── theory/
    │   ├── profile-basics/          prod, fast, help:active-profiles
    │   ├── activation-demo/         property, env.CI, jdk, os, file
    │   ├── filtering-demo/          ${...}, @...@, filter file, nhị phân
    │   └── boot-filtering/          Spring Boot parent, info.app.version
    └── exercises/
        ├── ex01-first-profile/
        ├── ex02-active-by-default-trap/
        ├── ex03-ci-profile/
        ├── ex04-version-endpoint/
        ├── ex05-filter-files/
        ├── ex06-binary-resources/
        ├── ex07-selective-filtering/
        ├── ex08-one-jar-many-envs/
        ├── ex09-release-profile/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `profile-basics` | Ghi chú 1 | Bật, tắt, kết hợp profile, cảnh báo khi sai tên |
| `activation-demo` | Ghi chú 2 | Mỗi cách kích hoạt một profile, `help:active-profiles` cho từng trường hợp |
| `filtering-demo` | Ghi chú 3 | `app.properties` với mọi loại biến, `keystore.p12` và `nonFilteredFileExtensions` |
| `boot-filtering` | Ghi chú 4 | `${...}` giữ nguyên, `@...@` được thay, endpoint trả phiên bản |

Class đọc file đã lọc:

```java
var props = new Properties();
try (var in = App.class.getResourceAsStream("/app.properties")) {
    props.load(in);
}
System.out.println("env = " + props.getProperty("env"));
System.out.println("version = " + props.getProperty("version"));
```

---

## 5.3 Lỗi thường gặp

| Thông báo, triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `The requested profile "prodd" could not be activated` | Sai tên profile | Sửa tên, kiểm tra bằng `help:active-profiles` |
| Profile `activeByDefault` không bật | Có profile khác tự kích hoạt | Đặt mặc định trong `properties`, hoặc dùng `!property` |
| Profile kích hoạt theo property không bật | Property đặt trong POM thay vì `-D` | Truyền bằng `-D` |
| `${app.env}` còn nguyên trong `target/classes` | Chưa bật `filtering`, sai tên biến, hoặc dự án Spring Boot | Bật filtering, sửa tên, dùng `@...@` với Spring Boot |
| `MalformedInputException` khi `process-resources` | Lọc file nhị phân | `nonFilteredFileExtensions` hoặc tách thư mục |
| Keystore, font chạy lỗi dù build thành công | File nhị phân bị biến đổi | Như trên |
| Placeholder của Spring hoặc Logback bị thay mất | Maven lọc nhầm file | Chỉ lọc file cần thiết |
| Giá trị trong file filter không có tác dụng | POM có property cùng tên | Bỏ khỏi POM hoặc đổi tên |
| Jar staging và production khác nhau | Build riêng theo profile | Một jar, cấu hình lúc chạy |
| Mật khẩu xuất hiện trong kho | Đặt trong POM | `settings.xml`, biến môi trường |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn help:active-profiles
mvn help:active-profiles -Pprod
mvn help:active-profiles -P '!jdk17' -Dfast
CI=true mvn help:active-profiles
mvn help:effective-pom -Pprod
mvn help:evaluate -Dexpression=app.env -q -DforceStdout -Pprod
mvn process-resources -Pprod
cat target/classes/app.properties
mvn process-resources -Dapp.env=cli
mvn validate -Pprodd
```

---

## 5.5 Bài tập

1. **Profile đầu tiên**: tạo profile `prod` đổi `app.env` và `db.url`. Lọc vào `app.properties`, viết class in giá trị. So sánh kết quả có và không có `-Pprod`.

2. **Bẫy activeByDefault**: profile `dev` có `activeByDefault`. Thêm một profile kích hoạt theo JDK, quan sát `dev` biến mất. Sửa bằng hai cách ở ghi chú 2.

3. **Profile cho CI**: profile `ci` tự bật khi có biến `CI`, bật JaCoCo `check`. Chạy thử với và không có biến.

4. **Phiên bản trong ứng dụng**: lọc `${project.version}` và `${maven.build.timestamp}` vào `version.txt`, in ra khi khởi động. Đổi định dạng thời gian thành `yyyy-MM-dd HH:mm`.

5. **File filter**: chuyển các giá trị môi trường từ POM sang `src/main/filters/dev.properties` và `prod.properties`, chọn file theo `${app.env}`. Giải thích vì sao để trùng tên trong POM làm file filter mất tác dụng.

6. **File nhị phân**: thêm `keystore.p12` vào resources đang lọc, đọc lỗi. Sửa bằng `nonFilteredFileExtensions`, kiểm chứng bằng so sánh nội dung hai file.

7. **Lọc chọn lọc**: dự án có `application.properties`, `logback.xml` dùng `${LOG_PATH}`, `banner.txt`, `font.ttf`. Cấu hình chỉ lọc `application.properties`.

8. **Một jar nhiều môi trường**: dự án Spring Boot đang có `-Pdev`, `-Pprod` lọc URL database vào jar. Chuyển sang một jar duy nhất, URL lấy từ biến `DB_URL` với giá trị mặc định cho dev.

9. **Profile phát hành**: profile `release` thêm `maven-source-plugin` và `maven-javadoc-plugin`. Chạy `mvn package` và `mvn package -Prelease`, so sánh thư mục `target`.

10. **Tìm bug**: cấu hình sau có năm vấn đề, hãy tìm và sửa:

```xml
<properties>
    <fast>true</fast>
</properties>
<profiles>
    <profile>
        <id>local</id>
        <activation><activeByDefault>true</activeByDefault></activation>
        <properties><db.url>jdbc:h2:mem:local</db.url></properties>
    </profile>
    <profile>
        <id>prod</id>
        <properties>
            <db.url>jdbc:postgresql://db/prod</db.url>
            <db.password>Prod@2026</db.password>
        </properties>
    </profile>
    <profile>
        <id>skip</id>
        <activation><property><name>fast</name></property></activation>
        <properties><skipTests>true</skipTests></properties>
    </profile>
    <profile>
        <id>java21</id>
        <activation><jdk>[21,)</jdk></activation>
    </profile>
</profiles>
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
</build>
```

Biết rằng dự án kế thừa `spring-boot-starter-parent`, `application.properties` có dòng `spring.datasource.url=${db.url}`, thư mục resources có `keystore.p12`, và đội build mỗi môi trường một jar.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Khai báo profile, `-P`, `-P !id`, nội dung đặt được trong profile, `help:active-profiles`.
- Kích hoạt theo mặc định, property, biến môi trường, JDK, hệ điều hành, file, `settings.xml`.
- Cái bẫy `activeByDefault` và hai cách tránh.
- Bật filtering, các nguồn biến, thứ tự ưu tiên, biến không tồn tại.
- File nhị phân và `nonFilteredFileExtensions`, lọc chọn lọc.
- Profile Maven và profile Spring, filtering `@...@` của Spring Boot, một artifact cho mọi môi trường, chỗ đặt bí mật.
