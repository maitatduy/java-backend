# 2. Compiler và resources

## Mục lục

1. [maven-compiler-plugin](#21-maven-compiler-plugin)
2. [Tham số thường dùng](#22-tham-số-thường-dùng)
3. [Cờ -parameters](#23-cờ--parameters)
4. [Annotation processor: Lombok, MapStruct](#24-annotation-processor-lombok-mapstruct)
5. [Biên dịch tăng dần và lỗi lạ](#25-biên-dịch-tăng-dần-và-lỗi-lạ)
6. [maven-resources-plugin](#26-maven-resources-plugin)
7. [Thêm thư mục nguồn](#27-thêm-thư-mục-nguồn)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 maven-compiler-plugin

Gọi `javac` để biên dịch. Hai goal:

| Goal | Phase | Biên dịch |
|---|---|---|
| `compile` | `compile` | `src/main/java` vào `target/classes` |
| `testCompile` | `test-compile` | `src/test/java` vào `target/test-classes` |

Cấu hình đầy đủ:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
    <configuration>
        <release>17</release>
        <parameters>true</parameters>
        <showWarnings>true</showWarnings>
        <compilerArgs>
            <arg>-Xlint:all</arg>
        </compilerArgs>
    </configuration>
</plugin>
```

Không khai báo `release`, compiler 3.13.0 biên dịch cho **Java 8** và cảnh báo `bootstrap class path not set`. Xem lại phần 01, ghi chú 3.

---

## 2.2 Tham số thường dùng

| Tham số | User property | Ý nghĩa |
|---|---|---|
| `release` | `maven.compiler.release` | Phiên bản Java đích, nên dùng |
| `source`, `target` | `maven.compiler.source`, `maven.compiler.target` | Cách cũ, không kiểm tra API |
| `encoding` | `project.build.sourceEncoding` | Encoding mã nguồn |
| `parameters` | `maven.compiler.parameters` | Giữ tên tham số method trong bytecode |
| `compilerArgs` | | Tham số thêm cho `javac` |
| `showWarnings` | `maven.compiler.showWarnings` | Hiện cảnh báo |
| `failOnWarning` | `maven.compiler.failOnWarning` | Cảnh báo cũng làm build thất bại |
| `annotationProcessorPaths` | | Annotation processor, mục 2.4 |

Tham số `javac` hay dùng:

| Tham số | Tác dụng |
|---|---|
| `-Xlint:all` | Bật mọi cảnh báo: unchecked, deprecation, rawtypes |
| `-Xlint:unchecked` | Cảnh báo ép kiểu generic không an toàn |
| `-Werror` | Biến cảnh báo thành lỗi |
| `--enable-preview` | Dùng tính năng preview của JDK |

---

## 2.3 Cờ -parameters

Mặc định `javac` **không** giữ tên tham số của method, chỉ còn `arg0`, `arg1` khi đọc bằng reflection.

```java
public Order find(@PathVariable Long id) { ... }
```

Spring cần tên `id` để ghép với `{id}` trong URL. Thiếu `-parameters`, Spring 6 báo lỗi:

```text
Name for argument of type [java.lang.Long] not specified, and parameter name information not available via reflection.
Ensure that the compiler uses the '-parameters' flag.
```

Bật bằng một trong hai cách:

```xml
<maven.compiler.parameters>true</maven.compiler.parameters>
```

hoặc `<parameters>true</parameters>` trong `configuration`.

`spring-boot-starter-parent` đã bật sẵn. Dự án Spring Framework thuần, như module 12 trong lộ trình, phải tự bật.

---

## 2.4 Annotation processor: Lombok, MapStruct

**Annotation processor** chạy **trong lúc biên dịch**, đọc annotation và sinh thêm code: Lombok sinh getter, setter, MapStruct sinh class chuyển đổi DTO.

Từ compiler plugin 3.12 trở lên với JDK mới, cách an toàn là khai báo processor rõ ràng:

```xml
<dependencies>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>1.18.36</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.13.0</version>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>1.18.36</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

Dùng cả Lombok và MapStruct: khai báo **cả hai** trong `annotationProcessorPaths`, Lombok **trước**, thêm `lombok-mapstruct-binding` để MapStruct thấy được getter do Lombok sinh.

Lỗi thường gặp khi processor không chạy:

```text
cannot find symbol
  symbol:   method getName()
  location: variable user of type com.backend.User
```

Code dùng getter do Lombok sinh, nhưng Lombok không chạy nên getter không tồn tại. Kiểm tra `annotationProcessorPaths` và phiên bản Lombok tương thích với JDK.

Code sinh ra nằm trong `target/generated-sources/annotations`.

---

## 2.5 Biên dịch tăng dần và lỗi lạ

Compiler plugin chỉ biên dịch lại file thay đổi, dựa vào `target/maven-status`. Đôi khi việc này gây lỗi lạ:

| Triệu chứng | Nguyên nhân |
|---|---|
| Class đã xóa vẫn chạy được, test vẫn tìm thấy | `.class` cũ còn trong `target/classes` |
| Đổi chữ ký method, chỗ gọi không báo lỗi | Chỉ biên dịch lại file đã sửa |
| IDE build được, Maven lỗi, hoặc ngược lại | IDE và Maven dùng thư mục build khác nhau |

Cách xử lý chung: `mvn clean compile`. Trong CI luôn bắt đầu từ `clean`, hoặc từ workspace sạch.

---

## 2.6 maven-resources-plugin

Chép file từ `src/main/resources` vào `target/classes`:

| Goal | Phase | Chép |
|---|---|---|
| `resources` | `process-resources` | `src/main/resources` vào `target/classes` |
| `testResources` | `process-test-resources` | `src/test/resources` vào `target/test-classes` |

Hai tính năng quan trọng:

- **Filtering**: thay `${...}` trong file bằng giá trị property lúc build. Học kỹ ở phần 07.
- **Encoding**: đọc theo `project.build.sourceEncoding`. Thiếu thì cảnh báo `Using platform encoding (Cp1252 actually) to copy filtered resources`.

Thêm thư mục resources khác:

```xml
<build>
    <resources>
        <resource>
            <directory>src/main/resources</directory>
        </resource>
        <resource>
            <directory>src/main/sql</directory>
            <targetPath>db</targetPath>
        </resource>
    </resources>
</build>
```

Khai báo `resources` là **thay thế** danh sách mặc định. Vì vậy luôn khai báo lại `src/main/resources`, nếu không file cấu hình sẽ không được chép.

---

## 2.7 Thêm thư mục nguồn

Code sinh tự động, ví dụ từ OpenAPI hay protobuf, thường nằm ngoài `src/main/java`. Plugin sinh code thường tự đăng ký thư mục với Maven. Nếu không, dùng `build-helper-maven-plugin`:

```xml
<plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>generate-sources</phase>
            <goals><goal>add-source</goal></goals>
            <configuration>
                <sources>
                    <source>${project.build.directory}/generated-sources/openapi</source>
                </sources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Quy tắc: code sinh tự động nằm trong `target`, **không** commit, được sinh lại mỗi lần build.

---

## 2.8 Câu hỏi ôn tập

1. Compiler plugin có những goal nào, gắn vào phase nào?
2. Kể năm tham số của compiler plugin và user property tương ứng.
3. `-parameters` để làm gì? Thiếu nó Spring báo lỗi gì?
4. Annotation processor là gì? Cấu hình Lombok thế nào cho chắc chắn chạy?
5. Lỗi `cannot find symbol ... getName()` trong dự án dùng Lombok thường do đâu?
6. Vì sao đôi khi cần `mvn clean compile`?
7. Khai báo `resources` thì vì sao phải khai báo lại `src/main/resources`?
8. Thêm thư mục chứa code sinh tự động vào biên dịch bằng cách nào?
