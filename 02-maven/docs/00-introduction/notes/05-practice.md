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

Mỗi phần của module Maven thực hành bằng các **dự án Maven nhỏ độc lập**, mỗi dự án có `pom.xml` riêng. Đặt trong thư mục `practice`, chia hai nhóm:

- `theory` chứa dự án gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một dự án.

```text
02-maven/practice/
└── 00-introduction/
    ├── theory/
    │   ├── manual-build/
    │   │   └── src/com/backend/App.java
    │   ├── hello-maven/
    │   │   ├── pom.xml
    │   │   └── src/main/java/com/backend/hello/App.java
    │   └── hello-wrapper/
    │       ├── mvnw, mvnw.cmd, .mvn/
    │       └── pom.xml
    └── exercises/
        ├── ex01-install-check/
        ├── ex02-archetype/
        ├── ex03-manual-pom/
        ├── ex04-resources/
        ├── ex05-test-classpath/
        ├── ex06-read-build-log/
        ├── ex07-run-with-library/
        ├── ex08-wrapper/
        ├── ex09-ide-vs-terminal/
        └── ex10-find-bug/
```

`groupId` dùng chung cho mọi dự án thực hành là `com.backend`, `artifactId` trùng tên thư mục.

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `manual-build` | Ghi chú 1 | Build bằng `javac`, `java`, `jar` để thấy việc Maven làm thay |
| `hello-maven` | Ghi chú 3, 4 | `pom.xml` tự viết, class đọc file trong `src/main/resources`, một test |
| `hello-wrapper` | Ghi chú 4 | Thêm Maven Wrapper, build bằng `mvnw` trên máy chưa cài Maven |

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `'mvn' is not recognized` | Thiếu `bin` của Maven trong `Path` | Thêm vào `Path`, mở terminal mới |
| `JAVA_HOME environment variable is not defined correctly` | `JAVA_HOME` sai hoặc trỏ tới `bin` | Trỏ tới thư mục gốc JDK |
| `No compiler is provided in this environment` | Đang dùng JRE | Cài JDK, sửa `JAVA_HOME` |
| `there is no POM in this directory` | Chạy sai thư mục | `cd` vào thư mục chứa `pom.xml` |
| `Unknown lifecycle phase` | Gõ sai tên phase | Xem danh sách phase Maven in ra |
| `no main manifest attribute` | Jar mặc định không có `Main-Class` | `exec:java` hoặc fat jar ở phần 05 |
| `NoClassDefFoundError` khi chạy | Thư viện không có trên classpath | Chạy bằng `exec:java` hoặc IDE |
| `package org.junit... does not exist` trong code chính | JUnit chỉ có ở classpath test | Đưa code test vào `src/test/java` |
| `Using platform encoding Cp1252` | Thiếu khai báo encoding | Thêm `project.build.sourceEncoding` là `UTF-8` |
| `Permission denied: ./mvnw` | Script chưa có quyền chạy trên Linux | `chmod +x mvnw` |

---

## 5.4 Thử nhanh với dòng lệnh

Trong dự án `hello-maven`:

```text
mvn -v
mvn compile
mvn test
mvn package
mvn clean package
mvn package -DskipTests
mvn -q package
java -cp target/classes com.backend.hello.App
java -jar target/hello-maven-1.0-SNAPSHOT.jar
mvn exec:java -Dexec.mainClass=com.backend.hello.App
mvn help:effective-pom
mvn wrapper:wrapper
./mvnw -v
```

Với mỗi lệnh, đoán trước những dòng `---` nào sẽ xuất hiện trong log và thư mục `target` sẽ có gì, rồi chạy để kiểm chứng.

---

## 5.5 Bài tập

1. **Kiểm tra cài đặt**: chạy `mvn -v`, ghi lại phiên bản Maven, phiên bản Java, encoding. Cố ý đặt `JAVA_HOME` sai trong một terminal để thấy thông báo lỗi.

2. **Archetype**: tạo dự án bằng `maven-archetype-quickstart`, build, liệt kê mọi file trong `target` và giải thích từng thư mục.

3. **pom.xml tự viết**: tạo dự án không dùng archetype, chỉ với `pom.xml` tối thiểu ở ghi chú 4. Build thành công rồi xóa dòng encoding để thấy cảnh báo.

4. **Resources**: đặt `app.properties` chứa tên ứng dụng trong `src/main/resources`, đọc bằng `getResourceAsStream` và in ra. Chạy từ IDE và từ jar, giải thích vì sao `FileReader("src/main/resources/...")` hỏng khi chạy từ jar ở thư mục khác.

5. **Classpath test**: viết một class tiện ích trong `src/test/java` rồi thử gọi nó từ `src/main/java`. Ghi lại lỗi và giải thích.

6. **Đọc log build**: viết một test hỏng và một lỗi biên dịch, chạy `mvn package`, chỉ ra dòng `[ERROR]` quan trọng nhất trong mỗi trường hợp. Chạy lại với `-e` để so sánh.

7. **Chạy với thư viện**: thêm `commons-lang3`, dùng `StringUtils` trong `main`. Chạy bằng `java -cp target/classes`, ghi lại lỗi, rồi chạy bằng `exec:java`.

8. **Wrapper**: thêm Maven Wrapper dùng bản 3.9.9. Đổi tạm `Path` để `mvn` không còn nhận, chứng minh `mvnw` vẫn build được.

9. **IDE và terminal**: trong IntelliJ, xem mục Maven home path và JDK của Runner. So sánh với `mvn -v` trong terminal và ghi lại khác biệt nếu có.

10. **Tìm bug**: dự án sau build lỗi và chạy sai. Hãy tìm và sửa năm vấn đề:

```text
demo/
├── pom.xml
├── src/main/java/App.java              khai báo: package com.backend.demo;
├── src/main/java/config.properties
├── src/main/java/com/backend/demo/AppTest.java     import org.junit.jupiter.api.Test;
└── target/                             đã commit vào git
```

```xml
<project>
    <groupId>com.backend</groupId>
    <artifactId>demo</artifactId>
    <properties>
        <maven.compiler.release>17</maven.compiler.release>
    </properties>
</project>
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Build tool giải quyết vấn đề gì, phụ thuộc bắc cầu là gì.
- Ba ý tưởng cốt lõi của Maven, khác biệt với Ant và Gradle.
- Cài Maven, `JAVA_HOME`, `mvn -v`, thư mục `~/.m2`.
- Cây thư mục chuẩn, classpath chính và classpath test, `resources`, `target`.
- `pom.xml` tối thiểu, đọc log build, chạy chương trình có thư viện.
- Maven Wrapper và các lệnh dùng hằng ngày.
