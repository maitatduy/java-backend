# 3. Execution và binding tùy chỉnh

## Mục lục

1. [Execution là gì](#31-execution-là-gì)
2. [Gắn goal vào phase](#32-gắn-goal-vào-phase)
3. [Execution id mặc định](#33-execution-id-mặc-định)
4. [Nhiều execution của một plugin](#34-nhiều-execution-của-một-plugin)
5. [Thứ tự trong cùng một phase](#35-thứ-tự-trong-cùng-một-phase)
6. [Cấu hình chung và cấu hình riêng](#36-cấu-hình-chung-và-cấu-hình-riêng)
7. [Tắt một execution](#37-tắt-một-execution)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Execution là gì

**Execution** là một lần chạy goal của plugin, gắn vào một phase, với một cấu hình. Khai báo trong `executions`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <execution>
            <id>say-hello</id>
            <phase>validate</phase>
            <goals>
                <goal>run</goal>
            </goals>
            <configuration>
                <target>
                    <echo message="Xin chao tu validate"/>
                </target>
            </configuration>
        </execution>
    </executions>
</plugin>
```

| Thẻ | Ý nghĩa |
|---|---|
| `id` | Tên execution, duy nhất trong plugin. Hiện trong log |
| `phase` | Phase để gắn vào |
| `goals` | Goal chạy ở phase đó |
| `configuration` | Cấu hình riêng cho execution này |

---

## 3.2 Gắn goal vào phase

Với cấu hình trên, `mvn compile` chạy thêm `antrun:run` ở phase `validate`. Kết quả thật:

```text
[INFO] --- antrun:3.1.0:run (say-hello) @ mini ---
[WARNING]      [echo] Xin chao tu validate
[INFO] --- resources:3.3.1:resources (default-resources) @ mini ---
[INFO] --- compiler:3.13.0:compile (default-compile) @ mini ---
```

Ví dụ thực tế:

| Việc | Plugin, goal | Gắn vào phase |
|---|---|---|
| Sinh code từ file OpenAPI | `openapi-generator:generate` | `generate-sources` |
| Kiểm tra phiên bản Java, cấm SNAPSHOT | `enforcer:enforce` | `validate` |
| Đóng gói fat jar | `shade:shade` | `package` |
| Đóng gói Spring Boot | `spring-boot:repackage` | `package` |
| Chạy test tích hợp | `failsafe:integration-test`, `failsafe:verify` | `integration-test`, `verify` |
| Đo độ phủ test | `jacoco:prepare-agent`, `jacoco:report` | `initialize`, `verify` |
| Tạo jar mã nguồn | `source:jar-no-fork` | `package` |

Nhiều plugin có **phase mặc định** cho goal của mình: chỉ cần khai báo `goals`, bỏ trống `phase`. Ví dụ `shade:shade` mặc định gắn vào `package`, `enforcer:enforce` mặc định gắn vào `validate`.

---

## 3.3 Execution id mặc định

Binding mặc định do `packaging` sinh ra có id dạng `default-<goal>`:

```text
--- compiler:3.13.0:compile (default-compile)
--- compiler:3.13.0:testCompile (default-testCompile)
--- surefire:3.2.5:test (default-test)
--- jar:3.4.1:jar (default-jar)
```

Goal gọi trực tiếp từ dòng lệnh có id `default-cli`:

```text
mvn compiler:compile
--- compiler:3.13.0:compile (default-cli)
```

Biết id để **cấu hình đúng execution**. Ví dụ chỉ cấu hình riêng cho `default-cli` khi chạy `mvn exec:java`:

```xml
<execution>
    <id>default-cli</id>
    <configuration>
        <mainClass>com.backend.App</mainClass>
    </configuration>
</execution>
```

Từ giờ `mvn exec:java` không cần `-Dexec.mainClass` nữa.

---

## 3.4 Nhiều execution của một plugin

Một plugin có thể chạy nhiều lần với cấu hình khác nhau:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-antrun-plugin</artifactId>
    <version>3.1.0</version>
    <executions>
        <execution>
            <id>before-compile</id>
            <phase>generate-sources</phase>
            <goals><goal>run</goal></goals>
            <configuration>
                <target><echo message="Chuẩn bị biên dịch"/></target>
            </configuration>
        </execution>
        <execution>
            <id>after-package</id>
            <phase>package</phase>
            <goals><goal>run</goal></goals>
            <configuration>
                <target><echo message="Đã đóng gói xong"/></target>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Mỗi execution chạy đúng phase của nó. Hai `id` trùng nhau trong cùng plugin là lỗi ngay khi đọc POM:

```text
[ERROR] 'build.plugins.plugin.[org.apache.maven.plugins:maven-antrun-plugin].executions.execution.id' must be unique but found duplicate execution with id hello
```

---

## 3.5 Thứ tự trong cùng một phase

Nhiều goal cùng gắn vào một phase chạy theo thứ tự:

1. Binding mặc định của `packaging` chạy **trước**.
2. Các execution khai báo trong POM chạy **theo thứ tự xuất hiện** trong `pom.xml`.

Ví dụ ở phase `package`: `jar:jar` chạy trước, rồi `shade:shade`. Đúng như mong muốn, vì shade cần jar gốc để gộp thêm thư viện vào.

Không có cách đặt số thứ tự trực tiếp. Muốn chạy trước hãy gắn vào phase sớm hơn, ví dụ `prepare-package` thay cho `package`.

---

## 3.6 Cấu hình chung và cấu hình riêng

`configuration` đặt ở hai chỗ:

```xml
<plugin>
    <artifactId>maven-surefire-plugin</artifactId>
    <version>3.2.5</version>
    <configuration>
        <!-- chung: áp dụng cho mọi execution và cả khi gọi từ dòng lệnh -->
        <failIfNoTests>false</failIfNoTests>
    </configuration>
    <executions>
        <execution>
            <id>default-test</id>
            <configuration>
                <!-- riêng: chỉ cho execution này -->
                <excludes>
                    <exclude>**/*IT.java</exclude>
                </excludes>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Cấu hình riêng **gộp** với cấu hình chung, trùng thì riêng thắng.

Tên thẻ trong `configuration` chính là tên tham số của goal, tra bằng `mvn help:describe -Dplugin=surefire -Dgoal=test -Ddetail`.

---

## 3.7 Tắt một execution

Muốn tắt một binding có sẵn, gắn nó vào một phase không tồn tại là `none`:

```xml
<plugin>
    <artifactId>maven-jar-plugin</artifactId>
    <executions>
        <execution>
            <id>default-jar</id>
            <phase>none</phase>
        </execution>
    </executions>
</plugin>
```

Hay dùng trong module con muốn bỏ một execution kế thừa từ parent.

Nhiều plugin còn có tham số `skip`:

```text
mvn package -Dmaven.javadoc.skip=true
mvn verify -Djacoco.skip=true
mvn package -Dmaven.source.skip=true
```

---

## 3.8 Câu hỏi ôn tập

1. Execution gồm những thẻ nào? Ý nghĩa của từng thẻ?
2. Gắn một goal vào phase `validate` thế nào? Log sẽ hiện ra sao?
3. Kể năm ví dụ thực tế gắn goal vào phase.
4. `default-compile`, `default-cli` là gì? Biết chúng để làm gì?
5. Hai goal cùng gắn vào `package` chạy theo thứ tự nào?
6. Cấu hình chung và cấu hình riêng của execution gộp với nhau thế nào?
7. Tắt một binding kế thừa từ parent bằng cách nào?
