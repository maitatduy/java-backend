# 1. Các loại repository

## Mục lục

1. [Repository là gì](#11-repository-là-gì)
2. [Ba loại repository](#12-ba-loại-repository)
3. [Maven Central](#13-maven-central)
4. [Thứ tự tìm kiếm](#14-thứ-tự-tìm-kiếm)
5. [Kho release và kho snapshot](#15-kho-release-và-kho-snapshot)
6. [Repository manager: Nexus, Artifactory](#16-repository-manager-nexus-artifactory)
7. [Mô hình trong công ty](#17-mô-hình-trong-công-ty)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Repository là gì

**Repository**, kho, là nơi lưu **artifact**: file jar, war, pom của các thư viện và plugin, sắp xếp theo tọa độ GAV.

```text
<gốc kho>/org/apache/commons/commons-lang3/3.14.0/commons-lang3-3.14.0.jar
          groupId đổi . thành /   artifactId    version
```

Mọi kho Maven đều dùng **cùng một cấu trúc thư mục** này, dù là thư mục trên máy, Maven Central hay kho của công ty. Gradle cũng đọc được kho Maven.

---

## 1.2 Ba loại repository

| Loại | Ở đâu | Vai trò |
|---|---|---|
| **Local** | `~/.m2/repository` trên máy bạn | Bộ nhớ đệm: mọi thứ đã tải, và những gì bạn `install` |
| **Central** | `https://repo.maven.apache.org/maven2` | Kho công khai mặc định, khai báo sẵn trong Super POM |
| **Remote** khác | Kho công ty, kho của bên thứ ba | Thư viện nội bộ, bản thử nghiệm, thư viện không có trên Central |

```text
                ┌──────────────────────┐
   mvn ───────> │ local ~/.m2          │  có thì dùng ngay
                └──────────┬───────────┘
                           │ không có
                           v
                ┌──────────────────────┐
                │ remote: Nexus công ty│  hoặc Maven Central
                └──────────────────────┘
```

Local không phải là kho "thật" để chia sẻ: nó chỉ là bản sao trên một máy.

---

## 1.3 Maven Central

- Kho công khai **lớn nhất** của Java, chứa hàng triệu phiên bản artifact.
- Do Sonatype vận hành. Tìm kiếm tại `central.sonatype.com`.
- Mọi artifact trên Central là **bất biến**: đã phát hành thì không xóa, không ghi đè. Một khi `commons-lang3:3.14.0` có trên Central, nó giống hệt nhau mãi mãi với mọi người.
- Phát hành lên Central có yêu cầu nghiêm ngặt: sở hữu `groupId`, ký GPG, có sources và javadoc, đủ thông tin mô tả. Xem phần 08.

Central **không chứa SNAPSHOT**. Bản SNAPSHOT chỉ nằm ở local hoặc kho nội bộ.

---

## 1.4 Thứ tự tìm kiếm

Với mỗi artifact, Maven tìm theo thứ tự:

```text
1. Local repository ~/.m2/repository
2. Các repository trong profile đang bật của settings.xml
3. Các repository khai báo trong pom.xml và các parent
4. central từ Super POM
```

Nếu có **mirror** trong `settings.xml`, mọi yêu cầu khớp mirror đi tới mirror thay vì kho gốc. Xem ghi chú 3.

Hệ quả:

- Đã có trong local thì **không** lên mạng, trừ SNAPSHOT tới hạn kiểm tra hoặc khi dùng `-U`.
- Khai báo nhiều kho trong POM làm build chậm: Maven hỏi lần lượt từng kho cho mỗi artifact không tìm thấy.

---

## 1.5 Kho release và kho snapshot

Một kho có thể bật cho release, snapshot hoặc cả hai. Trong công ty thường tách thành hai kho:

| Kho | Chứa | Quy tắc |
|---|---|---|
| `releases` | `1.0.0`, `1.1.0` | Không cho ghi đè. Đã đẩy `1.0.0` thì muốn sửa phải ra `1.0.1` |
| `snapshots` | `1.1.0-SNAPSHOT` | Cho đẩy nhiều lần. Mỗi lần đẩy thành một file có thời điểm |

Khi `deploy` SNAPSHOT, tên file trong kho từ xa kèm thời điểm và số thứ tự. Kết quả thật khi deploy lên một kho thư mục:

```text
com/backend/mini/1.0-SNAPSHOT/
├── maven-metadata.xml                      bản mới nhất là bản nào
├── mini-1.0-20261218.135009-1.jar
└── mini-1.0-20261218.135009-1.pom
```

Dự án khác khai báo `1.0-SNAPSHOT`, Maven đọc `maven-metadata.xml` để lấy bản mới nhất.

---

## 1.6 Repository manager: Nexus, Artifactory

Công ty thường cài một **repository manager**:

| Sản phẩm | Ghi chú |
|---|---|
| **Sonatype Nexus Repository** | Phổ biến nhất, có bản miễn phí |
| **JFrog Artifactory** | Phổ biến trong doanh nghiệp lớn |
| GitHub Packages, GitLab Package Registry | Đi kèm nền tảng Git |
| AWS CodeArtifact, Azure Artifacts | Dịch vụ đám mây |

Ba kiểu kho bên trong Nexus:

| Kiểu | Vai trò | Ví dụ |
|---|---|---|
| **proxy** | Bộ đệm cho kho bên ngoài | `maven-central` proxy tới Maven Central |
| **hosted** | Kho chứa artifact của công ty | `maven-releases`, `maven-snapshots` |
| **group** | Gộp nhiều kho thành một URL | `maven-public` gồm cả proxy và hosted |

Lợi ích:

- Build **nhanh** hơn: thư viện tải từ mạng nội bộ.
- Build vẫn chạy khi Maven Central hoặc internet gặp sự cố.
- Chia sẻ thư viện nội bộ giữa các nhóm.
- Kiểm soát bảo mật: chặn thư viện có lỗ hổng, kiểm tra giấy phép.

---

## 1.7 Mô hình trong công ty

```text
máy lập trình viên         máy CI Jenkins
      │ mirror *                │ mirror *, deploy
      v                         v
┌─────────────────────────────────────────────┐
│ Nexus: maven-public  group                  │
│   ├── maven-central    proxy ──> Maven Central
│   ├── maven-releases   hosted               │
│   └── maven-snapshots  hosted               │
└─────────────────────────────────────────────┘
```

- Mọi máy cấu hình **một mirror** trỏ tới `maven-public`.
- CI `deploy` bản SNAPSHOT sau mỗi lần merge, bản release khi phát hành.
- Dự án khác dùng thư viện nội bộ như dùng thư viện trên Central.

---

## 1.8 Câu hỏi ôn tập

1. Repository là gì? Vì sao mọi kho Maven dùng chung cấu trúc thư mục?
2. Kể ba loại repository và vai trò.
3. Maven Central có chứa SNAPSHOT không? Artifact trên Central có thể bị ghi đè không?
4. Thứ tự Maven tìm một artifact là gì?
5. Vì sao khai báo nhiều kho trong POM làm build chậm?
6. Kho release và kho snapshot khác nhau thế nào? Tên file SNAPSHOT khi deploy trông ra sao?
7. Repository manager là gì? Phân biệt kho proxy, hosted, group.
