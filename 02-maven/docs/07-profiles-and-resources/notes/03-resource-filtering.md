# 3. Resource filtering

## Mục lục

1. [Filtering là gì](#31-filtering-là-gì)
2. [Bật filtering](#32-bật-filtering)
3. [Biến dùng được và thứ tự ưu tiên](#33-biến-dùng-được-và-thứ-tự-ưu-tiên)
4. [File filter](#34-file-filter)
5. [File nhị phân bị hỏng](#35-file-nhị-phân-bị-hỏng)
6. [Tách thư mục lọc và không lọc](#36-tách-thư-mục-lọc-và-không-lọc)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Filtering là gì

**Resource filtering** là việc thay các biến `${...}` trong file resources bằng **giá trị lúc build**, khi chép từ `src/main/resources` sang `target/classes`.

```text
src/main/resources/app.properties          target/classes/app.properties
env=${app.env}                       ->    env=prod
version=${project.version}           ->    version=1.0
```

Ứng dụng phổ biến:

- Đưa **phiên bản** và **thời điểm build** vào ứng dụng, hiển thị ở trang giới thiệu hay endpoint `/info`.
- Đưa giá trị khác nhau theo profile vào file cấu hình.

---

## 3.2 Bật filtering

Mặc định filtering **tắt**. Bật trong `build`, `resources`:

```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
</build>
```

Với `testResources` thì khai báo tương tự trong `build`, `testResources`.

Kết quả thật với file nguồn:

```text
env=${app.env}
url=${db.url}
version=${project.version}
at=@app.env@
name=${project.artifactId}
```

Chạy `mvn process-resources -Pprod`:

```text
env=prod
url=jdbc:postgresql://db/prod
version=1.0
at=prod
name=prof
```

Maven mặc định nhận **cả hai** cú pháp `${...}` và `@...@`.

---

## 3.3 Biến dùng được và thứ tự ưu tiên

| Nguồn | Ví dụ |
|---|---|
| Thuộc tính dự án | `${project.version}`, `${project.artifactId}`, `${project.name}` |
| `properties` của POM và profile | `${app.env}` |
| System property từ `-D` | `-Dapp.env=cli` |
| Biến môi trường | `${env.HOME}` |
| File filter | Mục 3.4 |
| Thời điểm build | `${maven.build.timestamp}`, định dạng qua property `maven.build.timestamp.format` |

Thứ tự ưu tiên, kết quả thật:

```text
mvn process-resources -Dapp.env=cli     ->  env=cli        -D thắng properties
POM có db.url, file filter cũng có     ->  url của POM    properties thắng file filter
```

Biến không tồn tại thì **giữ nguyên** chữ, không báo lỗi:

```text
x=${not.defined}      ->      x=${not.defined}
```

Gõ sai tên biến vì thế rất khó phát hiện: kiểm tra file trong `target/classes` sau khi build.

---

## 3.4 File filter

Đặt giá trị trong file `.properties` riêng thay vì POM:

```xml
<build>
    <filters>
        <filter>src/main/filters/${app.env}.properties</filter>
    </filters>
</build>
```

```text
src/main/filters/
├── dev.properties       mail.host=smtp.dev
└── prod.properties      mail.host=smtp.company.com
```

Kết quả thật: `mail=${mail.host}` thành `mail=smtp.dev`.

Cách này gọn khi có nhiều giá trị, nhưng nhớ: giá trị trong POM thắng file filter, nên đừng khai báo trùng tên ở hai nơi.

---

## 3.5 File nhị phân bị hỏng

Filtering đọc file như **văn bản** theo encoding. File nhị phân như keystore, font, file Excel sẽ bị hỏng hoặc gây lỗi. Kết quả thật với `keystore.p12`:

```text
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-resources-plugin:3.3.1:resources (default-resources)
on project prof: filtering ...\keystore.p12 to ...\target\classes\keystore.p12 failed with MalformedInputException: Input length = 1
```

Resources plugin bỏ qua sẵn đuôi `jpg`, `jpeg`, `gif`, `bmp`, `png`: file `logo.png` được chép nguyên vẹn. Các đuôi khác phải tự khai báo:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <version>3.3.1</version>
    <configuration>
        <nonFilteredFileExtensions>
            <nonFilteredFileExtension>p12</nonFilteredFileExtension>
            <nonFilteredFileExtension>jks</nonFilteredFileExtension>
            <nonFilteredFileExtension>ttf</nonFilteredFileExtension>
            <nonFilteredFileExtension>xlsx</nonFilteredFileExtension>
        </nonFilteredFileExtensions>
    </configuration>
</plugin>
```

Kết quả thật sau khi thêm `p12`: file trong `target/classes` giống hệt file gốc.

---

## 3.6 Tách thư mục lọc và không lọc

Cách gọn và an toàn nhất: chỉ lọc đúng những file cần.

```xml
<resources>
    <resource>
        <directory>src/main/resources</directory>
        <filtering>true</filtering>
        <includes>
            <include>application*.properties</include>
            <include>version.txt</include>
        </includes>
    </resource>
    <resource>
        <directory>src/main/resources</directory>
        <filtering>false</filtering>
        <excludes>
            <exclude>application*.properties</exclude>
            <exclude>version.txt</exclude>
        </excludes>
    </resource>
</resources>
```

Khối thứ nhất lọc file cấu hình, khối thứ hai chép nguyên các file còn lại. Đây chính là cách `spring-boot-starter-parent` cấu hình sẵn, xem ghi chú 4.

Một bẫy khác: file chứa `${...}` với nghĩa riêng, ví dụ template của Thymeleaf, script shell, cấu hình Logback dùng `${LOG_PATH}`. Lọc nhầm các file này, Maven thay mất biến nếu có property trùng tên. Hãy loại chúng khỏi filtering.

---

## 3.7 Câu hỏi ôn tập

1. Resource filtering là gì? Kể hai ứng dụng.
2. Bật filtering cho resources và test resources thế nào?
3. Maven mặc định nhận những cú pháp biến nào?
4. Kể các nguồn giá trị và thứ tự ưu tiên giữa `-D`, `properties`, file filter.
5. Biến không tồn tại thì kết quả thế nào?
6. Vì sao filtering làm hỏng file nhị phân? Sửa thế nào?
7. Viết cấu hình chỉ lọc `application*.properties`, chép nguyên các file khác.
8. Vì sao lọc nhầm cấu hình Logback có thể gây lỗi?
