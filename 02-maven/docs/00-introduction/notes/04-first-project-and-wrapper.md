# 4. Dự án đầu tiên và Maven Wrapper

## Mục lục

1. [Tạo dự án bằng archetype](#41-tạo-dự-án-bằng-archetype)
2. [Tự viết pom.xml tối thiểu](#42-tự-viết-pomxml-tối-thiểu)
3. [Build dự án](#43-build-dự-án)
4. [Đọc log build](#44-đọc-log-build)
5. [Chạy chương trình](#45-chạy-chương-trình)
6. [Maven Wrapper](#46-maven-wrapper)
7. [Các lệnh dùng hằng ngày](#47-các-lệnh-dùng-hằng-ngày)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Tạo dự án bằng archetype

**Archetype** là mẫu dự án. Tạo dự án Java đơn giản:

```text
mvn archetype:generate -DgroupId=com.backend -DartifactId=demo ^
    -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 ^
    -DinteractiveMode=false
```

Dấu `^` là xuống dòng trong `cmd` của Windows. Trên Linux, macOS, Git Bash dùng `\`. Trong PowerShell nên viết trên một dòng và đặt tham số `-D...` trong dấu nháy.

Kết quả:

```text
demo/
├── .mvn/
├── pom.xml
└── src/
    ├── main/java/com/backend/App.java
    └── test/java/com/backend/AppTest.java
```

Archetype `quickstart` 1.5 sinh sẵn `maven.compiler.release` bằng 17, JUnit 5 và khóa phiên bản mọi plugin.

Cách khác thường dùng hơn trong thực tế:

- IntelliJ: New Project, chọn **Maven** ở Build system.
- Spring Boot: `start.spring.io`, chọn Project là **Maven**.

---

## 4.2 Tự viết pom.xml tối thiểu

Hiểu `pom.xml` bằng cách tự viết bản tối thiểu:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.backend</groupId>
    <artifactId>demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.release>17</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
```

| Phần | Ý nghĩa |
|---|---|
| `modelVersion` | Luôn là `4.0.0` với Maven 3 |
| `groupId`, `artifactId`, `version` | **Tọa độ** của dự án, bắt buộc |
| `maven.compiler.release` | Biên dịch cho Java 17 |
| `project.build.sourceEncoding` | Đọc mã nguồn bằng UTF-8, tránh lỗi tiếng Việt và cảnh báo encoding |

Chỉ vậy là đủ để build. Mọi thứ còn lại lấy từ quy ước. Chi tiết từng thẻ ở phần 01-pom-basics.

---

## 4.3 Build dự án

Đứng ở thư mục chứa `pom.xml`:

```text
mvn package
```

Lần đầu Maven tải rất nhiều file: plugin, thư viện. Các lần sau dùng lại từ `~/.m2/repository`, nhanh hơn nhiều.

Kết quả: `target/demo-1.0-SNAPSHOT.jar`.

Chạy ở thư mục không có `pom.xml` sẽ báo:

```text
[ERROR] The goal you specified requires a project to execute but there is no POM in this directory
```

---

## 4.4 Đọc log build

Log của `mvn package` trên một dự án có test:

```text
[INFO] --------------------------< com.backend:mini >--------------------------
[INFO] Building mini 1.0-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] --- resources:3.3.1:resources (default-resources) @ mini ---
[INFO] --- compiler:3.13.0:compile (default-compile) @ mini ---
[INFO] --- resources:3.3.1:testResources (default-testResources) @ mini ---
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ mini ---
[INFO] --- surefire:3.2.5:test (default-test) @ mini ---
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] --- jar:3.4.1:jar (default-jar) @ mini ---
[INFO] Building jar: ...\target\mini-1.0-SNAPSHOT.jar
[INFO] BUILD SUCCESS
```

Mỗi dòng `---` là một **goal của plugin** đang chạy, đọc theo mẫu:

```text
compiler : 3.13.0 : compile   (default-compile)   @ mini
plugin     version   goal      execution id         module
```

Thứ tự trong log chính là thứ tự vòng đời: tài nguyên, biên dịch, tài nguyên test, biên dịch test, chạy test, đóng gói.

Khi lỗi, Maven in `BUILD FAILURE` và dòng `[ERROR]` chỉ rõ goal nào hỏng:

```text
[ERROR] .../Bad.java:[1,49] incompatible types: java.lang.String cannot be converted to int
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0
```

Đọc lỗi **từ dòng `[ERROR]` đầu tiên**, không phải dòng cuối. Thêm `-e` để in stack trace, `-X` để in log debug.

---

## 4.5 Chạy chương trình

Jar mặc định của Maven **không chạy trực tiếp** được:

```text
java -jar target/demo-1.0-SNAPSHOT.jar
no main manifest attribute, in target/demo-1.0-SNAPSHOT.jar
```

Lý do: jar không ghi class nào chứa `main`, và **không chứa thư viện** phụ thuộc.

Các cách chạy:

| Cách | Lệnh |
|---|---|
| Classpath thủ công, dự án không có thư viện | `java -cp target/classes com.backend.App` |
| Plugin exec | `mvn exec:java -Dexec.mainClass=com.backend.App` |
| Trong IDE | Bấm Run cạnh method `main` |
| Fat jar | Cấu hình `maven-shade-plugin` hoặc Spring Boot plugin, rồi `java -jar`, xem phần 05-plugins |

Nếu dự án có thư viện, chạy bằng `java -cp target/classes` sẽ lỗi `NoClassDefFoundError` vì thư viện không nằm trên classpath. `exec:java` tự thêm thư viện vào classpath.

---

## 4.6 Maven Wrapper

Vấn đề: mỗi người cài một bản Maven khác nhau, máy CI cũng vậy. Build chạy trên máy này mà lỗi trên máy khác.

**Maven Wrapper** là script đi kèm dự án, tự tải đúng bản Maven được chỉ định:

```text
mvn wrapper:wrapper
```

Sinh ra:

```text
demo/
├── mvnw                                   script cho Linux, macOS, Git Bash
├── mvnw.cmd                               script cho Windows
└── .mvn/wrapper/maven-wrapper.properties
```

```properties
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.9/apache-maven-3.9.9-bin.zip
```

Dùng `mvnw` thay cho `mvn`:

```text
./mvnw package          Linux, macOS, Git Bash
mvnw.cmd package        Windows cmd
.\mvnw package          PowerShell
```

Lần đầu wrapper tải Maven về `~/.m2/wrapper/dists`, các lần sau dùng lại.

| | `mvn` | `mvnw` |
|---|---|---|
| Cần cài Maven | Có | **Không**, chỉ cần JDK |
| Phiên bản | Bản cài trên máy | Bản ghi trong dự án |
| Commit vào git | | Có, commit cả `mvnw`, `mvnw.cmd`, thư mục `.mvn` |

Dự án Spring Boot tạo từ `start.spring.io` luôn có sẵn wrapper. Trên Linux nhớ cấp quyền chạy: `chmod +x mvnw`.

---

## 4.7 Các lệnh dùng hằng ngày

| Lệnh | Làm gì |
|---|---|
| `mvn compile` | Biên dịch code chính |
| `mvn test` | Biên dịch và chạy test |
| `mvn package` | Đóng gói jar, đã gồm test |
| `mvn clean package` | Xóa `target` rồi đóng gói lại từ đầu |
| `mvn install` | Đóng gói rồi cài vào `~/.m2/repository` cho dự án khác dùng |
| `mvn package -DskipTests` | Đóng gói, bỏ qua chạy test |
| `mvn -q package` | Chỉ in lỗi, im lặng |
| `mvn -o package` | Chế độ offline, không lên mạng |
| `mvn -U package` | Bắt buộc kiểm tra lại bản mới của SNAPSHOT và lỗi tải đã lưu |
| `mvn dependency:tree` | Xem cây phụ thuộc |
| `mvn help:effective-pom` | Xem POM đầy đủ sau khi gộp mọi thứ |

Gõ sai tên phase, Maven liệt kê mọi phase hợp lệ:

```text
mvn pakage
[ERROR] Unknown lifecycle phase "pakage". ... Available lifecycle phases are: pre-clean, clean, ...
```

---

## 4.8 Câu hỏi ôn tập

1. Archetype là gì? Tạo dự án Maven bằng những cách nào?
2. Viết `pom.xml` tối thiểu. Vì sao nên khai báo `project.build.sourceEncoding`?
3. Đọc dòng log `--- compiler:3.13.0:compile (default-compile) @ mini ---`.
4. Vì sao `java -jar` với jar mặc định báo `no main manifest attribute`?
5. Chạy chương trình có thư viện phụ thuộc bằng những cách nào?
6. Maven Wrapper giải quyết vấn đề gì? Cần commit những file nào?
7. `mvn package` và `mvn clean package` khác nhau thế nào?
