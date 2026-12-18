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

Mỗi dự án thực hành là một dự án Maven độc lập, chia hai nhóm `theory` và `exercises`:

```text
02-maven/practice/
├── ...
├── 00-introduction/
└── 01-pom-basics/
    ├── theory/
    │   ├── pom-full-structure/
    │   ├── version-demo/
    │   ├── properties-demo/
    │   ├── compiler-release-demo/
    │   └── effective-pom-demo/
    └── exercises/
        ├── ex01-describe-project/
        ├── ex02-naming/
        ├── ex03-repository-path/
        ├── ex04-snapshot-lifecycle/
        ├── ex05-version-property/
        ├── ex06-builtin-properties/
        ├── ex07-release-vs-target/
        ├── ex08-encoding/
        ├── ex09-effective-pom/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `pom-full-structure` | Ghi chú 1 | Đủ các nhóm thẻ theo thứ tự khuyến nghị, có `name`, `description`, `url` |
| `version-demo` | Ghi chú 2 | `install` bản SNAPSHOT, xem tên file trong `~/.m2`, đổi sang bản release |
| `properties-demo` | Ghi chú 3 | Biến phiên bản dùng chung, biến có sẵn, ghi đè bằng `-D` |
| `compiler-release-demo` | Ghi chú 3 | Cùng code gọi `String.repeat`, build với `source/target` 8 và `release` 8 |
| `effective-pom-demo` | Ghi chú 4 | Xuất effective POM ra file, tìm thư mục và phiên bản plugin mặc định |

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `'version' is missing` | Thiếu `version` | Thêm `version` hoặc khai báo `parent` |
| `does not match a valid id pattern` | `artifactId` có dấu cách, chữ có dấu | Chữ thường, gạch ngang |
| `Malformed POM`, `Non-parseable POM` | XML sai, thẻ lạ | Xem số dòng, cột trong thông báo |
| `dependency.version ... is missing` | Phụ thuộc không có phiên bản | Ghi phiên bản hoặc dùng parent, BOM |
| `must be a valid version but is '${...}'` | Gõ sai tên property | Sửa chính tả |
| `[debug target 1.8]`, `bootstrap class path not set` | Không khai báo phiên bản Java | `maven.compiler.release` |
| `NoSuchMethodError` khi chạy trên JVM cũ | Dùng `source/target` thay vì `release` | Dùng `release` |
| `File encoding has not been set` | Thiếu encoding | `project.build.sourceEncoding` là `UTF-8` |
| Không nhận bản SNAPSHOT mới | Maven chỉ kiểm tra mỗi ngày | `mvn -U` |
| `duplicate declaration of version` | Khai báo trùng phụ thuộc | Xóa bản trùng |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn validate
mvn help:effective-pom -Doutput=effective-pom.xml
mvn help:evaluate -Dexpression=project.version -q -DforceStdout
mvn help:evaluate -Dexpression=project.build.finalName -q -DforceStdout
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout
mvn help:evaluate -Dexpression=env.JAVA_HOME -q -DforceStdout
mvn help:describe -Dplugin=compiler -Dgoal=compile -Ddetail
mvn compile -Dmaven.compiler.release=11
mvn install
```

Với mỗi lệnh, đoán trước kết quả, rồi kiểm chứng. Sau `mvn install`, mở `~/.m2/repository/com/backend/` để xem file được cài.

---

## 5.5 Bài tập

1. **Mô tả dự án**: viết `pom.xml` đầy đủ các nhóm thẻ cho dự án `library-service`, có `name`, `description`, `url`, `licenses`. Build và quan sát dòng `Building ...` trong log.

2. **Đặt tên**: cho danh sách tọa độ sau, chỉ ra cái nào sai quy ước và sửa lại: `Shop:OrderService:1.0`, `com.shop:order_service_v2:1.0`, `com.shop:payment api:1.0`, `com.example:user-service:2.0` cho dự án thật.

3. **Đường dẫn trong kho**: không mở trình duyệt, viết đường dẫn trên Maven Central của `com.fasterxml.jackson.core:jackson-databind:2.17.2`. Kiểm chứng bằng trình duyệt.

4. **Vòng đời SNAPSHOT**: `install` dự án bản `1.0.0-SNAPSHOT`, đổi code, `install` lại. Đổi sang `1.0.0`, `install`. Liệt kê file trong `~/.m2` sau mỗi bước.

5. **Biến phiên bản**: dự án dùng `spring-context`, `spring-jdbc`, `spring-tx`. Đưa phiên bản vào một property, rồi nâng cấp bằng cách sửa một chỗ. Thử gõ sai tên property và ghi lại lỗi.

6. **Biến có sẵn**: in giá trị của `project.basedir`, `project.build.directory`, `settings.localRepository`, `java.version`, `os.name` bằng `help:evaluate`.

7. **release và target**: viết code dùng `List.of` và `String.isBlank`. Build với `source/target` 8, rồi với `release` 8, ghi lại khác biệt và giải thích.

8. **Encoding**: tạo class in chuỗi tiếng Việt. Build không khai báo encoding, xem cảnh báo. Khai báo UTF-8 và build lại.

9. **Effective POM**: xuất effective POM của một dự án Spring Boot tạo từ `start.spring.io`. Tìm phiên bản `jackson-databind`, `maven-compiler-plugin` và giá trị `maven.compiler.release`.

10. **Tìm bug**: `pom.xml` sau có sáu vấn đề, hãy tìm và sửa:

```xml
<project>
    <groupId>Backend</groupId>
    <artifactId>Order Service v2</artifactId>
    <version>[1.0,2.0)</version>
    <packaging>jar</packaging>
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <spring.version>6.2.19</spring.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.verison}</version>
        </dependency>
    </dependencies>
</project>
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Các nhóm thẻ của POM và thứ tự khuyến nghị, `modelVersion`, `packaging`.
- Tọa độ GAV, quy tắc đặt tên, đường dẫn trong kho, classifier.
- SNAPSHOT và release, semantic versioning, so sánh phiên bản.
- Property tự định nghĩa, biến có sẵn, ghi đè bằng `-D`, thứ tự ưu tiên.
- `maven.compiler.release` và vì sao an toàn hơn `source/target`, encoding.
- Super POM, kế thừa, effective POM, các lệnh `help`, lỗi kiểm tra POM.
