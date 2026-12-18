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
├── 07-profiles-and-resources/
└── 08-release-and-best-practices/
    ├── theory/
    │   ├── deploy-to-file-repo/     distributionManagement trỏ vào thư mục
    │   ├── enforcer-demo/           mọi luật ở ghi chú 3
    │   ├── reproducible-jar/        outputTimestamp
    │   └── ci-ready-project/        wrapper, maven.config, workflow GitHub Actions
    └── exercises/
        ├── ex01-deploy-snapshot-and-release/
        ├── ex02-servers-from-env/
        ├── ex03-manual-release/
        ├── ex04-release-plugin/
        ├── ex05-enforcer-rules/
        ├── ex06-fix-convergence/
        ├── ex07-analyze-dependencies/
        ├── ex08-reproducible-build/
        ├── ex09-github-actions/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `deploy-to-file-repo` | Ghi chú 1 | Cấu trúc thư mục kho sau khi deploy SNAPSHOT và release |
| `enforcer-demo` | Ghi chú 3 | Mỗi luật một lần thất bại có chủ đích, đọc thông báo |
| `reproducible-jar` | Ghi chú 3 | So sánh SHA-1 hai lần build, có và không có `outputTimestamp` |
| `ci-ready-project` | Ghi chú 4 | Dự án mẫu áp dụng đủ danh sách việc nên làm |

Kho file để thử deploy không cần máy chủ:

```xml
<distributionManagement>
    <repository>
        <id>local-file</id>
        <url>file:///${user.home}/maven-file-repo/releases</url>
    </repository>
    <snapshotRepository>
        <id>local-file</id>
        <url>file:///${user.home}/maven-file-repo/snapshots</url>
    </snapshotRepository>
</distributionManagement>
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `repository element was not specified in the POM inside distributionManagement` | Thiếu nơi deploy | Thêm `distributionManagement` hoặc `-DaltDeploymentRepository` |
| `401 Unauthorized` | `id` của `server` không khớp, sai mật khẩu | So khớp `id`, kiểm tra biến môi trường |
| `400 Bad Request`, `Repository does not allow updating assets` | Deploy lại phiên bản release đã có | Tăng phiên bản |
| Deploy SNAPSHOT vào kho release bị từ chối | Kho release chỉ nhận release | Kiểm tra `snapshotRepository` |
| `RequireJavaVersion failed` | JDK đang dùng thấp hơn yêu cầu | Cài và chọn đúng JDK |
| `RequireReleaseDeps failed` | Phát hành mà còn phụ thuộc SNAPSHOT | Chờ thư viện phát hành, đổi sang release |
| `Dependency convergence error` | Hai đường dẫn kéo hai phiên bản | Chốt phiên bản trong `dependencyManagement` |
| `release:prepare` báo còn thay đổi | Có file chưa commit | Commit hoặc stash |
| Jar khác nhau dù cùng mã nguồn | Thiếu `outputTimestamp` | Thêm property |
| CI chậm, tải lại mọi thứ | Không cache `~/.m2` | `cache: maven` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn deploy -DaltDeploymentRepository=local::file:///tmp/repo
mvn versions:set -DnewVersion=1.0.0 -DgenerateBackupPoms=false
mvn versions:display-dependency-updates
mvn versions:display-plugin-updates
mvn validate                       với enforcer
mvn dependency:analyze
mvn dependency:tree -Dverbose -Dincludes=demo.lib
mvn clean package && sha1sum target/*.jar
mvn release:prepare -DdryRun=true
./mvnw -B -ntp verify
```

---

## 5.5 Bài tập

1. **Deploy SNAPSHOT và release**: deploy `1.0.0-SNAPSHOT` hai lần, rồi `1.0.0`, vào kho file. Mở thư mục kho, giải thích tên file có timestamp, `maven-metadata.xml` và vì sao release chỉ có một file jar.

2. **Mật khẩu từ biến môi trường**: cấu hình `servers` dùng `${env.REPO_USER}`, `${env.REPO_PASSWORD}`. Kiểm chứng bằng `help:effective-settings` khi có và không có biến.

3. **Phát hành thủ công**: dự án nhiều module ở `1.0.0-SNAPSHOT`. Thực hiện đủ các bước ở ghi chú 2: đổi phiên bản, build, commit, tag, deploy, chuyển sang `1.1.0-SNAPSHOT`.

4. **release plugin**: khai báo `scm` trỏ tới một repository Git cục bộ, chạy `release:prepare -DdryRun=true` rồi chạy thật. Xem lịch sử commit và tag được tạo.

5. **Luật enforcer**: bật `requireJavaVersion`, `requireMavenVersion`, `requirePluginVersions`, `requireReleaseDeps`, `bannedDependencies` cấm `commons-logging`. Với mỗi luật, tạo một vi phạm, đọc thông báo, sửa.

6. **Hội tụ phiên bản**: dựng tình huống hai thư viện kéo hai phiên bản của một thư viện thứ ba. Bật `dependencyConvergence`, đọc lỗi, sửa bằng `dependencyManagement`.

7. **Phân tích phụ thuộc**: chạy `dependency:analyze` trên một dự án Spring Boot. Phân loại cảnh báo nào cần sửa, cảnh báo nào là báo nhầm, giải thích lý do.

8. **Build tái lập**: so sánh SHA-1 của jar sau hai lần build, có và không có `outputTimestamp`. Thử với dự án dùng shade.

9. **GitHub Actions**: viết workflow như ghi chú 4 cho dự án nhiều module. Pull request chạy `verify`, tag `v*` chạy `deploy` với `-Drevision` lấy từ tên tag.

10. **Tìm bug**: cấu hình phát hành sau có sáu vấn đề, hãy tìm và sửa:

```xml
<version>1.0.0</version>
<dependencies>
    <dependency>
        <groupId>com.company</groupId>
        <artifactId>shared-utils</artifactId>
        <version>2.1.0-SNAPSHOT</version>
    </dependency>
</dependencies>
<distributionManagement>
    <repository>
        <id>releases</id>
        <url>http://nexus.company.com/repository/maven-releases/</url>
    </repository>
</distributionManagement>
<properties>
    <nexus.password>Nexus#2026</nexus.password>
</properties>
```

```xml
<!-- settings.xml -->
<server>
    <id>company-releases</id>
    <username>deployer</username>
    <password>${nexus.password}</password>
</server>
```

Biết rằng `1.0.0` đã được deploy tuần trước, và script CI là `mvn deploy -Dmaven.test.failure.ignore=true`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- `deploy`, `distributionManagement`, `repository` và `snapshotRepository`, `servers` khớp theo `id`.
- Release bất biến, SNAPSHOT có timestamp, yêu cầu của Maven Central.
- SemVer, phát hành thủ công, `maven-release-plugin`, phát hành từ CI bằng `${revision}`.
- Enforcer và các luật, `dependencyConvergence`, `dependency:analyze`, quét CVE, build tái lập.
- Workflow CI, tham số nên và không nên dùng, danh sách việc nên làm.
- Quy trình chẩn đoán lỗi và bảng tra lỗi của cả module Maven.
