# 1. Deploy và distributionManagement

## Mục lục

1. [Phase deploy](#11-phase-deploy)
2. [distributionManagement](#12-distributionmanagement)
3. [Xác thực bằng servers](#13-xác-thực-bằng-servers)
4. [Release và SNAPSHOT trên kho](#14-release-và-snapshot-trên-kho)
5. [Deploy không sửa POM](#15-deploy-không-sửa-pom)
6. [Phát hành lên Maven Central](#16-phát-hành-lên-maven-central)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Phase deploy

`deploy` là phase cuối của lifecycle `default`: chạy mọi phase trước nó, rồi đẩy artifact lên **kho từ xa** để người khác dùng được.

```text
install   ->  ~/.m2/repository          chỉ máy của bạn
deploy    ->  Nexus, Artifactory, GitHub Packages, Maven Central     cả đội, cả thế giới
```

Thứ được đẩy lên gồm: file jar, file POM, các jar phụ như `sources`, `javadoc`, kèm file `.sha1`, `.md5` và `maven-metadata.xml`.

Thiếu cấu hình nơi đẩy, kết quả thật:

```text
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-deploy-plugin:3.1.2:deploy (default-deploy) on project mini:
Deployment failed: repository element was not specified in the POM inside distributionManagement element
or in -DaltDeploymentRepository=id::url parameter
```

---

## 1.2 distributionManagement

```xml
<distributionManagement>
    <repository>
        <id>company-releases</id>
        <url>https://nexus.company.com/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>company-snapshots</id>
        <url>https://nexus.company.com/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
```

| Thẻ | Dùng khi phiên bản |
|---|---|
| `repository` | Không có `-SNAPSHOT`, ví dụ `1.2.0` |
| `snapshotRepository` | Có `-SNAPSHOT`, ví dụ `1.3.0-SNAPSHOT` |

Maven tự chọn kho theo phiên bản. Thường đặt `distributionManagement` ở **parent POM** của công ty để mọi dự án dùng chung.

---

## 1.3 Xác thực bằng servers

Mật khẩu **không** đặt trong POM mà trong `~/.m2/settings.xml`, khớp theo **`id`**:

```xml
<settings>
    <servers>
        <server>
            <id>company-releases</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
        <server>
            <id>company-snapshots</id>
            <username>${env.NEXUS_USER}</username>
            <password>${env.NEXUS_PASSWORD}</password>
        </server>
    </servers>
</settings>
```

- `id` trong `server` phải **trùng chính xác** với `id` trong `distributionManagement`.
- Dùng `${env.X}` để lấy từ biến môi trường, hợp với CI: secret của CI được đưa vào biến môi trường.
- Sai `id` hoặc sai mật khẩu, kho trả về `401 Unauthorized`.

---

## 1.4 Release và SNAPSHOT trên kho

| | SNAPSHOT | Release |
|---|---|---|
| Ví dụ | `1.3.0-SNAPSHOT` | `1.2.0` |
| Deploy lại cùng phiên bản | Được, mỗi lần một bản mới | **Không được**, kho từ chối |
| Tên file trên kho | Có timestamp: `mini-1.0-20261218.135009-1.jar` | Giữ nguyên: `mini-1.2.0.jar` |
| Người dùng nhận bản mới | Tự động, theo chính sách cập nhật | Chỉ khi đổi phiên bản |

Release là **bất biến**: một khi `1.2.0` đã lên kho, nội dung của nó không bao giờ đổi. Phát hiện lỗi thì phát hành `1.2.1`, không ghi đè `1.2.0`. Nexus, Artifactory mặc định cấu hình kho release từ chối deploy lại, và Maven Central không bao giờ cho xóa hay sửa.

Không deploy bản release có phụ thuộc SNAPSHOT: bản release sẽ thay đổi hành vi khi SNAPSHOT kia đổi. Luật enforcer `requireReleaseDeps` chặn việc này, xem ghi chú 3.

---

## 1.5 Deploy không sửa POM

Đẩy tạm lên một kho khác mà không sửa `pom.xml`:

```text
mvn deploy -DaltDeploymentRepository=local::file:///tmp/repo
```

Định dạng là `id::url`. Hay dùng để thử deploy vào một thư mục rồi xem cấu trúc file.

Đẩy một jar có sẵn, không có mã nguồn, ví dụ driver của hãng thứ ba:

```text
mvn deploy:deploy-file -Dfile=ojdbc.jar -DgroupId=com.oracle -DartifactId=ojdbc -Dversion=11 \
    -Dpackaging=jar -DrepositoryId=company-releases -Durl=https://nexus.company.com/repository/maven-releases/
```

---

## 1.6 Phát hành lên Maven Central

Maven Central có yêu cầu khắt khe hơn kho nội bộ:

| Yêu cầu | Cách đáp ứng |
|---|---|
| Sở hữu `groupId` | Xác minh tên miền hoặc tài khoản GitHub, ví dụ `io.github.tenban` |
| POM có `name`, `description`, `url` | Khai báo trong POM |
| `licenses`, `developers`, `scm` | Khai báo trong POM |
| Jar mã nguồn và javadoc | `maven-source-plugin`, `maven-javadoc-plugin` |
| Chữ ký GPG cho mọi file | `maven-gpg-plugin` |
| Không phụ thuộc SNAPSHOT | Enforcer `requireReleaseDeps` |

Đẩy lên qua Central Portal bằng plugin `central-publishing-maven-plugin` của Sonatype.

Các plugin chỉ cần lúc phát hành như GPG, javadoc nên đặt trong profile `release`, để build hằng ngày không bị chậm.

---

## 1.7 Câu hỏi ôn tập

1. `install` và `deploy` khác nhau thế nào? Những file nào được đẩy lên kho?
2. Thiếu `distributionManagement` thì `deploy` báo gì?
3. `repository` và `snapshotRepository` được chọn thế nào?
4. Mật khẩu kho đặt ở đâu? Liên kết với `distributionManagement` bằng gì?
5. Vì sao release là bất biến? Phát hiện lỗi trong `1.2.0` thì làm gì?
6. `-DaltDeploymentRepository` và `deploy:deploy-file` dùng khi nào?
7. Kể các yêu cầu để phát hành lên Maven Central.
