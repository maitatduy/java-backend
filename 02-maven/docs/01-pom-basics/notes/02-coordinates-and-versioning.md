# 2. Tọa độ và phiên bản

## Mục lục

1. [Tọa độ GAV](#21-tọa-độ-gav)
2. [Quy tắc đặt groupId và artifactId](#22-quy-tắc-đặt-groupid-và-artifactid)
3. [Tọa độ ánh xạ thành đường dẫn](#23-tọa-độ-ánh-xạ-thành-đường-dẫn)
4. [Phiên bản release và SNAPSHOT](#24-phiên-bản-release-và-snapshot)
5. [Semantic versioning](#25-semantic-versioning)
6. [So sánh phiên bản](#26-so-sánh-phiên-bản)
7. [classifier](#27-classifier)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Tọa độ GAV

Mỗi artifact trong thế giới Maven có một **tọa độ** duy nhất, gọi tắt là **GAV**:

| Thành phần | Ý nghĩa | Ví dụ |
|---|---|---|
| `groupId` | Tổ chức, nhóm dự án | `org.springframework.boot` |
| `artifactId` | Tên dự án, module | `spring-boot-starter-web` |
| `version` | Phiên bản | `3.5.0` |

Viết gọn: `org.springframework.boot:spring-boot-starter-web:3.5.0`.

Đầy đủ hơn còn có `packaging` và `classifier`: `groupId:artifactId:packaging:classifier:version`. Đây chính là dạng Maven in trong `dependency:tree`:

```text
org.apache.commons:commons-lang3:jar:3.14.0:compile
groupId            artifactId    pkg version scope
```

Tọa độ được dùng ở mọi nơi: khai báo phụ thuộc, plugin, parent, tìm trên Maven Central, và cả Gradle.

---

## 2.2 Quy tắc đặt groupId và artifactId

**groupId**: tên miền đảo ngược, rồi tên dự án hoặc nhóm.

| Tốt | Không tốt |
|---|---|
| `com.backend` | `backend` |
| `vn.shop.order` | `Shop` |
| `io.github.tenban` | `com.example` cho dự án thật |

Không có tên miền riêng thì dùng `io.github.<tên tài khoản GitHub>`, Maven Central chấp nhận dạng này.

**artifactId**: chữ thường, các từ nối bằng gạch ngang, kebab-case.

| Tốt | Không tốt |
|---|---|
| `order-service` | `OrderService` |
| `shop-common` | `shop_common` |
| `payment-api` | `Payment API` |

Maven kiểm tra `artifactId` và `groupId` phải khớp mẫu chữ, số, `.`, `_`, `-`. Có dấu cách là lỗi ngay:

```text
[ERROR] 'artifactId' with value 'Mini App' does not match a valid id pattern. @ line 4, column 15
```

**Không** đặt phiên bản vào `artifactId`: `order-service-v2` là sai, phiên bản thuộc về `version`.

---

## 2.3 Tọa độ ánh xạ thành đường dẫn

Trong kho, tọa độ chuyển thành đường dẫn: dấu `.` của `groupId` thành thư mục.

```text
org.apache.commons:commons-lang3:3.14.0

~/.m2/repository/org/apache/commons/commons-lang3/3.14.0/
├── commons-lang3-3.14.0.jar
├── commons-lang3-3.14.0.pom
└── commons-lang3-3.14.0.jar.sha1
```

Trên Maven Central cũng vậy:

```text
https://repo.maven.apache.org/maven2/org/apache/commons/commons-lang3/3.14.0/commons-lang3-3.14.0.jar
```

Tên file luôn là `artifactId-version[-classifier].packaging`.

Biết quy tắc này giúp tự tìm file trong `~/.m2` khi chẩn đoán lỗi tải thư viện.

---

## 2.4 Phiên bản release và SNAPSHOT

| | Release | SNAPSHOT |
|---|---|---|
| Ví dụ | `1.0.0`, `2.3.1` | `1.0.0-SNAPSHOT` |
| Ý nghĩa | Bản chính thức, **cố định** | Bản đang phát triển, **thay đổi liên tục** |
| Nội dung có đổi không | **Không bao giờ**, đã phát hành thì không ghi đè | Mỗi lần build có thể khác |
| Maven tải lại | Không, tải một lần dùng mãi | Kiểm tra bản mới định kỳ, mặc định mỗi ngày |
| Dùng cho | Phát hành, production | Phát triển, chia sẻ giữa các nhóm |

Vòng đời phiên bản điển hình:

```text
1.0.0-SNAPSHOT  ->  phát hành 1.0.0  ->  1.1.0-SNAPSHOT  ->  phát hành 1.1.0  -> ...
đang làm              cố định              làm tiếp
```

Khi `deploy` bản SNAPSHOT lên kho từ xa, Maven lưu kèm thời điểm, ví dụ `1.0.0-20261218.093015-3.jar`. Dự án khác khai báo `1.0.0-SNAPSHOT` sẽ nhận **bản mới nhất**.

Quy tắc quan trọng: bản release **không được phụ thuộc** vào SNAPSHOT. Nếu không, build hôm nay và build tuần sau cho kết quả khác nhau dù cùng phiên bản. Plugin `maven-release-plugin` và `maven-enforcer-plugin` chặn việc này, xem phần 08.

Dùng `mvn -U` để buộc Maven kiểm tra bản SNAPSHOT mới ngay, không chờ hết ngày.

---

## 2.5 Semantic versioning

Quy ước phổ biến nhất: `MAJOR.MINOR.PATCH`.

| Tăng | Khi | Ví dụ |
|---|---|---|
| `MAJOR` | Thay đổi **phá vỡ** tương thích: xóa method, đổi API | `2.7.18` lên `3.0.0` |
| `MINOR` | Thêm tính năng, **vẫn tương thích** | `3.4.0` lên `3.5.0` |
| `PATCH` | Sửa lỗi, tương thích | `3.5.0` lên `3.5.1` |

Hậu tố thường gặp:

| Hậu tố | Ý nghĩa |
|---|---|
| `-SNAPSHOT` | Đang phát triển |
| `-M1`, `-M2` | Milestone, bản thử nghiệm sớm |
| `-RC1` | Release candidate, gần hoàn thiện |
| `.RELEASE`, `.Final` | Kiểu đặt tên cũ của Spring, Hibernate cho bản chính thức |

Ví dụ thực tế: Spring Boot 2 lên 3 là tăng MAJOR, vì đổi `javax.*` sang `jakarta.*` và đòi Java 17.

---

## 2.6 So sánh phiên bản

Maven so sánh phiên bản **theo từng đoạn số**, không phải theo chuỗi:

| So sánh | Kết quả |
|---|---|
| `1.10.0` và `1.9.0` | `1.10.0` **mới hơn**, vì 10 lớn hơn 9 |
| `1.0.0-SNAPSHOT` và `1.0.0` | `1.0.0` mới hơn |
| `1.0.0-RC1` và `1.0.0` | `1.0.0` mới hơn |
| `1.0.0-alpha` và `1.0.0-beta` | `beta` mới hơn |

**Khoảng phiên bản**, version range, có tồn tại:

```xml
<version>[1.0,2.0)</version>
```

Nghĩa là từ `1.0` tới dưới `2.0`. **Không nên dùng**: build mỗi lúc lấy bản khác nhau, không tái lập được. Luôn ghi phiên bản cụ thể.

---

## 2.7 classifier

**classifier** phân biệt các file khác nhau của **cùng một GAV**:

| classifier | File | Chứa |
|---|---|---|
| Không có | `demo-1.0.jar` | Class chính |
| `sources` | `demo-1.0-sources.jar` | Mã nguồn, IDE dùng để xem code thư viện |
| `javadoc` | `demo-1.0-javadoc.jar` | Tài liệu |
| `tests` | `demo-1.0-tests.jar` | Class test, dùng chung test giữa module |
| `linux-x86_64` | `netty-...-linux-x86_64.jar` | Bản riêng cho từng hệ điều hành |

Khai báo phụ thuộc có classifier:

```xml
<dependency>
    <groupId>io.netty</groupId>
    <artifactId>netty-transport-native-epoll</artifactId>
    <version>4.1.115.Final</version>
    <classifier>linux-x86_64</classifier>
</dependency>
```

IntelliJ có nút **Download Sources** chính là tải file classifier `sources`. Hoặc dùng lệnh `mvn dependency:sources`.

---

## 2.8 Câu hỏi ôn tập

1. GAV gồm những gì? Viết tọa độ đầy đủ của `commons-lang3` bản `3.14.0`.
2. Quy tắc đặt `groupId` và `artifactId` là gì? Vì sao không đặt phiên bản vào `artifactId`?
3. Tọa độ `org.apache.commons:commons-lang3:3.14.0` nằm ở đường dẫn nào trong `~/.m2`?
4. SNAPSHOT khác release thế nào? Vì sao release không được phụ thuộc SNAPSHOT?
5. Theo semantic versioning, khi nào tăng MAJOR, MINOR, PATCH?
6. `1.10.0` và `1.9.0`, bản nào mới hơn? Vì sao không nên dùng khoảng phiên bản?
7. classifier là gì? Kể ba classifier thường gặp.
