# 4. Plugin đóng gói và chạy

## Mục lục

1. [Vấn đề của jar mặc định](#41-vấn-đề-của-jar-mặc-định)
2. [Manifest với maven-jar-plugin](#42-manifest-với-maven-jar-plugin)
3. [Fat jar bằng maven-shade-plugin](#43-fat-jar-bằng-maven-shade-plugin)
4. [Fat jar bằng maven-assembly-plugin](#44-fat-jar-bằng-maven-assembly-plugin)
5. [spring-boot-maven-plugin](#45-spring-boot-maven-plugin)
6. [So sánh các cách đóng gói](#46-so-sánh-các-cách-đóng-gói)
7. [Jar mã nguồn, javadoc và war](#47-jar-mã-nguồn-javadoc-và-war)
8. [Chạy ứng dụng bằng exec](#48-chạy-ứng-dụng-bằng-exec)
9. [Câu hỏi ôn tập](#49-câu-hỏi-ôn-tập)

---

## 4.1 Vấn đề của jar mặc định

`mvn package` tạo jar chỉ chứa **class của dự án**:

```text
java -jar target/mini-1.0-SNAPSHOT.jar
no main manifest attribute, in target/mini-1.0-SNAPSHOT.jar
```

Hai vấn đề:

1. Không có `Main-Class` trong `META-INF/MANIFEST.MF`.
2. Không chứa thư viện phụ thuộc.

Jar như vậy phù hợp làm **thư viện** cho dự án khác. Để làm **ứng dụng chạy được**, có ba hướng: jar kèm thư mục `lib`, fat jar, hoặc jar của Spring Boot.

---

## 4.2 Manifest với maven-jar-plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-jar-plugin</artifactId>
    <version>3.4.1</version>
    <configuration>
        <archive>
            <manifest>
                <mainClass>com.backend.App</mainClass>
                <addClasspath>true</addClasspath>
                <classpathPrefix>lib/</classpathPrefix>
            </manifest>
        </archive>
    </configuration>
</plugin>
```

Manifest sinh ra, kết quả thật:

```text
Manifest-Version: 1.0
Created-By: Maven JAR Plugin 3.4.1
Build-Jdk-Spec: 17
Class-Path: lib/commons-lang3-3.14.0.jar
Main-Class: com.backend.App
```

Đã có `Main-Class`, nhưng chạy vẫn lỗi `NoClassDefFoundError: org/apache/commons/lang3/StringUtils` vì thư mục `lib` chưa có file. Chép thư viện vào bằng:

```text
mvn dependency:copy-dependencies -DoutputDirectory=target/lib -DincludeScope=runtime
```

Rồi phát hành cả `app.jar` và thư mục `lib/` đi kèm. Cách này ít dùng ngày nay vì phải mang theo nhiều file.

---

## 4.3 Fat jar bằng maven-shade-plugin

**Fat jar**, uber jar: một file jar chứa cả class của dự án và class của mọi thư viện.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>com.backend.App</mainClass>
                    </transformer>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ServicesResourceTransformer"/>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Kết quả thật:

```text
[INFO] --- shade:3.6.0:shade (default) @ mini ---
[INFO] Including org.apache.commons:commons-lang3:jar:3.14.0 in the shaded jar.

target/mini-1.0-SNAPSHOT.jar             fat jar, thay thế jar gốc
target/original-mini-1.0-SNAPSHOT.jar    jar gốc

java -jar target/mini-1.0-SNAPSHOT.jar
Maven
```

Đặc điểm:

- **Giải nén** mọi thư viện rồi gộp vào một jar phẳng.
- Hai thư viện có file trùng tên như `META-INF/services/...` có thể **đè nhau**: `ServicesResourceTransformer` gộp đúng các file này.
- **Relocation**: đổi tên package của thư viện, ví dụ `com.google.common` thành `myapp.shaded.guava`, tránh xung đột khi thư viện của bạn được dùng trong dự án có bản Guava khác.

Shade cảnh báo `overlapping classes/resources` khi có file trùng tên. Đọc kỹ cảnh báo này: nếu trùng class thì có xung đột phiên bản thật.

---

## 4.4 Fat jar bằng maven-assembly-plugin

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-assembly-plugin</artifactId>
    <version>3.7.1</version>
    <configuration>
        <descriptorRefs>
            <descriptorRef>jar-with-dependencies</descriptorRef>
        </descriptorRefs>
        <archive>
            <manifest>
                <mainClass>com.backend.App</mainClass>
            </manifest>
        </archive>
    </configuration>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>single</goal></goals>
        </execution>
    </executions>
</plugin>
```

Kết quả thật: tạo **thêm** file, không thay thế jar gốc:

```text
target/mini-1.0-SNAPSHOT.jar
target/mini-1.0-SNAPSHOT-jar-with-dependencies.jar
```

Assembly mạnh nhất ở việc tạo **gói phân phối** như `.zip`, `.tar.gz` chứa jar, script khởi động, file cấu hình, theo file mô tả tự viết. Cho fat jar đơn thuần, shade linh hoạt hơn vì xử lý được file trùng.

---

## 4.5 spring-boot-maven-plugin

Dự án Spring Boot dùng plugin riêng:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
```

Với `spring-boot-starter-parent`, chỉ cần vậy: phiên bản và execution `repackage` đã có sẵn trong parent.

Kết quả thật trên dự án thường, chỉ định `mainClass`:

```text
[INFO] --- jar:3.4.1:jar (default-jar) @ mini ---
[INFO] --- spring-boot:3.5.0:repackage (default) @ mini ---
[INFO] Replacing main artifact ...\mini-1.0-SNAPSHOT.jar with repackaged archive, adding nested dependencies in BOOT-INF/.

target/mini-1.0-SNAPSHOT.jar             jar chạy được
target/mini-1.0-SNAPSHOT.jar.original    jar gốc
```

Cấu trúc bên trong **khác** shade: thư viện giữ nguyên là file jar lồng nhau:

```text
BOOT-INF/classes/                    class của dự án
BOOT-INF/lib/commons-lang3-3.14.0.jar
org/springframework/boot/loader/     loader đặc biệt đọc jar lồng nhau
META-INF/MANIFEST.MF                 Main-Class: ...JarLauncher, Start-Class: com.backend.App
```

Goal khác của plugin:

| Goal | Việc |
|---|---|
| `spring-boot:run` | Chạy ứng dụng từ mã nguồn |
| `spring-boot:build-image` | Tạo Docker image bằng Buildpacks, không cần Dockerfile |
| `spring-boot:build-info` | Sinh `build-info.properties` cho Actuator |

Jar Spring Boot **không dùng được làm thư viện** cho dự án khác, vì class nằm trong `BOOT-INF/classes`. Module dùng chung trong multi-module không được áp dụng plugin này.

---

## 4.6 So sánh các cách đóng gói

| | jar và `lib/` | shade | assembly | Spring Boot |
|---|---|---|---|---|
| Số file phát hành | Nhiều | Một | Một | Một |
| Thư viện bên trong | Ngoài jar | Giải nén, gộp phẳng | Giải nén, gộp phẳng | Jar lồng nhau |
| Xử lý file trùng | Không cần | Transformer | Kém | Không cần |
| Đổi tên package | Không | **Relocation** | Không | Không |
| Jar gốc | Giữ | `original-*.jar` | Giữ, tạo thêm | `*.jar.original` |
| Dùng cho | Ứng dụng cũ | Công cụ dòng lệnh, thư viện tự chứa | Gói zip, tar.gz | **Ứng dụng Spring Boot** |

---

## 4.7 Jar mã nguồn, javadoc và war

Khi phát hành thư viện, cần thêm jar mã nguồn và javadoc, bắt buộc với Maven Central:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-source-plugin</artifactId>
    <version>3.3.1</version>
    <executions>
        <execution>
            <goals><goal>jar-no-fork</goal></goals>
        </execution>
    </executions>
</plugin>
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <version>3.11.2</version>
    <executions>
        <execution>
            <goals><goal>jar</goal></goals>
        </execution>
    </executions>
</plugin>
```

Sinh ra `demo-1.0-sources.jar` và `demo-1.0-javadoc.jar`, classifier `sources` và `javadoc`.

**war**: `packaging` là `war` dùng `maven-war-plugin` ở phase `package`, gom `src/main/webapp`, class và thư viện scope `compile`, `runtime` vào `WEB-INF/`. Thư viện scope `provided` như Servlet API không được gom. Học kỹ ở module Servlets.

---

## 4.8 Chạy ứng dụng bằng exec

`exec-maven-plugin` chạy chương trình trong lúc phát triển, không cần đóng gói:

| Goal | Cách chạy |
|---|---|
| `exec:java` | Trong **cùng JVM** với Maven, nhanh, có sẵn classpath của dự án |
| `exec:exec` | Gọi **process mới**: chạy `java` với tham số riêng, hoặc chạy lệnh bất kỳ như `npm` |

```text
mvn compile exec:java -Dexec.mainClass=com.backend.App -Dexec.args="arg1 arg2"
```

Nhớ `compile` trước: `exec:java` gọi trực tiếp không chạy phase biên dịch. Cấu hình `mainClass` cố định qua execution `default-cli`, xem phần 04.

---

## 4.9 Câu hỏi ôn tập

1. Jar mặc định thiếu những gì để chạy được bằng `java -jar`?
2. Cấu hình `Main-Class` và `Class-Path` trong manifest thế nào? Vì sao vẫn có thể lỗi `NoClassDefFoundError`?
3. Fat jar là gì? Shade xử lý file trùng và xung đột package thế nào?
4. Assembly khác shade ở điểm nào? Mỗi cái mạnh ở việc gì?
5. Jar của Spring Boot có cấu trúc thế nào? Vì sao không dùng được làm thư viện?
6. Lập bảng so sánh bốn cách đóng gói.
7. Phát hành thư viện cần thêm những jar nào?
8. `exec:java` khác `exec:exec` thế nào?
