# 4. CI và xử lý sự cố

## Mục lục

1. [Maven trong GitHub Actions](#41-maven-trong-github-actions)
2. [Tham số nên dùng trong CI](#42-tham-số-nên-dùng-trong-ci)
3. [Danh sách việc nên làm](#43-danh-sách-việc-nên-làm)
4. [Quy trình chẩn đoán lỗi](#44-quy-trình-chẩn-đoán-lỗi)
5. [Bảng tra lỗi tổng hợp](#45-bảng-tra-lỗi-tổng-hợp)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Maven trong GitHub Actions

```yaml
name: build

on:
  pull_request:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven

      - name: Verify
        run: ./mvnw -B -ntp verify

      - name: Deploy
        if: startsWith(github.ref, 'refs/tags/v')
        run: ./mvnw -B -ntp deploy -DskipTests -Drevision=${GITHUB_REF_NAME#v}
        env:
          NEXUS_USER: ${{ secrets.NEXUS_USER }}
          NEXUS_PASSWORD: ${{ secrets.NEXUS_PASSWORD }}
```

Những điểm đáng chú ý:

- `cache: maven` lưu `~/.m2/repository` giữa các lần chạy, khóa cache tính từ các file `pom.xml`.
- `./mvnw`: dùng đúng phiên bản Maven đã khóa trong wrapper.
- `verify` cho mọi pull request, `deploy` chỉ khi có tag. Ở bước deploy bỏ test vì bước trước đã chạy.
- Mật khẩu lấy từ secret của GitHub, `settings.xml` đọc qua `${env.NEXUS_USER}`.

---

## 4.2 Tham số nên dùng trong CI

| Tham số | Lý do |
|---|---|
| `-B` | Không hỏi tương tác, log không có mã màu |
| `-ntp` | Bỏ hàng nghìn dòng `Downloading`, log ngắn và dễ đọc |
| `-e` | Có stack trace khi lỗi, không phải chạy lại |
| `-s ci-settings.xml` | Settings riêng cho CI, commit được vì mật khẩu lấy từ biến môi trường |
| `-T 1C` | Nhanh hơn với dự án nhiều module độc lập |
| `-Dstyle.color=never` | Tắt màu nếu `-B` vẫn còn |

Có thể ghi cố định vào `.mvn/maven.config`:

```text
-B
-ntp
-e
```

**Không** dùng trong CI: `-DskipTests` cho bước kiểm tra, `-Dmaven.test.failure.ignore=true`, `-fn`. Chúng biến CI thành đèn xanh giả.

---

## 4.3 Danh sách việc nên làm

| Nhóm | Việc |
|---|---|
| Tái lập | Maven Wrapper, khóa phiên bản mọi plugin, `project.build.outputTimestamp` |
| Encoding | `project.build.sourceEncoding` là `UTF-8` |
| Java | `maven.compiler.release` thay cho `source`, `target` |
| Phụ thuộc | `dependencyManagement` hoặc BOM, không ghi phiên bản rải rác, xem `dependency:tree` khi có lỗi lạ |
| Scope | Đúng scope: `test` cho thư viện test, `provided` cho API do server cung cấp |
| Multi-module | `${project.version}` cho module nội bộ, plugin chung ở parent, Spring Boot plugin chỉ ở module app |
| Kiểm soát | Enforcer: phiên bản Java, Maven, cấm SNAPSHOT khi phát hành |
| Test | `*Test` cho unit, `*IT` cho tích hợp, `mvn verify` trong CI |
| Bảo mật | Không mật khẩu trong POM, quét CVE định kỳ, `https` cho mọi kho |
| Phát hành | SemVer, release bất biến, mỗi release một tag, một jar cho mọi môi trường |
| Cập nhật | Dependabot hoặc Renovate, `versions:display-dependency-updates` |

---

## 4.4 Quy trình chẩn đoán lỗi

```text
1. Đọc dòng [ERROR] ĐẦU TIÊN, không phải dòng cuối
2. Xác định module và plugin lỗi:  Failed to execute goal <plugin>:<goal> on project <module>
3. Chạy lại với -e để có stack trace
4. Lỗi liên quan thư viện:   mvn dependency:tree -Dverbose -Dincludes=<groupId>
5. Lỗi liên quan cấu hình:   mvn help:effective-pom, mvn help:active-profiles
6. Lỗi tải:                  mvn -U, kiểm tra settings.xml, mirror, mạng
7. Kết quả lạ:               mvn clean, xóa thư mục thư viện nghi ngờ trong ~/.m2
8. Vẫn chưa rõ:              mvn -X > debug.log 2>&1, tìm trong log
```

Mẹo: khi Maven in hàng trăm dòng, dòng có ích thường là dòng `Caused by` **cuối cùng** trong stack trace, nơi nguyên nhân gốc được nêu.

---

## 4.5 Bảng tra lỗi tổng hợp

| Thông báo | Nguyên nhân | Xem lại |
|---|---|---|
| `mvn is not recognized`, `command not found` | Chưa thêm `bin` vào `PATH` | Phần 00 |
| `JAVA_HOME environment variable is not defined correctly` | `JAVA_HOME` sai | Phần 00 |
| `Non-parseable POM`, `Unrecognised tag` | XML sai cú pháp | Phần 01 |
| `'dependencies.dependency.version' ... is missing` | Thiếu phiên bản, không có quản lý | Phần 01, 02 |
| `Could not resolve dependencies`, `was not found` | Sai tọa độ, chưa `install` module, kho không có | Phần 02, 03 |
| `This failure was cached in the local repository` | Lỗi tải bị nhớ | Phần 03, dùng `-U` |
| `Blocked mirror for repositories` | Kho dùng `http` | Phần 03 |
| `NoSuchMethodError`, `ClassNotFoundException` lúc chạy | Xung đột phiên bản, sai scope | Phần 02 |
| `package ... does not exist` | Thư viện scope `runtime`, `test` hoặc chưa khai báo | Phần 02 |
| `Unknown lifecycle phase` | Gõ sai phase | Phần 04 |
| `No plugin found for prefix` | Prefix không thuộc nhóm mặc định | Phần 04 |
| `release version 21 not supported` | JDK đang chạy cũ hơn `release` | Phần 01, 05 |
| `cannot find symbol` với code Lombok | Annotation processor không chạy | Phần 05 |
| `Tests run: 0` | Sai tên class test, surefire cũ | Phần 05 |
| `no main manifest attribute` | Jar không có `Main-Class` | Phần 05 |
| `cyclic reference` | Vòng lặp module | Phần 06 |
| `Non-resolvable parent POM` | Sai tọa độ parent, `relativePath` | Phần 06 |
| `The requested profile ... could not be activated` | Sai tên profile | Phần 07 |
| `MalformedInputException` khi chép resources | Lọc file nhị phân | Phần 07 |
| `repository element was not specified` | Thiếu `distributionManagement` | Phần 08 |
| `401 Unauthorized` khi deploy | Sai `id` server, sai mật khẩu | Phần 08 |

---

## 4.6 Câu hỏi ôn tập

1. Viết workflow GitHub Actions chạy `verify` cho pull request và `deploy` khi có tag.
2. `cache: maven` lưu gì? Vì sao nên dùng `./mvnw` trong CI?
3. Kể năm tham số nên dùng và ba tham số không nên dùng trong CI.
4. Kể mười việc nên làm với một dự án Maven.
5. Mô tả quy trình tám bước chẩn đoán lỗi build.
6. Vì sao nên đọc dòng `[ERROR]` đầu tiên và dòng `Caused by` cuối cùng?
