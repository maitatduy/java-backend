# 3. Properties

## Mục lục

1. [Biến tự định nghĩa](#31-biến-tự-định-nghĩa)
2. [Biến có sẵn](#32-biến-có-sẵn)
3. [Ghi đè bằng dòng lệnh](#33-ghi-đè-bằng-dòng-lệnh)
4. [Properties cấu hình plugin](#34-properties-cấu-hình-plugin)
5. [Phiên bản Java: source, target và release](#35-phiên-bản-java-source-target-và-release)
6. [Encoding](#36-encoding)
7. [Thứ tự ưu tiên](#37-thứ-tự-ưu-tiên)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Biến tự định nghĩa

Khai báo trong `properties`, dùng bằng `${tên}`:

```xml
<properties>
    <spring.version>6.2.19</spring.version>
    <jackson.version>2.17.2</jackson.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
    </dependency>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-jdbc</artifactId>
        <version>${spring.version}</version>
    </dependency>
</dependencies>
```

Lợi ích: nhiều thư viện cùng họ luôn cùng phiên bản, nâng cấp chỉ sửa **một chỗ**.

Quy ước đặt tên: `tên-thư-viện.version`, chữ thường, phân cách bằng dấu chấm.

Biến chưa khai báo **không được thay** mà giữ nguyên chuỗi `${...}`. Gõ sai tên biến trong `version` sẽ báo:

```text
[ERROR] 'dependencies.dependency.version' for org.apache.commons:commons-lang3:jar must be a valid version but is '${lang.verison}'.
```

Ở chỗ khác như đường dẫn, chuỗi `${...}` sai có thể lọt qua mà không báo gì. Kiểm tra chính tả kỹ.

---

## 3.2 Biến có sẵn

| Nhóm | Ví dụ | Giá trị |
|---|---|---|
| `project.*` | `${project.version}` | Phiên bản dự án |
| | `${project.artifactId}` | `artifactId` |
| | `${project.basedir}` | Thư mục chứa `pom.xml` |
| | `${project.build.directory}` | Thư mục `target` |
| | `${project.build.finalName}` | Tên file sản phẩm, như `mini-1.0-SNAPSHOT` |
| `settings.*` | `${settings.localRepository}` | Đường dẫn local repository |
| `env.*` | `${env.JAVA_HOME}` | Biến môi trường |
| System properties của Java | `${java.version}`, `${user.home}`, `${os.name}` | Thông tin JVM, hệ điều hành |
| Mọi thẻ trong POM | `${project.parent.version}` | Theo đường dẫn thẻ |

`${project.version}` dùng rất nhiều trong multi-module, để các module cùng dự án trỏ tới nhau cùng phiên bản.

Kiểm tra giá trị một biểu thức:

```text
mvn help:evaluate -Dexpression=project.build.finalName -q -DforceStdout
mini-1.0-SNAPSHOT
```

---

## 3.3 Ghi đè bằng dòng lệnh

Mọi property có thể truyền hoặc ghi đè bằng `-D`:

```text
mvn package -DskipTests
mvn package -Dspring.version=6.2.20
mvn exec:java -Dexec.mainClass=com.backend.App
```

`-D` có ưu tiên **cao hơn** giá trị trong `properties` của POM. Tiện để thử nhanh, nhưng đừng để build phụ thuộc vào việc nhớ gõ `-D`: giá trị chuẩn phải nằm trong POM.

Có thể ghi sẵn tham số mặc định cho dự án trong file `.mvn/maven.config`:

```text
-T 1C
--batch-mode
```

---

## 3.4 Properties cấu hình plugin

Nhiều plugin đọc cấu hình từ property có tên quy ước. Đây là lý do khai báo `maven.compiler.release` trong `properties` lại cấu hình được trình biên dịch:

| Property | Plugin đọc | Ý nghĩa |
|---|---|---|
| `maven.compiler.release` | compiler | Phiên bản Java đích |
| `maven.compiler.source`, `maven.compiler.target` | compiler | Cách cũ, xem mục 3.5 |
| `project.build.sourceEncoding` | compiler, resources | Encoding đọc mã nguồn |
| `skipTests` | surefire | Bỏ chạy test |
| `maven.test.skip` | compiler, surefire | Bỏ cả biên dịch test |
| `exec.mainClass` | exec | Class chứa `main` |

Tài liệu mỗi plugin ghi rõ **User Property** của từng tham số. Ví dụ tham số `release` của compiler có user property là `maven.compiler.release`.

---

## 3.5 Phiên bản Java: source, target và release

Không khai báo gì, `maven-compiler-plugin` 3.13.0 mặc định biên dịch cho **Java 8**:

```text
[INFO] Compiling 1 source file with javac [debug target 1.8] to target\classes
[WARNING] bootstrap class path not set in conjunction with -source 8
```

Hai cách khai báo:

```xml
<!-- Cách cũ -->
<maven.compiler.source>17</maven.compiler.source>
<maven.compiler.target>17</maven.compiler.target>

<!-- Cách nên dùng, từ Java 9 -->
<maven.compiler.release>17</maven.compiler.release>
```

| | `source` và `target` | `release` |
|---|---|---|
| Kiểm tra cú pháp | Có | Có |
| Kiểm tra **API** của thư viện chuẩn | **Không** | **Có** |

Ví dụ đã chạy thử với JDK 17, đặt Java 8, code gọi `"a".repeat(2)` là API có từ Java 11:

| Cấu hình | Kết quả biên dịch |
|---|---|
| `source` và `target` là `1.8` | **Thành công**, nhưng chạy trên Java 8 sẽ lỗi `NoSuchMethodError` |
| `release` là `8` | Lỗi ngay: `cannot find symbol` |

Kết luận: luôn dùng **`maven.compiler.release`**. Spring Boot parent đặt sẵn thông qua property `java.version`.

---

## 3.6 Encoding

```xml
<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
<project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
```

Thiếu dòng đầu, trên Windows Maven dùng encoding hệ thống `Cp1252` và cảnh báo:

```text
[WARNING] File encoding has not been set, using platform encoding windows-1252, i.e. build is platform dependent!
[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources, i.e. build is platform dependent!
```

Hậu quả: chuỗi tiếng Việt trong code hoặc file `.properties` bị lỗi font, build trên Windows và Linux cho kết quả khác nhau. **Luôn khai báo UTF-8.**

---

## 3.7 Thứ tự ưu tiên

Cùng một property được đặt ở nhiều nơi, giá trị thắng theo thứ tự từ cao xuống thấp:

```text
1. -D trên dòng lệnh
2. properties trong profile đang bật
3. properties trong pom.xml của dự án
4. properties trong parent POM
5. Giá trị mặc định của plugin
```

Ví dụ: parent đặt `java.version` là 17, dự án con đặt 21, thì dự án con biên dịch cho 21. Gõ thêm `-Djava.version=17` thì lại thành 17.

---

## 3.8 Câu hỏi ôn tập

1. Vì sao nên đưa phiên bản thư viện vào `properties`?
2. Dùng biến chưa khai báo thì chuyện gì xảy ra?
3. Kể năm biến có sẵn và giá trị của chúng.
4. Kiểm tra giá trị một biểu thức Maven bằng lệnh nào?
5. Vì sao khai báo `maven.compiler.release` trong `properties` lại cấu hình được plugin compiler?
6. Không khai báo phiên bản Java, Maven biên dịch cho bản nào?
7. `release` an toàn hơn `source` và `target` ở điểm nào? Cho ví dụ.
8. Thiếu `project.build.sourceEncoding` gây hậu quả gì?
9. Thứ tự ưu tiên của property là gì?
