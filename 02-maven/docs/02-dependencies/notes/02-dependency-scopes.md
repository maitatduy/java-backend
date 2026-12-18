# 2. Scope

## Mục lục

1. [Scope là gì](#21-scope-là-gì)
2. [Sáu scope](#22-sáu-scope)
3. [Scope và classpath](#23-scope-và-classpath)
4. [compile, provided, runtime, test trong thực tế](#24-compile-provided-runtime-test-trong-thực-tế)
5. [system và import](#25-system-và-import)
6. [Scope lan truyền qua phụ thuộc bắc cầu](#26-scope-lan-truyền-qua-phụ-thuộc-bắc-cầu)
7. [Chọn sai scope](#27-chọn-sai-scope)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Scope là gì

**Scope** trả lời: thư viện này cần **lúc nào**?

- Lúc biên dịch code chính?
- Lúc chạy test?
- Lúc chạy ứng dụng thật?
- Có đóng gói vào sản phẩm không?

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.0</version>
    <scope>test</scope>
</dependency>
```

Không ghi `scope` thì mặc định là `compile`.

---

## 2.2 Sáu scope

| Scope | Ý nghĩa | Ví dụ |
|---|---|---|
| **`compile`** | Cần ở mọi nơi. **Mặc định** | Spring, Jackson, `commons-lang3` |
| **`provided`** | Cần lúc biên dịch, nhưng **môi trường chạy đã có sẵn** | Servlet API khi deploy `war` lên Tomcat, Lombok |
| **`runtime`** | **Không** cần lúc biên dịch, chỉ cần lúc chạy | JDBC driver như `mysql-connector-j`, `postgresql` |
| **`test`** | Chỉ cho code test | JUnit, Mockito, AssertJ, Testcontainers |
| `system` | Như `provided` nhưng lấy jar từ đường dẫn trên máy | Đã lỗi thời, tránh dùng |
| `import` | Chỉ dùng trong `dependencyManagement` để nhập BOM | Spring Boot BOM, xem ghi chú 4 |

---

## 2.3 Scope và classpath

Maven có ba classpath. Dấu có nghĩa là thư viện nằm trên classpath đó:

| Scope | Biên dịch code chính | Biên dịch và chạy test | Chạy, đóng gói |
|---|---|---|---|
| `compile` | Có | Có | Có |
| `provided` | Có | Có | **Không** |
| `runtime` | **Không** | Có | Có |
| `test` | **Không** | Có | **Không** |

"Đóng gói" ở đây là khi plugin tạo fat jar hoặc `war` gom thư viện vào: Spring Boot plugin, shade, war plugin đều tuân theo bảng này.

---

## 2.4 compile, provided, runtime, test trong thực tế

**provided**: Servlet API khi deploy `war` lên Tomcat ngoài. Code cần `HttpServlet` để biên dịch, nhưng Tomcat đã có sẵn file jar đó. Đóng gói thêm sẽ gây xung đột class.

```xml
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>
```

Lombok cũng thường để `provided`: chỉ cần lúc biên dịch để sinh getter, setter.

**runtime**: JDBC driver. Code chỉ dùng interface `java.sql.Connection`, `DataSource`, không bao giờ `import com.mysql...`. Driver chỉ cần khi chạy.

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.1.0</version>
    <scope>runtime</scope>
</dependency>
```

Đã thử: dùng `StringUtils` trong code chính trong khi `commons-lang3` có scope `runtime`:

```text
[ERROR] .../A.java:[1,64] package org.apache.commons.lang3 does not exist
```

`runtime` **ngăn** code phụ thuộc trực tiếp vào cài đặt cụ thể, giúp đổi MySQL sang PostgreSQL mà không sửa code.

**test**: thư viện kiểm thử không bao giờ nên lọt vào sản phẩm.

---

## 2.5 system và import

**system**: trỏ tới file jar trên máy.

```xml
<dependency>
    <groupId>com.vendor</groupId>
    <artifactId>legacy-sdk</artifactId>
    <version>1.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/legacy-sdk.jar</systemPath>
</dependency>
```

**Tránh dùng**: Maven cảnh báo, không truyền sang dự án khác, không được đóng gói. Thay bằng:

```text
mvn install:install-file -Dfile=lib/legacy-sdk.jar -DgroupId=com.vendor -DartifactId=legacy-sdk -Dversion=1.0 -Dpackaging=jar
```

hoặc đẩy jar lên kho nội bộ của công ty.

**import**: chỉ hợp lệ với `type` là `pom` trong `dependencyManagement`, dùng để nhập BOM. Xem ghi chú 4.

---

## 2.6 Scope lan truyền qua phụ thuộc bắc cầu

Dự án `top` dùng `mid`. Thư viện `mid` có các phụ thuộc với scope khác nhau. Kết quả đã chạy thử:

```text
mid khai báo:  log compile, rt runtime, prov provided, tst test, opt optional

top -> mid compile:
\- demo.lib:mid:jar:1.0:compile
   +- demo.lib:rt:jar:1.0:runtime
   \- demo.lib:log:jar:1.0:compile
```

Quan sát:

- `provided`, `test` và `optional` của `mid` **không truyền** sang `top`.
- `compile` và `runtime` truyền sang.

Scope cuối cùng của phụ thuộc bắc cầu phụ thuộc cả scope mà `top` dùng `mid`:

| `top` dùng `mid` với | `mid` cần X với `compile` | `mid` cần X với `runtime` |
|---|---|---|
| `compile` | `compile` | `runtime` |
| `runtime` | `runtime` | `runtime` |
| `provided` | `provided` | `provided` |
| `test` | `test` | `test` |

Nhớ nhanh: scope bắc cầu **không bao giờ rộng hơn** scope mà bạn khai báo cho phụ thuộc trực tiếp.

---

## 2.7 Chọn sai scope

| Sai | Hậu quả |
|---|---|
| JUnit để `compile` | JUnit lọt vào fat jar, sản phẩm phình to, code chính vô tình dùng được class test |
| Servlet API để `compile` khi deploy `war` | Xung đột với bản của Tomcat, lỗi `ClassCastException` lạ |
| JDBC driver để `test` | Test chạy được, ứng dụng thật báo `No suitable driver` |
| Thư viện code chính dùng lại để `runtime` | Lỗi biên dịch `package ... does not exist` |
| Lombok để `compile` | Không hỏng, nhưng thêm jar thừa vào sản phẩm |

Kiểm tra scope thực tế bằng `mvn dependency:tree`: cột cuối mỗi dòng là scope.

---

## 2.8 Câu hỏi ôn tập

1. Scope trả lời câu hỏi gì? Scope mặc định là gì?
2. Kể sáu scope và ví dụ cho từng scope.
3. Lập bảng scope và ba classpath.
4. Vì sao Servlet API để `provided`? Vì sao JDBC driver để `runtime`?
5. Vì sao nên tránh `system`? Thay bằng gì?
6. Scope nào không truyền qua phụ thuộc bắc cầu?
7. `top` dùng `mid` với scope `test`, phụ thuộc `compile` của `mid` có scope gì trong `top`?
8. Chọn sai scope gây những hậu quả gì?
