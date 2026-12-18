# 2. Local repository

## Mục lục

1. [Vị trí và vai trò](#21-vị-trí-và-vai-trò)
2. [Các file trong một thư mục artifact](#22-các-file-trong-một-thư-mục-artifact)
3. [mvn install](#23-mvn-install)
4. [Cài jar bên ngoài vào local](#24-cài-jar-bên-ngoài-vào-local)
5. [Đổi vị trí local repository](#25-đổi-vị-trí-local-repository)
6. [Dọn dẹp local repository](#26-dọn-dẹp-local-repository)
7. [Chế độ offline](#27-chế-độ-offline)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Vị trí và vai trò

Mặc định:

| Hệ điều hành | Đường dẫn |
|---|---|
| Windows | `C:\Users\<tên>\.m2\repository` |
| Linux, macOS | `/home/<tên>/.m2/repository`, `~/.m2/repository` |

Xem đường dẫn thật:

```text
mvn help:evaluate -Dexpression=settings.localRepository -q -DforceStdout
```

Vai trò:

- **Bộ đệm** cho mọi thứ tải từ kho từ xa: thư viện, plugin, file `.pom`.
- **Nơi cài** artifact của chính bạn bằng `mvn install`.
- Dùng chung cho **mọi dự án** trên máy.

Kích thước có thể lên tới vài GB sau một thời gian làm việc với Spring Boot.

---

## 2.2 Các file trong một thư mục artifact

```text
~/.m2/repository/org/apache/commons/commons-lang3/3.14.0/
├── commons-lang3-3.14.0.jar
├── commons-lang3-3.14.0.jar.sha1         mã băm để kiểm tra tải đúng
├── commons-lang3-3.14.0.pom               Maven đọc để biết phụ thuộc bắc cầu
├── commons-lang3-3.14.0.pom.sha1
└── _remote.repositories                   tải từ kho nào
```

Nội dung `_remote.repositories`:

```text
commons-lang3-3.14.0.jar>central=
commons-lang3-3.14.0.pom>central=
```

Các file khác có thể gặp:

| File | Ý nghĩa |
|---|---|
| `*.lastUpdated` | Lần tải **thất bại** trước đó. Maven dựa vào file này để không thử lại ngay |
| `maven-metadata-local.xml` | Thông tin bản SNAPSHOT do `install` cài |
| `maven-metadata-central.xml` | Thông tin lấy từ kho từ xa, dùng cho SNAPSHOT và plugin |
| `*-sources.jar` | Mã nguồn, có khi IDE tải về |

Lỗi tải đã bị cache ở phần 02 chính là do file `.lastUpdated`. Xóa file này, hoặc dùng `-U`, để Maven thử lại.

---

## 2.3 mvn install

```text
mvn install
```

Chạy hết vòng đời tới `package`, rồi **chép** sản phẩm vào local repository:

```text
[INFO] --- jar:3.4.1:jar (default-jar) @ mini ---
[INFO] --- install:3.1.2:install (default-install) @ mini ---

~/.m2/repository/com/backend/mini/1.0-SNAPSHOT/
├── _remote.repositories
├── maven-metadata-local.xml
├── mini-1.0-SNAPSHOT.jar
└── mini-1.0-SNAPSHOT.pom
```

Khác với `deploy`, `install` giữ nguyên tên `1.0-SNAPSHOT`, không thêm thời điểm.

Từ giờ mọi dự án trên **máy này** dùng được `com.backend:mini:1.0-SNAPSHOT`. Máy khác và máy CI thì **không**: phải `deploy` lên kho chung.

Thói quen xấu: `mvn install` mọi lúc chỉ để build. Với dự án đơn lẻ, `mvn package` hoặc `mvn verify` là đủ và không làm bẩn local repository.

---

## 2.4 Cài jar bên ngoài vào local

Có file jar không có trên kho nào, ví dụ SDK của đối tác:

```text
mvn install:install-file -Dfile=lib/partner-sdk.jar ^
    -DgroupId=com.partner -DartifactId=partner-sdk -Dversion=2.1 -Dpackaging=jar
```

Rồi khai báo như thư viện bình thường:

```xml
<dependency>
    <groupId>com.partner</groupId>
    <artifactId>partner-sdk</artifactId>
    <version>2.1</version>
</dependency>
```

Hạn chế: mỗi máy, kể cả CI, phải tự chạy lệnh này. Với nhóm, **đẩy jar lên kho nội bộ** là cách đúng.

---

## 2.5 Đổi vị trí local repository

Ổ C đầy, hoặc muốn tách local repository cho từng nhóm dự án:

```xml
<!-- ~/.m2/settings.xml -->
<settings>
    <localRepository>D:/maven-repo</localRepository>
</settings>
```

Hoặc từng lần chạy:

```text
mvn package -Dmaven.repo.local=D:/maven-repo
```

Trong CI, dùng thư mục trong workspace để cache giữa các lần build: `-Dmaven.repo.local=.m2/repository`.

---

## 2.6 Dọn dẹp local repository

Local repository chỉ là bộ đệm, **xóa được an toàn**. Lần build sau Maven tải lại những gì cần.

| Cách | Khi nào |
|---|---|
| Xóa thư mục một thư viện | File tải về bị hỏng: `invalid LOC header`, `zip file is empty` |
| Xóa file `*.lastUpdated` | Lỗi tải đã bị cache |
| `mvn dependency:purge-local-repository` | Xóa và tải lại phụ thuộc của dự án hiện tại |
| Xóa cả `~/.m2/repository` | Dọn sạch, giải phóng ổ đĩa. Lần build sau sẽ lâu |

Lỗi file hỏng thường gặp khi mạng chập chờn lúc tải:

```text
error reading ...\.m2\repository\...\xyz-1.0.jar; zip END header not found
```

Cách sửa: xóa đúng thư mục `.../xyz/1.0/` rồi build lại.

**Không** xóa `~/.m2/settings.xml` khi dọn dẹp: đó là cấu hình, không phải bộ đệm.

---

## 2.7 Chế độ offline

Không có mạng, hoặc muốn build chắc chắn không lên mạng:

```text
mvn -o package
```

Thành công nếu mọi thứ cần đã có trong local. Thiếu gì đó thì báo lỗi ngay thay vì chờ timeout.

Tải trước mọi thứ cần để làm việc offline, ví dụ trước khi lên máy bay hoặc khi chuẩn bị image Docker:

```text
mvn dependency:go-offline
```

Lưu ý: `go-offline` không bắt được hết mọi plugin được nạp động. Chạy thử `mvn -o verify` để chắc chắn.

Đặt offline mặc định trong `settings.xml` bằng `<offline>true</offline>`. Ít dùng, dễ quên rồi thắc mắc vì sao không tải được thư viện mới.

---

## 2.8 Câu hỏi ôn tập

1. Local repository nằm ở đâu? Xem đường dẫn thật bằng lệnh nào?
2. Kể các file trong một thư mục artifact và ý nghĩa của từng file.
3. File `.lastUpdated` là gì? Liên quan gì tới lỗi tải đã bị cache?
4. `mvn install` làm gì? Vì sao máy khác không dùng được artifact bạn vừa `install`?
5. Cài một file jar bên ngoài vào local thế nào? Cách đó có hạn chế gì?
6. Đổi vị trí local repository bằng những cách nào?
7. Xóa local repository có an toàn không? Khi nào cần xóa từng thư mục?
8. `mvn -o` và `dependency:go-offline` dùng để làm gì?
