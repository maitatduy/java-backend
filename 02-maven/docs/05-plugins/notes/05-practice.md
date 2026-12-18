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
├── 04-build-lifecycle/
└── 05-plugins/
    ├── theory/
    │   ├── locked-plugins/          pluginManagement khóa mọi plugin
    │   ├── compiler-demo/           release, -parameters, -Xlint, Lombok
    │   ├── test-plugins-demo/       *Test, *Tests, *IT, *Check, failsafe, JaCoCo
    │   ├── manifest-lib-demo/       jar-plugin manifest và copy-dependencies
    │   ├── shade-demo/
    │   ├── assembly-demo/
    │   └── boot-repackage-demo/
    └── exercises/
        ├── ex01-lock-versions/
        ├── ex02-config-precedence/
        ├── ex03-parameters-flag/
        ├── ex04-lombok-mapstruct/
        ├── ex05-hidden-test/
        ├── ex06-failsafe-cleanup/
        ├── ex07-coverage-gate/
        ├── ex08-three-fat-jars/
        ├── ex09-cli-tool/
        └── ex10-find-bug/
```

Mỗi dự án đóng gói dùng chung một class `App` có `main` gọi `StringUtils` của `commons-lang3`, để thấy rõ thư viện có được gom vào hay không.

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `locked-plugins` | Ghi chú 1 | `pluginManagement` khóa clean, resources, compiler, surefire, jar, install, deploy, không còn cảnh báo |
| `compiler-demo` | Ghi chú 2 | Controller giả lập đọc tên tham số bằng reflection, có và không có `-parameters` |
| `test-plugins-demo` | Ghi chú 3 | Bốn class test như bảng ở ghi chú 3, chạy `mvn test` và `mvn verify` |
| `manifest-lib-demo` | Ghi chú 4 | `Main-Class`, `Class-Path`, thư mục `lib` |
| `shade-demo` | Ghi chú 4 | Fat jar, `jar tf` thấy class của `commons-lang3` nằm phẳng |
| `assembly-demo` | Ghi chú 4 | File `-jar-with-dependencies.jar` |
| `boot-repackage-demo` | Ghi chú 4 | `BOOT-INF/lib`, file `.jar.original` |

Đọc reflection tên tham số:

```java
Method m = OrderController.class.getMethod("find", Long.class);
System.out.println(m.getParameters()[0].getName());   // "id" hoặc "arg0"
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `'build.plugins.plugin.version' ... is missing` | Không khóa phiên bản | Khai báo `version` hoặc dùng parent |
| Cấu hình plugin không có tác dụng | Sai tên tham số, hoặc `configuration` thắng `-D` | `help:describe -Ddetail`, xem `-X` |
| `parameter name information not available via reflection` | Thiếu `-parameters` | `maven.compiler.parameters` là `true` |
| `cannot find symbol ... getName()` | Lombok không chạy | `annotationProcessorPaths` |
| `Tests run: 0` dù có test | Sai tên class test hoặc surefire quá cũ | Đặt tên `*Test`, surefire 3.x |
| Test tích hợp hỏng mà vẫn `BUILD SUCCESS` | Chạy `mvn integration-test` | `mvn verify` |
| Báo cáo JaCoCo trống | `argLine` ghi đè agent | `@{argLine}` |
| `no main manifest attribute` | Jar không có `Main-Class` | Manifest, shade hoặc Spring Boot |
| `NoClassDefFoundError` khi `java -jar` | Jar không chứa thư viện | Fat jar hoặc thư mục `lib` |
| `overlapping classes` khi shade | Hai thư viện chứa cùng class | Kiểm tra xung đột, `exclusions` |
| Module khác không thấy class của module chung | Module chung bị Spring Boot repackage | Bỏ plugin Spring Boot khỏi module thư viện |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn help:describe -Dplugin=compiler -Dgoal=compile -Ddetail
mvn help:describe -Dplugin=surefire -Dgoal=test -Ddetail
mvn test
mvn verify
mvn integration-test
mvn package
jar tf target/*.jar
unzip -p target/app.jar META-INF/MANIFEST.MF
java -jar target/app.jar
mvn dependency:copy-dependencies -DoutputDirectory=target/lib -DincludeScope=runtime
mvn compile exec:java -Dexec.mainClass=com.backend.App
mvn spring-boot:run
```

Sau mỗi lần đóng gói, mở jar bằng `jar tf` và so sánh cấu trúc giữa shade, assembly và Spring Boot.

---

## 5.5 Bài tập

1. **Khóa phiên bản**: tạo dự án không khai báo plugin nào. Liệt kê phiên bản plugin trong log. Khóa tất cả bằng `pluginManagement`, chạy lại để chứng minh không còn phụ thuộc vào phiên bản Maven.

2. **Thứ tự ưu tiên cấu hình**: đặt `<release>11</release>` trong `configuration` và chạy với `-Dmaven.compiler.release=17`. Giải thích kết quả, rồi chuyển giá trị sang `properties` và thử lại.

3. **Cờ -parameters**: viết class có method `find(Long id)`, in tên tham số bằng reflection khi có và không có `-parameters`.

4. **Lombok và MapStruct**: entity `User` dùng `@Getter`, `@Setter` của Lombok, DTO `UserDto`, mapper MapStruct. Cấu hình `annotationProcessorPaths` đúng thứ tự, mở `target/generated-sources/annotations` xem code sinh ra.

5. **Test bị bỏ quên**: viết bốn class test `AppTest`, `OrderTests`, `OrderIT`, `OrderCheck`. Chạy `mvn test` và `mvn verify`, lập bảng class nào chạy ở đâu. Sửa để `OrderCheck` chạy mà không đổi tên.

6. **Failsafe và dọn dẹp**: test tích hợp hỏng có chủ đích, gắn `antrun` in "dọn dẹp" ở `post-integration-test`. So sánh `mvn integration-test` và `mvn verify`.

7. **Ngưỡng độ phủ**: cấu hình JaCoCo `check` với ngưỡng 80 phần trăm. Viết code có độ phủ thấp để build thất bại, rồi viết thêm test cho tới khi qua. Thêm `argLine` cho surefire mà không làm hỏng JaCoCo.

8. **Ba fat jar**: đóng gói cùng một ứng dụng bằng shade, assembly, Spring Boot. So sánh kích thước, cấu trúc bên trong, tên các file trong `target`.

9. **Công cụ dòng lệnh**: viết công cụ đếm từ trong file, nhận đường dẫn qua tham số, đóng gói bằng shade thành `wordcount.jar` qua `finalName`. Chạy `java -jar wordcount.jar README.md`.

10. **Tìm bug**: cấu hình sau có ít nhất sáu vấn đề, hãy tìm và sửa:

```xml
<build>
    <plugins>
        <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>17</source>
                <target>17</target>
                <compilerArg>-parameters</compilerArg>
            </configuration>
        </plugin>
        <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>2.12.4</version>
            <configuration>
                <argLine>-Xmx512m</argLine>
                <testFailureIgnore>true</testFailureIgnore>
            </configuration>
        </plugin>
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.12</version>
            <executions>
                <execution><goals><goal>prepare-agent</goal></goals></execution>
            </executions>
        </plugin>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Biết rằng đây là `pom.xml` của module `shop-common`, thư viện dùng chung, dự án dùng JUnit 5, và CI chạy `mvn integration-test`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Khai báo và khóa phiên bản plugin, `configuration`, user property, `pluginManagement`, phụ thuộc của plugin.
- Compiler plugin: `release`, `-parameters`, `-Xlint`, annotation processor, biên dịch tăng dần.
- Resources plugin, thêm thư mục nguồn.
- Surefire, quy tắc đặt tên test, failsafe hai goal, JaCoCo và `argLine`.
- Manifest, shade, assembly, Spring Boot, so sánh bốn cách đóng gói.
- Jar mã nguồn, javadoc, war, `exec:java` và `exec:exec`.
