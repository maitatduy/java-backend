# 4. Thiết kế cấu trúc dự án

## Mục lục

1. [Chia module theo tầng](#41-chia-module-theo-tầng)
2. [Chia module theo tính năng](#42-chia-module-theo-tính-năng)
3. [Spring Boot nhiều module](#43-spring-boot-nhiều-module)
4. [Parent POM hay BOM](#44-parent-pom-hay-bom)
5. [Parent POM của công ty](#45-parent-pom-của-công-ty)
6. [Sai lầm hay gặp](#46-sai-lầm-hay-gặp)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Chia module theo tầng

```text
shop/
├── shop-common/        tiện ích, exception chung, không phụ thuộc framework
├── shop-domain/        entity, logic nghiệp vụ, interface repository
├── shop-persistence/   cài đặt repository bằng JPA
├── shop-web/           controller, DTO, xử lý HTTP
└── shop-app/           class main, cấu hình, đóng gói jar chạy được
```

Chiều phụ thuộc **một chiều**:

```text
shop-app -> shop-web -> shop-domain -> shop-common
shop-app -> shop-persistence -> shop-domain
```

Lợi ích lớn nhất: **compiler kiểm tra kiến trúc**. `shop-domain` không có `shop-web` trên classpath, nên domain không thể import controller dù có muốn.

---

## 4.2 Chia module theo tính năng

```text
shop/
├── shop-common/
├── shop-order/         mọi tầng của nghiệp vụ đặt hàng
├── shop-catalog/       mọi tầng của nghiệp vụ sản phẩm
├── shop-payment/
└── shop-app/           ghép các tính năng thành một ứng dụng
```

| | Theo tầng | Theo tính năng |
|---|---|---|
| Ranh giới | Kỹ thuật: web, domain, persistence | Nghiệp vụ: order, catalog |
| Sửa một tính năng | Đụng nhiều module | Thường chỉ một module |
| Tách thành microservice sau này | Khó | **Dễ**, mỗi module gần như một service |
| Phù hợp | Dự án nhỏ, vừa | Dự án lớn, nhiều nhóm |

Hai cách có thể kết hợp: chia theo tính năng ở cấp trên, trong mỗi tính năng chia `api` và `impl`.

---

## 4.3 Spring Boot nhiều module

Parent của dự án kế thừa `spring-boot-starter-parent`:

```xml
<!-- shop/pom.xml -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.5.0</version>
    <relativePath/>
</parent>

<groupId>com.shop</groupId>
<artifactId>shop-parent</artifactId>
<version>1.0.0-SNAPSHOT</version>
<packaging>pom</packaging>
```

Chỉ module `shop-app` có `spring-boot-maven-plugin`:

```xml
<!-- shop-app/pom.xml -->
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Hai điểm hay sai:

1. Đặt `spring-boot-maven-plugin` trong `plugins` của parent: mọi module bị repackage, module thư viện không dùng được, xem phần 05.
2. Class `@SpringBootApplication` nằm ở package `com.shop.app` thì chỉ quét bean trong `com.shop.app`. Đặt class main ở package gốc `com.shop`, hoặc chỉ rõ `scanBasePackages`.

Nếu đã có parent của công ty, không kế thừa được `spring-boot-starter-parent`: import BOM `spring-boot-dependencies` trong `dependencyManagement` và tự khai báo phiên bản plugin.

---

## 4.4 Parent POM hay BOM

| | Parent POM | BOM |
|---|---|---|
| Cơ chế | Kế thừa, thẻ `parent` | Import trong `dependencyManagement` |
| Chia sẻ | Mọi thứ: phiên bản, plugin, properties, profile | **Chỉ** phiên bản thư viện |
| Số lượng | **Một** parent mỗi module | Import **nhiều** BOM |
| Ví dụ | `spring-boot-starter-parent` | `spring-boot-dependencies`, `testcontainers-bom` |

Mẫu phổ biến cho dự án nhiều module có phát hành thư viện:

```text
shop-bom/        packaging pom, chỉ dependencyManagement các module của shop
shop-parent/     parent cho các module, import shop-bom
shop-common/, shop-order/, ...
```

Dự án khác dùng thư viện của shop chỉ cần import `shop-bom`, không cần kế thừa parent.

---

## 4.5 Parent POM của công ty

Nhiều công ty có một parent chung, phát hành lên kho nội bộ, chứa:

- Phiên bản Java, encoding.
- Phiên bản mọi plugin trong `pluginManagement`.
- Luật enforcer: cấm SNAPSHOT khi phát hành, yêu cầu phiên bản Java tối thiểu.
- `distributionManagement` trỏ tới Nexus của công ty.
- Cấu hình chung cho JaCoCo, Checkstyle, SpotBugs.

Dự án kế thừa parent này với `relativePath` rỗng, lấy từ kho. Nâng phiên bản parent là cập nhật đồng loạt chuẩn build cho mọi dự án.

---

## 4.6 Sai lầm hay gặp

| Sai lầm | Hậu quả | Cách đúng |
|---|---|---|
| Chia quá nhiều module nhỏ | Nhiều file `pom.xml`, build chậm, khó hiểu | Bắt đầu ít module, tách khi có lý do |
| Đặt thư viện vào `dependencies` của parent | Mọi module kéo thư viện không cần | `dependencyManagement` |
| Module `common` chứa mọi thứ | Thành thùng rác, mọi module phụ thuộc mọi thứ | Chỉ chứa thứ thật sự dùng chung, không phụ thuộc framework |
| Hai module cùng package Java | Lỗi split package với module system, khó tìm class | Package theo module |
| Spring Boot plugin ở parent | Module thư viện bị repackage | Chỉ ở module app |
| Ghi cứng phiên bản module | Quên sửa khi nâng phiên bản | `${project.version}` |
| `cd` vào module rồi build | Dùng bản cũ trong `~/.m2` của module khác | Build từ gốc với `-pl -am` |

---

## 4.7 Câu hỏi ôn tập

1. Chia module theo tầng gồm những module nào? Chiều phụ thuộc thế nào?
2. Compiler giúp kiểm tra kiến trúc thế nào khi chia module?
3. So sánh chia theo tầng và theo tính năng.
4. Cấu hình Spring Boot nhiều module: parent kế thừa gì, plugin đặt ở đâu?
5. Không kế thừa được `spring-boot-starter-parent` thì làm gì?
6. Parent POM khác BOM thế nào? Khi nào cần cả hai?
7. Parent POM của công ty thường chứa những gì?
8. Kể bốn sai lầm hay gặp khi thiết kế dự án nhiều module.
