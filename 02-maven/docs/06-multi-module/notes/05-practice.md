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
├── 05-plugins/
└── 06-multi-module/
    ├── theory/
    │   ├── shop-basic/              parent, shop-common, shop-api
    │   ├── shop-layered/            common, domain, persistence, web, app
    │   ├── shop-revision/           ${revision} và flatten
    │   └── shop-boot/               Spring Boot nhiều module
    └── exercises/
        ├── ex01-first-multi-module/
        ├── ex02-reactor-order/
        ├── ex03-partial-build/
        ├── ex04-shared-versions/
        ├── ex05-parent-plugins/
        ├── ex06-break-the-cycle/
        ├── ex07-resume-build/
        ├── ex08-revision/
        ├── ex09-boot-multi-module/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `shop-basic` | Ghi chú 1, 2, 3 | `Money` trong `shop-common`, `shop-api` dùng `Money`, thứ tự reactor |
| `shop-layered` | Ghi chú 4 | Domain không import được class của web |
| `shop-revision` | Ghi chú 2 | `-Drevision=...`, POM đã cài trong `~/.m2` có và không có flatten |
| `shop-boot` | Ghi chú 4 | Chỉ `shop-app` là jar Spring Boot, các module khác là jar thường |

Class mẫu cho `shop-common`:

```java
package com.shop.common;

public record Money(long amount, String currency) {
    public Money plus(Money other) {
        return new Money(amount + other.amount, currency);
    }
}
```

---

## 5.3 Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `Child module ... does not exist` | Sai tên thư mục trong `module` | Sửa đường dẫn |
| `Non-resolvable parent POM` | Sai tọa độ parent, sai `relativePath` | Kiểm tra `groupId`, `artifactId`, `version` của parent |
| `'packaging' with value 'jar' is invalid. Aggregator projects require 'pom'` | Parent có `packaging` là `jar` | Đổi thành `pom` |
| `Could not resolve dependencies for project ... shop-api` | Build module riêng lẻ khi module phụ thuộc chưa cài | `-pl shop-api -am` từ gốc |
| `cyclic reference` | Hai module phụ thuộc nhau | Chuyển class chung xuống module thấp hơn |
| Module con nhận thư viện không cần | Thư viện đặt trong `dependencies` của parent | `dependencyManagement` |
| Plugin chạy ở cả parent | Plugin trong `plugins` của parent | `pluginManagement` hoặc `inherited` |
| Dự án khác báo không tìm được parent `${revision}` | Thiếu flatten | `flatten-maven-plugin` |
| Class của module khác không thấy | Module đó bị Spring Boot repackage | Plugin chỉ ở module app |
| Đổi code `common`, module khác vẫn dùng bản cũ | `cd` vào module rồi build, lấy bản trong `~/.m2` | Build từ gốc |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn validate
mvn install
mvn compile -pl shop-api
mvn compile -pl shop-api -am
mvn compile -pl shop-common -amd
mvn compile -pl '!shop-api'
mvn install -rf :shop-api
mvn -T 1C install
mvn help:effective-pom -pl shop-api
mvn dependency:tree -pl shop-api
mvn validate -Drevision=2.0.0
mvn versions:set -DnewVersion=1.1.0-SNAPSHOT
```

---

## 5.5 Bài tập

1. **Dự án nhiều module đầu tiên**: tạo `shop-basic` gồm parent, `shop-common`, `shop-api`. `shop-api` có class main in ra tổng hai `Money`. Build từ gốc và chạy.

2. **Thứ tự reactor**: đảo thứ tự trong `modules`, quan sát `Reactor Build Order`. Thêm module `shop-report` không phụ thuộc ai, xem nó nằm ở đâu.

3. **Build một phần**: chạy `-pl shop-api` khi `~/.m2` chưa có `shop-common`, đọc lỗi. Sửa bằng `-am`. Thử `-amd` từ `shop-common`.

4. **Phiên bản dùng chung**: khai báo `commons-lang3` và `junit-jupiter` trong `dependencyManagement` của parent. Chỉ `shop-api` dùng `commons-lang3`, mọi module dùng JUnit. Kiểm chứng bằng `dependency:tree` từng module.

5. **Plugin ở parent**: đặt `antrun` in tên module trong `plugins` của parent. Quan sát ở mọi module, rồi dùng `inherited` là `false`, rồi chuyển sang `pluginManagement` và chỉ bật ở `shop-api`.

6. **Gỡ vòng lặp**: cố ý cho `shop-common` phụ thuộc `shop-api`, đọc lỗi. Gỡ bằng cách tách interface ra module mới.

7. **Tiếp tục sau lỗi**: dự án năm module, cố ý gây lỗi biên dịch ở module thứ tư. Dùng lệnh Maven gợi ý để tiếp tục sau khi sửa. So sánh thời gian với build lại từ đầu.

8. **revision**: chuyển `shop-basic` sang `${revision}`. Cài với `-Drevision=3.0.0`, mở POM trong `~/.m2` xem nội dung. Thêm flatten và cài lại.

9. **Spring Boot nhiều module**: dựng `shop-boot` theo ghi chú 4, có một REST endpoint trả `Money`. Chỉ `shop-app` có plugin Spring Boot. Chạy `java -jar shop-app/target/shop-app-*.jar`.

10. **Tìm bug**: dự án sau có năm vấn đề, hãy tìm và sửa:

```xml
<!-- shop/pom.xml -->
<groupId>com.shop</groupId>
<artifactId>shop-parent</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>jar</packaging>
<modules>
    <module>common</module>
    <module>shop-app</module>
</modules>
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>

<!-- shop-app/pom.xml -->
<dependency>
    <groupId>com.shop</groupId>
    <artifactId>shop-common</artifactId>
    <version>1.0.0</version>
</dependency>
```

Biết rằng thư mục module trên đĩa tên là `shop-common`.

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Aggregator và parent, `packaging` là `pom`, `relativePath`.
- Phần được kế thừa, `dependencyManagement` và `pluginManagement` ở parent, `inherited`.
- Phụ thuộc giữa module, `${project.version}`, `${revision}` và flatten.
- Reactor, thứ tự build, `-pl`, `-am`, `-amd`, `-rf`, `!module`, `-T`.
- Vòng lặp phụ thuộc và cách gỡ.
- Chia theo tầng và theo tính năng, Spring Boot nhiều module, parent và BOM.
