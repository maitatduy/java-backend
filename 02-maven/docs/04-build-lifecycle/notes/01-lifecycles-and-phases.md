# 1. Lifecycle và phase

## Mục lục

1. [Lifecycle là gì](#11-lifecycle-là-gì)
2. [Ba lifecycle](#12-ba-lifecycle)
3. [Các phase của default lifecycle](#13-các-phase-của-default-lifecycle)
4. [Gọi một phase chạy mọi phase trước nó](#14-gọi-một-phase-chạy-mọi-phase-trước-nó)
5. [Các phase dùng nhiều nhất](#15-các-phase-dùng-nhiều-nhất)
6. [Phase không có việc gì](#16-phase-không-có-việc-gì)
7. [package, verify, install hay deploy](#17-package-verify-install-hay-deploy)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Lifecycle là gì

**Lifecycle**, vòng đời build, là **chuỗi bước cố định** để build một dự án. Mỗi bước gọi là **phase**.

Ý tưởng: mọi dự án Maven có **cùng các bước** với **cùng tên gọi**. Ai cũng biết `mvn package` nghĩa là đóng gói, `mvn test` nghĩa là chạy test, dù dự án dùng plugin gì bên trong.

```text
validate -> compile -> test -> package -> verify -> install -> deploy
```

Phase chỉ là **tên một bước**, tự nó không làm gì. Việc thật do **goal của plugin** gắn vào phase thực hiện, xem ghi chú 2.

---

## 1.2 Ba lifecycle

Maven có ba lifecycle **độc lập**:

| Lifecycle | Mục đích | Phase |
|---|---|---|
| **clean** | Xóa kết quả build cũ | `pre-clean`, `clean`, `post-clean` |
| **default** | Build dự án | 23 phase, từ `validate` tới `deploy` |
| **site** | Sinh trang tài liệu dự án | `pre-site`, `site`, `post-site`, `site-deploy` |

Gõ sai tên phase, Maven liệt kê đủ cả ba lifecycle:

```text
[ERROR] Unknown lifecycle phase "pakage". You must specify a valid lifecycle phase or a goal ...
Available lifecycle phases are: pre-clean, clean, post-clean, validate, initialize, generate-sources,
process-sources, generate-resources, process-resources, compile, process-classes, generate-test-sources,
process-test-sources, generate-test-resources, process-test-resources, test-compile, process-test-classes,
test, prepare-package, package, pre-integration-test, integration-test, post-integration-test, verify,
install, deploy, pre-site, site, post-site, site-deploy.
```

---

## 1.3 Các phase của default lifecycle

Đầy đủ 23 phase theo thứ tự, nhóm theo việc:

| Nhóm | Phase |
|---|---|
| Chuẩn bị | `validate`, `initialize` |
| Code chính | `generate-sources`, `process-sources`, `generate-resources`, `process-resources`, `compile`, `process-classes` |
| Code test | `generate-test-sources`, `process-test-sources`, `generate-test-resources`, `process-test-resources`, `test-compile`, `process-test-classes`, `test` |
| Đóng gói | `prepare-package`, `package` |
| Test tích hợp | `pre-integration-test`, `integration-test`, `post-integration-test` |
| Kiểm tra, phát hành | `verify`, `install`, `deploy` |

Quy luật đặt tên:

- `generate-*`: sinh file, ví dụ code từ OpenAPI, từ file `.proto`.
- `process-*`: xử lý file vừa có, ví dụ lọc biến trong resources.
- `pre-*`, `post-*`: chuẩn bị và dọn dẹp quanh một phase, ví dụ khởi động rồi tắt database cho test tích hợp.

---

## 1.4 Gọi một phase chạy mọi phase trước nó

```text
mvn package
```

**Không** chỉ chạy `package`, mà chạy **mọi phase từ `validate` tới `package`**:

```text
validate -> ... -> compile -> ... -> test-compile -> test -> prepare-package -> package
```

Log thật của `mvn package`:

```text
[INFO] --- resources:3.3.1:resources (default-resources) @ mini ---
[INFO] --- compiler:3.13.0:compile (default-compile) @ mini ---
[INFO] --- resources:3.3.1:testResources (default-testResources) @ mini ---
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ mini ---
[INFO] --- surefire:3.2.5:test (default-test) @ mini ---
[INFO] --- jar:3.4.1:jar (default-jar) @ mini ---
```

Vì vậy:

- Không thể đóng gói mà bỏ qua biên dịch.
- `mvn install` đã gồm cả `test`: không cần `mvn test install`.
- Muốn bỏ test phải dùng tham số như `-DskipTests`, xem ghi chú 4.

Ba lifecycle độc lập: `mvn package` **không** chạy `clean`. Muốn cả hai thì gọi `mvn clean package`, Maven chạy lifecycle `clean` tới phase `clean`, rồi lifecycle `default` tới `package`.

---

## 1.5 Các phase dùng nhiều nhất

| Lệnh | Làm gì | Khi nào |
|---|---|---|
| `mvn clean` | Xóa `target` | Build cho kết quả lạ, trước khi phát hành |
| `mvn compile` | Biên dịch code chính | Kiểm tra nhanh lỗi biên dịch |
| `mvn test` | Biên dịch và chạy unit test | Hằng ngày khi phát triển |
| `mvn package` | Tạo jar, war | Cần sản phẩm để chạy thử, build Docker |
| `mvn verify` | Chạy cả test tích hợp và kiểm tra chất lượng | **Trong CI** cho mỗi pull request |
| `mvn install` | Cài vào `~/.m2` | Dự án khác trên máy cần dùng |
| `mvn deploy` | Đẩy lên kho từ xa | CI phát hành |

---

## 1.6 Phase không có việc gì

Với `packaging` là `jar`, nhiều phase **không gắn goal nào**. Kết quả thật của `mvn help:describe -Dcmd=deploy`:

```text
* validate: Not defined
* initialize: Not defined
* generate-sources: Not defined
* process-resources: org.apache.maven.plugins:maven-resources-plugin:3.3.1:resources
* compile: org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile
...
* verify: Not defined
* install: org.apache.maven.plugins:maven-install-plugin:3.1.2:install
* deploy: org.apache.maven.plugins:maven-deploy-plugin:3.1.2:deploy
```

`Not defined` nghĩa là phase vẫn "chạy qua" nhưng không làm gì. Các phase này tồn tại để **plugin khác gắn vào**: `verify` trống với dự án mặc định, nhưng khi thêm `maven-failsafe-plugin`, JaCoCo, Checkstyle thì chúng gắn vào `verify`.

---

## 1.7 package, verify, install hay deploy

Câu hỏi hay gặp: build trong CI nên dùng lệnh nào?

| Lệnh | Ưu | Nhược |
|---|---|---|
| `mvn package` | Nhanh | Bỏ qua test tích hợp và kiểm tra gắn vào `verify` |
| `mvn verify` | Chạy **đủ mọi kiểm tra**, không ghi gì ra ngoài | |
| `mvn install` | Như `verify`, thêm cài vào `~/.m2` | Làm bẩn local repository của máy CI, thừa nếu không ai dùng |
| `mvn deploy` | Phát hành | Chỉ chạy ở nhánh chính hoặc khi phát hành |

Thói quen tốt:

- Pull request: `mvn -B verify`.
- Nhánh chính: `mvn -B deploy`.
- Trên máy cá nhân: `mvn verify` trước khi đẩy code, `mvn install` chỉ khi dự án khác cần.

---

## 1.8 Câu hỏi ôn tập

1. Lifecycle và phase là gì? Phase có tự làm việc gì không?
2. Kể ba lifecycle và mục đích của từng cái.
3. Liệt kê các phase chính của `default` theo thứ tự.
4. `mvn install` có chạy test không? Vì sao?
5. `mvn package` có xóa `target` không? Cần gõ gì để xóa rồi đóng gói?
6. `Not defined` trong `help:describe -Dcmd` nghĩa là gì? Vì sao vẫn cần các phase đó?
7. CI nên dùng `package`, `verify`, `install` hay `deploy`? Vì sao?
