# 2. Quản lý phiên bản và phát hành

## Mục lục

1. [Semantic Versioning](#21-semantic-versioning)
2. [Vòng đời của một phiên bản](#22-vòng-đời-của-một-phiên-bản)
3. [Phát hành thủ công](#23-phát-hành-thủ-công)
4. [maven-release-plugin](#24-maven-release-plugin)
5. [Phát hành từ CI với revision](#25-phát-hành-từ-ci-với-revision)
6. [Cập nhật thư viện và plugin](#26-cập-nhật-thư-viện-và-plugin)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Semantic Versioning

**SemVer**: phiên bản dạng `MAJOR.MINOR.PATCH`:

| Phần | Tăng khi | Ví dụ |
|---|---|---|
| `MAJOR` | Thay đổi **không tương thích**: xóa method, đổi chữ ký API | `1.4.2` lên `2.0.0` |
| `MINOR` | Thêm tính năng, **vẫn tương thích** | `1.4.2` lên `1.5.0` |
| `PATCH` | Sửa lỗi, không đổi API | `1.4.2` lên `1.4.3` |

Hậu tố thường gặp: `-SNAPSHOT` đang phát triển, `-RC1` ứng viên phát hành, `-M1` mốc trung gian.

Với thư viện, SemVer là **lời hứa** với người dùng: nâng `PATCH` thì yên tâm cập nhật, nâng `MAJOR` thì phải đọc ghi chú thay đổi. Với ứng dụng không ai phụ thuộc, nhiều đội dùng số build hoặc ngày tháng.

---

## 2.2 Vòng đời của một phiên bản

```text
1.0.0-SNAPSHOT   phát triển
      |
1.0.0            phát hành: tag v1.0.0 trên Git, deploy lên kho release
      |
1.1.0-SNAPSHOT   tiếp tục phát triển
```

Nguyên tắc:

- Trên nhánh chính, POM **luôn** là SNAPSHOT.
- Phiên bản release chỉ tồn tại trong **một commit** được gắn tag.
- Mỗi release tương ứng đúng một tag, build lại từ tag phải ra cùng kết quả.

---

## 2.3 Phát hành thủ công

Các bước để phát hành `1.0.0` từ `1.0.0-SNAPSHOT`:

```text
mvn versions:set -DnewVersion=1.0.0 -DgenerateBackupPoms=false
mvn clean verify
git commit -am "chore(release): 1.0.0"
git tag v1.0.0
mvn deploy
mvn versions:set -DnewVersion=1.1.0-SNAPSHOT -DgenerateBackupPoms=false
git commit -am "chore: start 1.1.0-SNAPSHOT"
git push --follow-tags
```

`versions:set` sửa phiên bản trong mọi module của dự án nhiều module, kể cả thẻ `parent` của module con.

---

## 2.4 maven-release-plugin

Tự động hóa đúng các bước trên bằng hai goal:

| Goal | Việc |
|---|---|
| `release:prepare` | Kiểm tra không còn thay đổi chưa commit, không còn phụ thuộc SNAPSHOT, đổi phiên bản thành release, build và test, commit, gắn tag, đổi sang SNAPSHOT kế tiếp, commit |
| `release:perform` | Checkout tag vừa tạo vào `target/checkout`, build và `deploy` từ đó |

```text
mvn release:prepare
mvn release:perform
```

Cần khai báo `scm` trong POM để plugin biết repository Git:

```xml
<scm>
    <connection>scm:git:https://github.com/company/shop.git</connection>
    <developerConnection>scm:git:git@github.com:company/shop.git</developerConnection>
    <url>https://github.com/company/shop</url>
    <tag>HEAD</tag>
</scm>
```

Hỏng giữa chừng: `mvn release:rollback` hoàn tác, hoặc `mvn release:clean` xóa file tạm `release.properties`.

Nhược điểm: tạo hai commit cho mỗi lần phát hành, chạy test hai lần, khó dùng khi nhánh chính được bảo vệ. Nhiều đội chuyển sang cách ở mục 2.5.

---

## 2.5 Phát hành từ CI với revision

Dùng `${revision}` và `flatten-maven-plugin` như phần 06, phiên bản được truyền từ CI mà **không commit** thay đổi POM:

```text
POM trên nhánh chính:   <revision>1.1.0-SNAPSHOT</revision>

CI khi có tag v1.0.0:   mvn -B deploy -Drevision=1.0.0
```

Quy trình:

1. Người phát hành tạo tag `v1.0.0` trên commit cần phát hành.
2. CI thấy tag, lấy số phiên bản từ tên tag, chạy `deploy` với `-Drevision`.
3. Không có commit đổi phiên bản nào.

Cách này hợp với Git hiện đại, nhánh chính được bảo vệ và mọi thay đổi đi qua pull request.

---

## 2.6 Cập nhật thư viện và plugin

```text
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn versions:display-property-updates
```

Kết quả thật trên dự án thử:

```text
[INFO] The following dependencies in Dependencies have newer versions:
[INFO]   org.apache.commons:commons-lang3 .................... 3.14.0 -> 3.22.0
[INFO]   org.junit.jupiter:junit-jupiter ...................... 5.11.0 -> 6.1.3
```

Đọc kết quả theo SemVer: `commons-lang3` chỉ tăng `MINOR`, cập nhật an toàn. JUnit tăng `MAJOR`, cần đọc hướng dẫn nâng cấp trước.

Tự động hóa: Dependabot của GitHub hoặc Renovate tự mở pull request khi có phiên bản mới, CI chạy test để biết có an toàn không.

---

## 2.7 Câu hỏi ôn tập

1. SemVer gồm những phần nào? Khi nào tăng từng phần?
2. Mô tả vòng đời từ `1.0.0-SNAPSHOT` tới `1.1.0-SNAPSHOT`.
3. Liệt kê các lệnh phát hành thủ công.
4. `release:prepare` và `release:perform` làm gì? Cần khai báo gì trong POM?
5. Nhược điểm của `maven-release-plugin` là gì?
6. Phát hành từ CI bằng `${revision}` diễn ra thế nào?
7. Xem thư viện có phiên bản mới bằng lệnh nào? Đọc kết quả theo SemVer ra sao?
