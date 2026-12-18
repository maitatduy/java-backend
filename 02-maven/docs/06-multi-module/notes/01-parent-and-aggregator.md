# 1. Parent và aggregator

## Mục lục

1. [Vì sao chia nhiều module](#11-vì-sao-chia-nhiều-module)
2. [Aggregator: thẻ modules](#12-aggregator-thẻ-modules)
3. [Parent: thẻ parent](#13-parent-thẻ-parent)
4. [relativePath](#14-relativepath)
5. [Kết hợp parent và aggregator](#15-kết-hợp-parent-và-aggregator)
6. [Cấu trúc thư mục chuẩn](#16-cấu-trúc-thư-mục-chuẩn)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao chia nhiều module

Một dự án lớn để chung một module gặp các vấn đề:

- Mọi class nhìn thấy nhau, không có ranh giới: tầng web gọi thẳng repository mà không ai ngăn.
- Sửa một dòng phải build lại toàn bộ.
- Không tách được phần dùng chung để dự án khác dùng lại.

Chia thành nhiều module, mỗi module là một dự án Maven có `pom.xml` riêng và tạo ra một artifact riêng:

| Lợi ích | Ví dụ |
|---|---|
| **Ranh giới rõ ràng** | `shop-domain` không phụ thuộc `shop-web`, nên domain không thể gọi controller |
| **Dùng lại** | `shop-common` được dự án khác khai báo như một thư viện |
| **Build một phần** | Chỉ build module đã sửa và module phụ thuộc nó |
| **Cấu hình chung** | Phiên bản Java, thư viện, plugin khai báo một lần ở parent |

Chia module có chi phí: nhiều file `pom.xml`, cấu trúc phức tạp hơn. Dự án nhỏ một người làm chưa cần.

---

## 1.2 Aggregator: thẻ modules

**Aggregator**, POM tổng hợp, liệt kê các module để **build cùng nhau** bằng một lệnh:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.shop</groupId>
    <artifactId>shop-parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>shop-api</module>
        <module>shop-common</module>
    </modules>
</project>
```

- `packaging` **bắt buộc** là `pom`.
- Mỗi `module` là **đường dẫn thư mục** tương đối, không phải `artifactId`. Thường đặt hai cái trùng tên cho dễ nhớ.
- Chạy `mvn install` ở thư mục gốc thì mọi module được build.

Thư mục module không tồn tại:

```text
[ERROR] Child module .../shop6/shop-x of .../shop6/pom.xml does not exist
```

---

## 1.3 Parent: thẻ parent

**Parent** là POM để module con **kế thừa** cấu hình:

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.shop</groupId>
        <artifactId>shop-parent</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>

    <artifactId>shop-api</artifactId>
</project>
```

- Module con **không cần** ghi `groupId`, `version`: kế thừa từ parent.
- `artifactId` **không** được kế thừa, mỗi module phải tự ghi.
- Parent cũng phải có `packaging` là `pom`.

Hai chiều khác nhau:

| | Aggregator | Parent |
|---|---|---|
| Thẻ | `modules` ở POM cha | `parent` ở POM con |
| Chiều | Cha biết con | Con biết cha |
| Mục đích | Build cùng nhau | Kế thừa cấu hình |

---

## 1.4 relativePath

Maven tìm POM parent theo thứ tự:

1. Thư mục chỉ bởi `relativePath`, mặc định là `../pom.xml`.
2. Local repository `~/.m2`.
3. Kho từ xa.

Ở mỗi bước, tọa độ phải **khớp** với khai báo trong thẻ `parent`. Ghi sai `version` của parent, kết quả thật:

```text
[FATAL] Non-resolvable parent POM for com.shop:shop-api:9.9: The following artifacts could not be resolved:
com.shop:shop-parent:pom:9.9 (absent)
```

Các trường hợp đặt `relativePath`:

| Trường hợp | Cách viết |
|---|---|
| Parent ở thư mục cha trực tiếp | Bỏ trống, dùng mặc định |
| Parent ở thư mục khác, ví dụ `../build/parent` | `<relativePath>../build/parent/pom.xml</relativePath>` |
| Parent lấy từ kho, như `spring-boot-starter-parent` | `<relativePath/>` để Maven không tìm trên đĩa |

Archetype Spring Initializr sinh sẵn `<relativePath/>` vì lý do thứ ba.

---

## 1.5 Kết hợp parent và aggregator

Thực tế thường dùng **một** POM gốc đóng **cả hai** vai trò:

```text
shop/
├── pom.xml              parent và aggregator: có modules, module con trỏ ngược về
├── shop-common/
│   └── pom.xml          parent là shop-parent
└── shop-api/
    └── pom.xml          parent là shop-parent
```

Tách riêng hai vai trò cũng hợp lệ, ví dụ:

- Parent POM của công ty đặt ở một repository riêng, nhiều dự án kế thừa, nhưng không aggregate các dự án đó.
- Một POM aggregator chỉ để build nhiều dự án độc lập cùng lúc, không chia sẻ cấu hình.

---

## 1.6 Cấu trúc thư mục chuẩn

```text
shop/
├── pom.xml
├── mvnw, mvnw.cmd, .mvn/
├── shop-common/
│   ├── pom.xml
│   └── src/main/java/com/shop/common/...
├── shop-domain/
│   ├── pom.xml
│   └── src/...
└── shop-app/
    ├── pom.xml
    └── src/...
```

Quy ước:

- Maven Wrapper và `.mvn/` đặt ở thư mục **gốc**, một lần cho cả dự án.
- Tên module có tiền tố chung như `shop-` để artifact không trùng với dự án khác.
- Package Java theo module: `com.shop.common`, `com.shop.domain`, tránh hai module có cùng package.
- Thư mục gốc **không** có `src`, vì `packaging` là `pom`.

---

## 1.7 Câu hỏi ôn tập

1. Chia dự án thành nhiều module mang lại lợi ích gì? Chi phí là gì?
2. Aggregator là gì? Thẻ `module` chứa gì?
3. Parent là gì? Module con kế thừa những tọa độ nào, phải tự ghi tọa độ nào?
4. Phân biệt aggregator và parent theo chiều quan hệ.
5. Maven tìm POM parent theo thứ tự nào? Khi nào dùng `<relativePath/>`?
6. Khi nào tách riêng parent và aggregator?
7. Vẽ cấu trúc thư mục chuẩn của dự án ba module.
