# 1. Cấu hình plugin

## Mục lục

1. [Khai báo plugin](#11-khai-báo-plugin)
2. [Luôn khóa phiên bản plugin](#12-luôn-khóa-phiên-bản-plugin)
3. [Thẻ configuration](#13-thẻ-configuration)
4. [Cấu hình bằng property](#14-cấu-hình-bằng-property)
5. [pluginManagement](#15-pluginmanagement)
6. [Phụ thuộc của plugin](#16-phụ-thuộc-của-plugin)
7. [Tìm hiểu một plugin mới](#17-tìm-hiểu-một-plugin-mới)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Khai báo plugin

Plugin khai báo trong `build`, `plugins`:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <version>3.2.5</version>
            <configuration>
                <failIfNoTests>false</failIfNoTests>
            </configuration>
        </plugin>
    </plugins>
</build>
```

| Thẻ | Ý nghĩa |
|---|---|
| `groupId` | Có thể bỏ nếu là `org.apache.maven.plugins` |
| `artifactId`, `version` | Tọa độ plugin |
| `configuration` | Tham số cho mọi goal của plugin |
| `executions` | Gắn goal vào phase, xem phần 04 |
| `dependencies` | Thư viện bổ sung cho chính plugin |
| `extensions` | Plugin mở rộng cả Maven, hiếm dùng |

Plugin đã có binding mặc định như compiler, surefire, jar **không cần** khai báo mới chạy. Khai báo chỉ để **khóa phiên bản** hoặc **đổi cấu hình**.

---

## 1.2 Luôn khóa phiên bản plugin

Không ghi `version`, Maven cảnh báo:

```text
[WARNING] 'build.plugins.plugin.version' for org.apache.maven.plugins:maven-failsafe-plugin is missing.
[WARNING] For this reason, future Maven versions might no longer support building such malformed projects.
```

Plugin có binding mặc định mà không khai báo thì phiên bản lấy từ Super POM, tức **phụ thuộc vào phiên bản Maven** đang cài. Hai máy dùng Maven khác nhau có thể build ra kết quả khác nhau.

Cách khóa:

| Cách | Khi nào |
|---|---|
| Ghi `version` cho từng plugin trong `pluginManagement` | Dự án tự quản lý |
| Kế thừa `spring-boot-starter-parent` | Dự án Spring Boot, parent đã khóa sẵn mọi plugin thường dùng |
| Parent POM của công ty | Nhiều dự án dùng chung |
| Maven Wrapper | Khóa luôn phiên bản Maven |

Archetype `quickstart` 1.5 sinh sẵn `pluginManagement` khóa phiên bản mọi plugin, là mẫu tốt để chép.

Plugin `maven-enforcer-plugin` với luật `requirePluginVersions` làm build thất bại nếu còn plugin chưa khóa phiên bản.

---

## 1.3 Thẻ configuration

Mỗi thẻ con trong `configuration` là **một tham số** của goal. Kiểu dữ liệu quyết định cách viết:

```xml
<configuration>
    <!-- chuỗi, số, boolean -->
    <release>17</release>
    <skip>false</skip>

    <!-- danh sách: tên thẻ con tùy ý, thường là số ít -->
    <compilerArgs>
        <arg>-Xlint:all</arg>
        <arg>-parameters</arg>
    </compilerArgs>

    <!-- map -->
    <systemPropertyVariables>
        <spring.profiles.active>test</spring.profiles.active>
    </systemPropertyVariables>

    <!-- object lồng nhau -->
    <archive>
        <manifest>
            <mainClass>com.backend.App</mainClass>
        </manifest>
    </archive>
</configuration>
```

Gõ sai tên tham số: Maven **không báo lỗi**, tham số đơn giản là bị bỏ qua. Khi cấu hình không có tác dụng, việc đầu tiên là kiểm tra chính tả bằng `help:describe -Ddetail`.

---

## 1.4 Cấu hình bằng property

Nhiều tham số có **user property**, đặt được bằng `-D` hoặc trong `properties`:

| Tham số | User property | Ví dụ |
|---|---|---|
| compiler `release` | `maven.compiler.release` | `<maven.compiler.release>17</maven.compiler.release>` |
| surefire `skipTests` | `skipTests` | `-DskipTests` |
| surefire `test` | `test` | `-Dtest=OrderTest` |
| exec `mainClass` | `exec.mainClass` | `-Dexec.mainClass=com.backend.App` |
| javadoc `skip` | `maven.javadoc.skip` | `-Dmaven.javadoc.skip=true` |

Thứ tự ưu tiên: giá trị ghi trực tiếp trong `configuration` **thắng** property. Vì vậy nếu `configuration` có `<release>11</release>` thì `-Dmaven.compiler.release=17` không có tác dụng.

Nên dùng property cho giá trị cần đổi theo môi trường, `configuration` cho giá trị cố định của dự án.

---

## 1.5 pluginManagement

Giống `dependencyManagement` nhưng cho plugin: khai báo **phiên bản và cấu hình mặc định** mà **không kích hoạt** plugin.

```xml
<build>
    <pluginManagement>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-failsafe-plugin</artifactId>
                <version>3.2.5</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>integration-test</goal>
                            <goal>verify</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </pluginManagement>

    <plugins>
        <!-- chỉ module nào khai báo ở đây mới chạy failsafe -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-failsafe-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

| | `plugins` | `pluginManagement` |
|---|---|---|
| Plugin chạy | Có | **Không**, chỉ là mặc định |
| Module con kế thừa | Có, mọi module con đều chạy | Chỉ nhận phiên bản và cấu hình khi tự khai báo |
| Dùng ở | Mọi dự án | Parent POM |

Ngoại lệ: plugin đã có binding mặc định như compiler, surefire **vẫn chạy** và dùng phiên bản, cấu hình trong `pluginManagement`, vì chúng luôn được kích hoạt bởi `packaging`.

---

## 1.6 Phụ thuộc của plugin

Plugin chạy trong classpath **riêng**, không thấy thư viện của dự án. Muốn thêm thư viện cho plugin, khai báo trong `plugin`, `dependencies`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.6.0</version>
    <dependencies>
        <dependency>
            <groupId>com.puppycrawl.tools</groupId>
            <artifactId>checkstyle</artifactId>
            <version>10.21.0</version>
        </dependency>
    </dependencies>
</plugin>
```

Ví dụ trên nâng phiên bản công cụ Checkstyle mà plugin dùng bên trong, lên bản mới hơn bản mặc định của plugin.

---

## 1.7 Tìm hiểu một plugin mới

Quy trình khi gặp một plugin chưa biết:

```text
1. Đọc trang tài liệu: mục Goals và Usage
2. mvn help:describe -Dplugin=<prefix>              danh sách goal
3. mvn help:describe -Dplugin=<prefix> -Dgoal=<goal> -Ddetail
                                                    tham số, mặc định, user property, phase mặc định
4. Thử trên dự án nhỏ, xem log với -X để thấy cấu hình thật được truyền vào
```

Kết quả `-Ddetail` cho mỗi tham số:

```text
skipTests (Default: false)
  User property: skipTests
  Set this to true to skip running tests, but still compile them.
```

---

## 1.8 Câu hỏi ôn tập

1. Khai báo một plugin gồm những thẻ nào? Khi nào bỏ được `groupId`?
2. Vì sao phải khóa phiên bản plugin? Không khóa thì phiên bản lấy từ đâu?
3. Viết `configuration` có tham số chuỗi, danh sách, map, object lồng.
4. Gõ sai tên tham số trong `configuration` thì sao?
5. Giá trị trong `configuration` và `-D` cái nào thắng?
6. `pluginManagement` khác `plugins` thế nào? Ngoại lệ với compiler, surefire là gì?
7. Thêm thư viện cho chính plugin bằng cách nào?
8. Mô tả quy trình tìm hiểu một plugin mới.
