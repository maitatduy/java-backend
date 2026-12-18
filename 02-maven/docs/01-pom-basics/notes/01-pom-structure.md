# 1. Cấu trúc pom.xml

## Mục lục

1. [POM là gì](#11-pom-là-gì)
2. [Khung của một pom.xml](#12-khung-của-một-pomxml)
3. [Các nhóm thẻ](#13-các-nhóm-thẻ)
4. [modelVersion và namespace](#14-modelversion-và-namespace)
5. [Thông tin mô tả dự án](#15-thông-tin-mô-tả-dự-án)
6. [packaging](#16-packaging)
7. [Phần build](#17-phần-build)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 POM là gì

**POM**, Project Object Model, là mô hình dự án mà Maven đọc từ file `pom.xml`. Mọi lệnh `mvn` đều bắt đầu bằng việc đọc POM.

POM trả lời các câu hỏi:

| Câu hỏi | Thẻ |
|---|---|
| Dự án là gì, tên gì, phiên bản nào? | `groupId`, `artifactId`, `version`, `name` |
| Đóng gói thành gì? | `packaging` |
| Cần những thư viện nào? | `dependencies` |
| Build có gì khác quy ước? | `build`, `plugins` |
| Kế thừa từ đâu, gồm module con nào? | `parent`, `modules` |
| Cấu hình riêng cho từng môi trường? | `profiles` |

POM là **khai báo**, không phải kịch bản: không có lệnh `if`, vòng lặp hay thứ tự thực thi.

---

## 1.2 Khung của một pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- Kế thừa -->
    <parent>...</parent>

    <!-- Tọa độ -->
    <groupId>com.backend</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>jar</packaging>

    <!-- Mô tả -->
    <name>Order Service</name>
    <description>Quản lý đơn hàng</description>

    <!-- Biến -->
    <properties>...</properties>

    <!-- Phụ thuộc -->
    <dependencyManagement>...</dependencyManagement>
    <dependencies>...</dependencies>

    <!-- Build -->
    <build>...</build>

    <!-- Khác -->
    <modules>...</modules>
    <profiles>...</profiles>
    <repositories>...</repositories>
</project>
```

Thứ tự thẻ trên là **thứ tự khuyến nghị**. Maven chấp nhận thứ tự khác, nhưng giữ đúng thứ tự giúp mọi người đọc nhanh. Plugin `sortpom` có thể tự sắp xếp.

---

## 1.3 Các nhóm thẻ

| Nhóm | Thẻ | Học ở |
|---|---|---|
| Tọa độ | `groupId`, `artifactId`, `version`, `packaging`, `classifier` | Ghi chú 2 |
| Mô tả | `name`, `description`, `url`, `licenses`, `developers`, `scm` | Ghi chú này |
| Biến | `properties` | Ghi chú 3 |
| Phụ thuộc | `dependencies`, `dependencyManagement` | Phần 02-dependencies |
| Kho | `repositories`, `pluginRepositories`, `distributionManagement` | Phần 03-repositories |
| Build | `build`, `plugins`, `pluginManagement`, `resources` | Phần 04, 05 |
| Quan hệ | `parent`, `modules` | Phần 06-multi-module |
| Môi trường | `profiles` | Phần 07-profiles-and-resources |

---

## 1.4 modelVersion và namespace

```xml
<modelVersion>4.0.0</modelVersion>
```

- **Bắt buộc**, và với Maven 3 luôn là `4.0.0`. Đây là phiên bản của **định dạng POM**, không liên quan tới phiên bản Maven hay phiên bản dự án.
- Maven 4 vẫn đọc POM `4.0.0`, đồng thời giới thiệu thêm định dạng `4.1.0`.

Ba thuộc tính `xmlns`, `xmlns:xsi`, `xsi:schemaLocation` khai báo **lược đồ XML**. Maven vẫn build được khi thiếu chúng, nhưng IDE sẽ không gợi ý thẻ và không kiểm tra lỗi chính tả. Nên giữ lại.

---

## 1.5 Thông tin mô tả dự án

Không ảnh hưởng tới build, dùng cho tài liệu, báo cáo và khi phát hành thư viện lên Maven Central:

```xml
<name>Order Service</name>
<description>Dịch vụ quản lý đơn hàng</description>
<url>https://github.com/backend/order-service</url>
<inceptionYear>2026</inceptionYear>

<licenses>
    <license>
        <name>Apache License, Version 2.0</name>
        <url>https://www.apache.org/licenses/LICENSE-2.0</url>
    </license>
</licenses>

<scm>
    <url>https://github.com/backend/order-service</url>
    <connection>scm:git:https://github.com/backend/order-service.git</connection>
</scm>
```

| Thẻ | Khi nào cần |
|---|---|
| `name` | Nên có: hiện trong log `Building Order Service 1.0.0-SNAPSHOT` thay cho `artifactId` |
| `description` | Nên có |
| `url`, `licenses`, `developers`, `scm` | **Bắt buộc** khi phát hành lên Maven Central, xem phần 08 |

---

## 1.6 packaging

`packaging` quyết định **sản phẩm build ra** và **plugin nào chạy** ở từng phase:

| Giá trị | Sản phẩm | Dùng cho |
|---|---|---|
| `jar` | `.jar` | **Mặc định**. Thư viện, ứng dụng Spring Boot |
| `war` | `.war` | Ứng dụng web chạy trên Tomcat ngoài, xem module Servlets |
| `pom` | Không có file, chỉ POM | Parent POM, aggregator multi-module, BOM |
| `maven-plugin` | `.jar` chứa plugin | Viết plugin Maven riêng |
| `ear` | `.ear` | Java EE cũ |

```xml
<packaging>war</packaging>
```

Không khai báo thì là `jar`. Khi `packaging` là `pom`, Maven **bỏ qua** biên dịch và test của chính dự án đó, vì nó chỉ dùng để quản lý.

---

## 1.7 Phần build

Phần `build` chỉ chứa những gì **khác quy ước**:

```xml
<build>
    <finalName>order-service</finalName>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

| Thẻ trong `build` | Ý nghĩa |
|---|---|
| `finalName` | Tên file sản phẩm, mặc định `${artifactId}-${version}` |
| `plugins` | Thêm plugin hoặc cấu hình plugin có sẵn |
| `pluginManagement` | Khai báo phiên bản và cấu hình plugin cho module con |
| `resources`, `testResources` | Thư mục tài nguyên, lọc biến |
| `sourceDirectory`, `directory` | Đổi thư mục quy ước, hiếm khi dùng |

Chi tiết plugin ở phần 05-plugins.

---

## 1.8 Câu hỏi ôn tập

1. POM là gì? Kể sáu câu hỏi mà POM trả lời.
2. Vẽ khung một `pom.xml` với các nhóm thẻ chính theo thứ tự khuyến nghị.
3. `modelVersion` là gì? Có liên quan tới phiên bản Maven không?
4. Vì sao nên giữ các thuộc tính `xmlns` dù Maven vẫn build được khi thiếu?
5. Thẻ mô tả nào bắt buộc khi phát hành lên Maven Central?
6. Các giá trị `packaging` thường gặp và mặc định là gì? `packaging` là `pom` dùng khi nào?
7. Phần `build` chứa gì?
