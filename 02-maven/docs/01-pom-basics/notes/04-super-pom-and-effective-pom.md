# 4. Super POM và effective POM

## Mục lục

1. [Super POM](#41-super-pom)
2. [Kế thừa POM](#42-kế-thừa-pom)
3. [Effective POM](#43-effective-pom)
4. [Đọc effective POM](#44-đọc-effective-pom)
5. [Các lệnh help hữu ích](#45-các-lệnh-help-hữu-ích)
6. [Lỗi kiểm tra POM](#46-lỗi-kiểm-tra-pom)
7. [Spring Boot parent](#47-spring-boot-parent)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Super POM

`pom.xml` tối thiểu chỉ có bốn dòng, vậy Maven lấy thư mục `src/main/java`, kho Maven Central, phiên bản plugin ở đâu?

Từ **Super POM**: POM gốc nằm sẵn trong Maven, mọi dự án **ngầm kế thừa**. Super POM khai báo:

| Super POM đặt | Giá trị |
|---|---|
| Kho mặc định | `central`: `https://repo.maven.apache.org/maven2` |
| Thư mục nguồn, test, resources | `src/main/java`, `src/test/java`, `src/main/resources` |
| Thư mục build | `target`, `target/classes`, `target/test-classes` |
| Tên sản phẩm | `${project.artifactId}-${project.version}` |
| Phiên bản plugin mặc định | Ví dụ với Maven 3.9.9: clean 3.2.0, resources 3.3.1, compiler 3.13.0, surefire 3.2.5, jar 3.4.1, install 3.1.2 |

Phiên bản plugin mặc định **thay đổi theo phiên bản Maven**. Vì vậy dự án nghiêm túc nên tự khóa phiên bản plugin, xem phần 05-plugins.

---

## 4.2 Kế thừa POM

```text
Super POM                           ngầm định, luôn có
   └── spring-boot-starter-parent   nếu khai báo <parent>
          └── pom.xml của bạn
```

Dự án con nhận từ cha:

| Được kế thừa | Không được kế thừa |
|---|---|
| `groupId`, `version` | `artifactId` |
| `properties` | `name` |
| `dependencies` | `prerequisites` |
| `dependencyManagement`, `pluginManagement` | `profiles`, nhưng tác dụng của profile đang bật ở cha vẫn có |
| `build`, `plugins`, `repositories` | |

Dự án con có thể **ghi đè**: khai báo lại property, phụ thuộc, cấu hình plugin. Giá trị gần nhất thắng.

Kế thừa từ parent tự viết học ở phần 06-multi-module.

---

## 4.3 Effective POM

**Effective POM** là POM **cuối cùng** Maven thực sự dùng, sau khi gộp:

```text
Super POM + các parent + pom.xml + profile đang bật + property thay thế
= Effective POM
```

Xem bằng:

```text
mvn help:effective-pom
mvn help:effective-pom -Doutput=effective-pom.xml
```

Trong IntelliJ: chuột phải `pom.xml`, Maven, **Show Effective POM**.

Dùng khi:

- Không biết một phiên bản thư viện hay plugin đến từ đâu.
- Cấu hình ghi đè không có tác dụng.
- Muốn biết profile có thực sự được bật không.

---

## 4.4 Đọc effective POM

Một đoạn effective POM của dự án bốn dòng:

```xml
<repositories>
  <repository>
    <id>central</id>
    <name>Central Repository</name>
    <url>https://repo.maven.apache.org/maven2</url>
  </repository>
</repositories>
<build>
  <sourceDirectory>...\mini\src\main\java</sourceDirectory>
  <outputDirectory>...\mini\target\classes</outputDirectory>
  <directory>...\mini\target</directory>
  <finalName>mini-1.0-SNAPSHOT</finalName>
  <plugins>
    <plugin>
      <artifactId>maven-compiler-plugin</artifactId>
      <version>3.13.0</version>
      ...
```

Lưu ý:

- Mọi `${...}` đã được thay bằng giá trị thật, đường dẫn đã thành tuyệt đối.
- Effective POM của dự án Spring Boot dài hàng nghìn dòng vì chứa toàn bộ `dependencyManagement` của Spring Boot.
- Tìm nhanh bằng Ctrl F theo `artifactId` cần kiểm tra.

---

## 4.5 Các lệnh help hữu ích

Plugin `maven-help-plugin` có sẵn, không cần khai báo:

| Lệnh | Cho biết |
|---|---|
| `mvn help:effective-pom` | POM cuối cùng |
| `mvn help:evaluate -Dexpression=project.version -q -DforceStdout` | Giá trị một biểu thức, tiện cho script |
| `mvn help:active-profiles` | Profile đang bật |
| `mvn help:effective-settings` | `settings.xml` cuối cùng, mật khẩu được ẩn |
| `mvn help:describe -Dplugin=compiler` | Các goal của plugin |
| `mvn help:describe -Dplugin=compiler -Dgoal=compile -Ddetail` | Mọi tham số của goal và user property tương ứng |
| `mvn help:system` | Biến môi trường và system properties |

Ví dụ dùng trong script CI để lấy phiên bản:

```text
VERSION=$(mvn help:evaluate -Dexpression=project.version -q -DforceStdout)
```

---

## 4.6 Lỗi kiểm tra POM

Maven kiểm tra POM trước khi làm bất cứ gì. Lỗi thường gặp:

| Thông báo | Nguyên nhân |
|---|---|
| `'version' is missing.` | Thiếu `version` và không có parent |
| `'artifactId' with value 'Mini App' does not match a valid id pattern.` | Có dấu cách hoặc ký tự lạ |
| `Malformed POM ... Unrecognised tag: 'foo'` | Gõ sai tên thẻ hoặc đặt thẻ sai chỗ |
| `'dependencies.dependency.version' for ... is missing.` | Phụ thuộc thiếu phiên bản mà không có `dependencyManagement` |
| `'dependencies.dependency.(groupId:artifactId:type:classifier)' must be unique ... duplicate declaration` | Khai báo trùng một phụ thuộc hai lần, chỉ là cảnh báo |
| `Non-parseable POM` | XML hỏng: thiếu thẻ đóng, ký tự `&` chưa thoát |

Ví dụ thật:

```text
[ERROR] Some problems were encountered while processing the POMs:
[FATAL] 'version' is missing. @ line 1, column 52
```

Lỗi luôn kèm **số dòng và cột**. Một số lỗi chỉ là `[WARNING]` như khai báo trùng phụ thuộc. Đừng bỏ qua cảnh báo: Maven ghi rõ chúng có thể thành lỗi ở phiên bản sau.

---

## 4.7 Spring Boot parent

`pom.xml` của dự án Spring Boot tạo từ `start.spring.io`:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
</parent>

<properties>
    <java.version>17</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

Parent này cho sẵn:

- `java.version` rồi tự đặt `maven.compiler.release` theo nó.
- Encoding UTF-8.
- `dependencyManagement` cho hàng trăm thư viện, nên phụ thuộc **không cần ghi `version`**.
- Phiên bản và cấu hình hợp lý cho các plugin.
- Lọc resources với `@...@` cho `application.properties`.

`relativePath` rỗng nghĩa là không tìm parent trong thư mục cha mà tải từ kho.

---

## 4.8 Câu hỏi ôn tập

1. Super POM là gì? Nó khai báo những gì?
2. Vì sao phiên bản plugin mặc định thay đổi khi đổi phiên bản Maven?
3. Dự án con kế thừa và không kế thừa những gì từ parent?
4. Effective POM là gì? Xem bằng cách nào? Dùng khi nào?
5. Lấy phiên bản dự án trong script bằng lệnh nào?
6. Kể bốn lỗi kiểm tra POM và nguyên nhân.
7. Vì sao trong dự án Spring Boot các phụ thuộc không cần ghi `version`?
