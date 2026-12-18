# 1. Khai báo phụ thuộc

## Mục lục

1. [Thẻ dependency](#11-thẻ-dependency)
2. [Tìm thư viện trên Maven Central](#12-tìm-thư-viện-trên-maven-central)
3. [Maven giải quyết phụ thuộc thế nào](#13-maven-giải-quyết-phụ-thuộc-thế-nào)
4. [Các thẻ con của dependency](#14-các-thẻ-con-của-dependency)
5. [Phụ thuộc vào dự án của chính mình](#15-phụ-thuộc-vào-dự-án-của-chính-mình)
6. [Lỗi thường gặp](#16-lỗi-thường-gặp)
7. [Chọn thư viện thế nào](#17-chọn-thư-viện-thế-nào)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Thẻ dependency

Khai báo thư viện cần dùng trong `dependencies`:

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
        <version>3.14.0</version>
    </dependency>

    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.11.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Sau khi khai báo:

- Maven tải `commons-lang3-3.14.0.jar` về `~/.m2/repository`.
- Đưa file đó vào classpath khi biên dịch, test, chạy.
- Tự tải mọi thư viện mà `commons-lang3` cần, gọi là **phụ thuộc bắc cầu**.

Code dùng được ngay:

```java
import org.apache.commons.lang3.StringUtils;

String name = StringUtils.capitalize("maven");   // "Maven"
```

Trong IntelliJ, sau khi sửa `pom.xml` phải bấm **Reload Maven Projects** thì IDE mới nhận thư viện mới.

---

## 1.2 Tìm thư viện trên Maven Central

Biết tên thư viện nhưng không biết tọa độ:

| Trang | Đặc điểm |
|---|---|
| `central.sonatype.com` | Trang tìm kiếm chính thức của Maven Central |
| `mvnrepository.com` | Dễ xem, có danh sách phiên bản, số dự án sử dụng, cảnh báo lỗ hổng bảo mật |
| Tài liệu chính thức của thư viện | Đáng tin nhất, thường có sẵn đoạn XML để chép |

Cách làm:

1. Tìm tên thư viện, ví dụ `jackson databind`.
2. Chọn đúng `groupId`, cẩn thận với bản fork hoặc bản giả mạo có tên gần giống.
3. Chọn **bản ổn định mới nhất**, tránh bản `-M1`, `-RC1`, `-alpha`.
4. Chép đoạn XML trong tab Maven vào `dependencies`.

IntelliJ hỗ trợ: trong `pom.xml` bấm Alt Insert, chọn **Dependency** để tìm và thêm trực tiếp.

---

## 1.3 Maven giải quyết phụ thuộc thế nào

```text
1. Đọc pom.xml, lấy danh sách phụ thuộc trực tiếp
2. Với mỗi phụ thuộc:
   a. Tìm trong ~/.m2/repository
   b. Không có: tải từ kho từ xa, mặc định Maven Central
   c. Tải cả file .pom của thư viện để biết nó cần thư viện nào
3. Lặp lại bước 2 cho mọi phụ thuộc bắc cầu
4. Giải quyết xung đột phiên bản, xem ghi chú 3
5. Lập classpath theo scope, xem ghi chú 2
```

Log khi tải:

```text
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/commons/commons-lang3/3.14.0/commons-lang3-3.14.0.pom
Downloaded from central: ... (31 kB at 120 kB/s)
```

Đã tải một lần thì mọi dự án trên máy dùng chung, không tải lại. Đây là lý do lần build đầu chậm còn các lần sau nhanh.

---

## 1.4 Các thẻ con của dependency

| Thẻ | Ý nghĩa | Mặc định |
|---|---|---|
| `groupId`, `artifactId` | Tọa độ | Bắt buộc |
| `version` | Phiên bản | Bắt buộc, trừ khi có `dependencyManagement` |
| `scope` | Phạm vi sử dụng, xem ghi chú 2 | `compile` |
| `type` | Loại file | `jar` |
| `classifier` | Biến thể: `sources`, `tests`, theo hệ điều hành | Không có |
| `optional` | Không truyền sang dự án dùng mình, xem ghi chú 3 | `false` |
| `exclusions` | Loại bỏ phụ thuộc bắc cầu, xem ghi chú 3 | Không có |

Ví dụ `type` là `pom` dùng khi import BOM, xem ghi chú 4.

---

## 1.5 Phụ thuộc vào dự án của chính mình

Dự án `order-service` muốn dùng code của dự án `shop-common` do mình viết:

```text
cd shop-common
mvn install           cài shop-common vào ~/.m2/repository
cd ../order-service
mvn package           tìm thấy shop-common trong ~/.m2
```

```xml
<dependency>
    <groupId>com.shop</groupId>
    <artifactId>shop-common</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

Quên `mvn install` ở `shop-common`:

```text
[ERROR] Failed to execute goal on project order-service: Could not resolve dependencies for project com.shop:order-service:jar:1.0.0-SNAPSHOT
```

Với nhiều dự án liên quan chặt, dùng **multi-module** thay vì `install` thủ công, xem phần 06-multi-module. Với cả nhóm, đẩy artifact lên kho chung như Nexus, xem phần 03 và 08.

---

## 1.6 Lỗi thường gặp

| Thông báo | Khi nào | Nguyên nhân |
|---|---|---|
| `Could not resolve dependencies ... was not found in https://repo.maven.apache.org/maven2` | Build | Sai tọa độ, sai phiên bản, hoặc thư viện không có trên Central |
| `... during a previous attempt. This failure was cached in the local repository` | Build | Lần trước tải lỗi, Maven ghi nhớ và không thử lại |
| `package org.apache.commons.lang3 does not exist` | Biên dịch | Chưa khai báo, sai scope, hoặc IDE chưa reload |
| `NoClassDefFoundError` | Chạy | Thư viện có lúc biên dịch nhưng thiếu lúc chạy |
| `NoSuchMethodError` | Chạy | Hai phiên bản xung đột, xem ghi chú 3 |

Lỗi tải đã lưu trong cache trông như sau:

```text
org.apache.commons:commons-lang3:jar:9.99.0 was not found in https://repo.maven.apache.org/maven2 during a previous attempt.
This failure was cached in the local repository and resolution is not reattempted until the update interval of central has elapsed or updates are forced
```

Sửa tọa độ cho đúng, rồi chạy `mvn -U` để buộc Maven thử lại. Cách mạnh tay hơn là xóa thư mục của thư viện đó trong `~/.m2/repository`.

---

## 1.7 Chọn thư viện thế nào

Mỗi phụ thuộc là thêm mã của người khác chạy trong ứng dụng của bạn. Trước khi thêm, cân nhắc:

| Tiêu chí | Câu hỏi |
|---|---|
| Có thật sự cần? | JDK đã có sẵn chưa? Ví dụ `String.isBlank`, `List.of`, `java.time` thay cho thư viện cũ |
| Còn được bảo trì? | Bản cuối phát hành khi nào? Có lỗ hổng bảo mật đã biết không? |
| Kéo theo bao nhiêu? | Xem `dependency:tree`: thêm một thư viện có thể kéo theo hàng chục jar |
| Giấy phép | Apache 2.0, MIT dùng thoải mái. GPL cần cẩn thận với sản phẩm thương mại |
| Phổ biến | Nhiều người dùng thì lỗi được phát hiện và sửa nhanh |

---

## 1.8 Câu hỏi ôn tập

1. Khai báo một phụ thuộc cần những thẻ nào? Thẻ nào có giá trị mặc định?
2. Tìm tọa độ của một thư viện ở đâu? Cần chú ý gì khi chọn phiên bản?
3. Mô tả các bước Maven giải quyết phụ thuộc.
4. Muốn dự án A dùng dự án B của chính mình thì làm thế nào?
5. Lỗi `was not found ... during a previous attempt` nghĩa là gì? Sửa thế nào?
6. `package ... does not exist` và `NoClassDefFoundError` khác nhau thế nào?
7. Cần cân nhắc gì trước khi thêm một thư viện mới?
