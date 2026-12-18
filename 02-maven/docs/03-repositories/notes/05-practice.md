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

Phần này cần một kho để `deploy` thử. Không cần cài Nexus: một **thư mục trên máy** dùng giao thức `file://` cũng là một kho Maven hợp lệ.

```text
02-maven/practice/
├── ...
├── 02-dependencies/
└── 03-repositories/
    ├── theory/
    │   ├── file-repo/                 kho giả lập, deploy vào đây
    │   ├── settings/
    │   │   ├── settings-mirror.xml
    │   │   └── ci-settings.xml
    │   ├── shared-lib/                thư viện để install và deploy
    │   ├── lib-consumer/              dùng shared-lib từ local và từ file-repo
    │   └── milestone-repo-demo/       khai báo kho spring-milestones
    └── exercises/
        ├── ex01-explore-local/
        ├── ex02-install-and-use/
        ├── ex03-install-file/
        ├── ex04-corrupted-jar/
        ├── ex05-offline/
        ├── ex06-deploy-snapshot/
        ├── ex07-update-policy/
        ├── ex08-mirror/
        ├── ex09-ci-settings/
        └── ex10-find-bug/
```

Mọi file `settings` thử nghiệm truyền bằng `-s`, không sửa `~/.m2/settings.xml` thật.

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shared-lib` | Ghi chú 1, 2 | `install` vào local, `deploy` vào `file-repo` với `-DaltDeploymentRepository` |
| `lib-consumer` | Ghi chú 2, 3 | Dùng `shared-lib`, khai báo `file-repo` trong `repositories`, xóa bản trong local để buộc tải từ `file-repo` |
| `settings-mirror.xml` | Ghi chú 3, 4 | Mirror `*` trỏ tới một URL, quan sát log `Downloading from` |
| `ci-settings.xml` | Ghi chú 4 | `servers` dùng `${env.X}`, không có bí mật |
| `milestone-repo-demo` | Ghi chú 3 | Dùng bản milestone của Spring, có cả `repositories` và `pluginRepositories` |

Lệnh deploy vào kho thư mục:

```text
mvn deploy -DaltDeploymentRepository=local::file:///D:/practice/file-repo
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `was not found ... during a previous attempt` | Lỗi tải đã cache, file `.lastUpdated` | Sửa tọa độ, `mvn -U` hoặc xóa file `.lastUpdated` |
| `zip END header not found`, `invalid LOC header` | File jar tải về bị hỏng | Xóa thư mục artifact đó trong `~/.m2` |
| `Blocked mirror for repositories` | Kho dùng `http://` | Đổi sang `https://` |
| `401 Unauthorized` | Sai `id` giữa `server` và kho, sai mật khẩu | So khớp `id`, kiểm tra token |
| `403 Forbidden` khi deploy | Không có quyền, hoặc ghi đè bản release | Kiểm tra quyền, tăng phiên bản |
| `Connect timed out` | Thiếu proxy, không có mạng | Cấu hình `proxies`, dùng `-o` nếu đủ thư viện |
| Plugin không tìm thấy dù đã có `repositories` | Thiếu `pluginRepositories` | Khai báo thêm |
| Không nhận bản SNAPSHOT mới | `updatePolicy` là `daily` | `mvn -U` |
| `Cannot access ... in offline mode` | Chạy `-o` mà thiếu artifact | Chạy online một lần hoặc `dependency:go-offline` |
| Mirror không có artifact, build lỗi | Mirror thay thế hẳn kho gốc | Thêm kho cần thiết vào group của Nexus |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout
mvn help:effective-settings
mvn help:effective-settings -s settings/settings-mirror.xml
mvn install
mvn deploy -DaltDeploymentRepository=local::file:///D:/practice/file-repo
mvn dependency:purge-local-repository
mvn dependency:go-offline
mvn -o package
mvn -U package
mvn -Dmaven.repo.local=D:/tmp-repo package
```

Sau mỗi lệnh, mở `~/.m2/repository` hoặc `file-repo` để thấy file nào được tạo, xóa hay thay đổi.

---

## 5.5 Bài tập

1. **Khám phá local**: tìm thư mục `commons-lang3` trong `~/.m2`, giải thích từng file. Mở `_remote.repositories` và `.sha1`.

2. **install và dùng**: tạo `shared-lib` có class `TextUtils`, `install`, rồi dùng trong `lib-consumer`. Xóa thư mục `shared-lib` trong `~/.m2` và build lại `lib-consumer`, đọc lỗi.

3. **install-file**: đóng gói một jar bằng lệnh `jar` của JDK, không dùng Maven. Cài nó vào local bằng `install:install-file` và dùng trong dự án khác.

4. **File hỏng**: sao lưu rồi làm hỏng một file jar trong `~/.m2` bằng cách ghi đè vài byte. Build, đọc lỗi, sửa đúng cách.

5. **Offline**: chạy `dependency:go-offline`, ngắt mạng, chạy `mvn -o verify`. Thêm một thư viện mới khi đang offline và ghi lại thông báo.

6. **Deploy SNAPSHOT**: `deploy` `shared-lib` bản `1.0-SNAPSHOT` ba lần vào `file-repo`. Liệt kê file sinh ra, mở `maven-metadata.xml`, giải thích phần `timestamp` và `buildNumber`.

7. **updatePolicy**: trong `lib-consumer`, khai báo `file-repo` với `updatePolicy` lần lượt `daily`, `always`, `never`. Deploy bản mới của `shared-lib` và xem `lib-consumer` có nhận ngay không, so sánh với `-U`.

8. **Mirror**: viết `settings-mirror.xml` có mirror `*` trỏ tới một URL HTTPS không tồn tại. Chạy với `-s` và một thư viện chưa có trong local, đọc lỗi. Rồi đổi `mirrorOf` thành `*,!central` và chạy lại.

9. **CI settings**: viết `ci-settings.xml` có `server` đọc tài khoản từ biến môi trường. Đặt biến môi trường, chạy `help:effective-settings -s ci-settings.xml` để chứng minh giá trị đã được thay.

10. **Tìm bug**: cấu hình sau có năm vấn đề, hãy tìm và sửa:

```xml
<!-- pom.xml, được commit vào git -->
<repositories>
    <repository>
        <id>nexus</id>
        <url>http://nexus.company.vn/repository/maven-public/</url>
    </repository>
</repositories>
<distributionManagement>
    <repository>
        <id>company-releases</id>
        <url>https://nexus.company.vn/repository/maven-releases/</url>
    </repository>
</distributionManagement>

<!-- settings.xml của máy CI, cũng được commit vào git -->
<servers>
    <server>
        <id>releases</id>
        <username>admin</username>
        <password>Admin@123</password>
    </server>
</servers>
```

Biết rằng dự án còn dùng một plugin nội bộ chỉ có trên Nexus.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Ba loại repository, Maven Central, thứ tự tìm kiếm, kho release và snapshot.
- Repository manager, kho proxy, hosted, group, mô hình Nexus trong công ty.
- Cấu trúc local repository, file `.lastUpdated`, `install`, `install-file`, dọn dẹp, offline.
- `repositories`, `pluginRepositories`, `updatePolicy`, mirror và `mirrorOf`, chặn HTTP.
- `settings.xml`: vị trí, `servers` khớp `id`, `profiles`, `proxies`, mã hóa mật khẩu, dùng trong CI.
