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
├── 03-repositories/
└── 04-build-lifecycle/
    ├── theory/
    │   ├── lifecycle-log/            một class, một test pass, một test fail tắt sẵn
    │   ├── echo-every-phase/         antrun in tên phase ở mỗi phase
    │   ├── war-vs-jar/               hai module rỗng, packaging khác nhau
    │   ├── exec-default-cli/         cấu hình default-cli cho exec:java
    │   └── disable-execution/        tắt default-jar bằng phase none
    └── exercises/
        ├── ex01-predict-log/
        ├── ex02-phase-vs-goal/
        ├── ex03-describe-bindings/
        ├── ex04-bind-to-validate/
        ├── ex05-two-executions/
        ├── ex06-order-in-phase/
        ├── ex07-skip-tests/
        ├── ex08-run-one-test/
        ├── ex09-debug-build/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `lifecycle-log` | Ghi chú 1, 4 | So sánh log của `compile`, `test`, `package`, `clean package` |
| `echo-every-phase` | Ghi chú 1, 3 | Mỗi phase từ `validate` tới `install` có một execution `antrun` in tên phase |
| `war-vs-jar` | Ghi chú 2 | `help:describe -Dcmd=package` cho `jar`, `war`, `pom` |
| `exec-default-cli` | Ghi chú 3 | `mvn exec:java` không cần tham số |
| `disable-execution` | Ghi chú 3 | `mvn package` không còn tạo file jar |

Execution in tên phase mẫu:

```xml
<execution>
    <id>echo-compile</id>
    <phase>compile</phase>
    <goals><goal>run</goal></goals>
    <configuration>
        <target><echo message="phase: compile"/></target>
    </configuration>
</execution>
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Unknown lifecycle phase "pakage"` | Gõ sai tên phase | Xem danh sách Maven in ra |
| `No plugin found for prefix 'xyz'` | Prefix không thuộc nhóm mặc định và chưa khai báo | Gọi bằng tên đầy đủ hoặc khai báo plugin |
| `Could not find goal 'xyz' in plugin` | Sai tên goal | `mvn help:describe -Dplugin=...` |
| Thiếu file cấu hình khi chạy | Gọi goal trực tiếp, bỏ qua `process-resources` | Gọi phase thay vì goal |
| Goal tự thêm không chạy | Quên `phase` và goal không có phase mặc định | Thêm `phase` |
| `execution.id must be unique but found duplicate execution` | Hai execution trùng `id` | Đặt `id` khác nhau |
| Cấu hình plugin không có tác dụng | Đặt trong execution khác execution đang chạy | Xem `id` trong log, đặt đúng chỗ |
| `There are test failures` | Test hỏng | Đọc `surefire-reports`, sửa test |
| `No tests matching pattern` | Sai tên trong `-Dtest` | Sửa tên, thêm `failIfNoSpecifiedTests=false` cho multi-module |
| Module khác thiếu `test-jar` | Dùng `maven.test.skip` | Dùng `-DskipTests` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn compile
mvn compiler:compile
mvn test
mvn package -DskipTests
mvn package -Dmaven.test.skip=true
mvn clean test-compile
mvn help:describe -Dcmd=package
mvn help:describe -Dplugin=surefire -Dgoal=test -Ddetail
mvn test -Dtest=AppTest#ok
mvn -q package
mvn -e package
mvn -X compile > debug.log 2>&1
```

Với mỗi lệnh, viết ra trước danh sách các dòng `---` sẽ xuất hiện, rồi so với log thật.

---

## 5.5 Bài tập

1. **Đoán log**: không chạy lệnh, viết ra các dòng `---` của `mvn install` cho một dự án `jar` có test. Chạy để kiểm chứng.

2. **Phase và goal**: xóa `target`, chạy `mvn compiler:compile` rồi `mvn compile`. So sánh `target/classes` trong hai trường hợp khi dự án có file trong `src/main/resources`.

3. **Xem binding**: chạy `help:describe -Dcmd=deploy` với `packaging` là `jar`, `war`, `pom`. Lập bảng so sánh.

4. **Gắn vào validate**: dùng `maven-antrun-plugin` in phiên bản dự án `${project.version}` ở phase `validate`. Chạy `mvn compile` và `mvn validate`.

5. **Hai execution**: cấu hình `antrun` có hai execution ở `generate-sources` và `package`. Chạy `mvn compile` rồi `mvn package`, giải thích vì sao lần đầu chỉ có một dòng echo.

6. **Thứ tự trong phase**: gắn hai execution `antrun` cùng vào `package`, đổi thứ tự trong `pom.xml`, quan sát thứ tự so với `jar:jar`.

7. **Bỏ qua test**: viết một test hỏng. So sánh `-DskipTests` và `-Dmaven.test.skip=true`, chỉ ra dòng log khác nhau và nội dung `target/test-classes`.

8. **Chạy một test**: dự án có ba class test, mỗi class hai method. Chạy đúng một class, một method, các method khớp mẫu.

9. **Chẩn đoán**: chạy `mvn -X compile`, tìm trong log classpath dùng khi biên dịch và tham số `-release` truyền cho `javac`.

10. **Tìm bug**: `pom.xml` sau có năm vấn đề, hãy tìm và sửa:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-antrun-plugin</artifactId>
            <version>3.1.0</version>
            <executions>
                <execution>
                    <id>hello</id>
                    <phase>pakage</phase>
                    <goals><goal>run</goal></goals>
                </execution>
                <execution>
                    <id>hello</id>
                    <phase>validate</phase>
                    <goals><goal>runn</goal></goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

Kèm theo, script CI của dự án là `mvn install -Dmaven.test.skip=true` chạy cho mọi pull request.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba lifecycle, các phase chính của `default`, gọi một phase chạy mọi phase trước nó.
- Plugin, goal, prefix, gọi goal trực tiếp, phase và goal khác nhau thế nào.
- Binding mặc định theo `packaging`, `help:describe -Dcmd`.
- Execution: `id`, `phase`, `goals`, `configuration`, `default-cli`, thứ tự trong phase, `phase` là `none`.
- `-DskipTests` và `maven.test.skip`, `-Dtest`, `-e`, `-X`, `-q`, `-B`, `-T`, `-fae`, `-rf`.
- Chọn `package`, `verify`, `install`, `deploy` cho từng tình huống.
