# 3. Cấu trúc thư mục chuẩn

## Mục lục

1. [Convention over configuration](#31-convention-over-configuration)
2. [Cây thư mục chuẩn](#32-cây-thư-mục-chuẩn)
3. [Code chính và code test](#33-code-chính-và-code-test)
4. [Thư mục resources](#34-thư-mục-resources)
5. [Thư mục target](#35-thư-mục-target)
6. [Package và đường dẫn thư mục](#36-package-và-đường-dẫn-thư-mục)
7. [Ghi đè quy ước](#37-ghi-đè-quy-ước)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Convention over configuration

Maven quy định sẵn **mọi thứ nằm ở đâu**. Dự án tuân theo quy ước thì `pom.xml` không cần một dòng cấu hình thư mục nào.

Lợi ích:

- Mở bất kỳ dự án Maven nào cũng biết ngay code ở đâu, test ở đâu.
- IDE, CI, plugin đều dựa vào quy ước này.
- Gradle và Spring Boot cũng dùng đúng cấu trúc này.

---

## 3.2 Cây thư mục chuẩn

```text
demo/
├── pom.xml                         mô tả dự án
├── src/
│   ├── main/
│   │   ├── java/                   code chính
│   │   │   └── com/backend/demo/App.java
│   │   └── resources/              file cấu hình, template, SQL đi kèm code chính
│   │       └── application.properties
│   └── test/
│       ├── java/                   code test
│       │   └── com/backend/demo/AppTest.java
│       └── resources/              file cấu hình riêng cho test
├── target/                         kết quả build, tự sinh, không commit
├── .gitignore
└── README.md
```

| Thư mục | Chứa | Vào file jar? |
|---|---|---|
| `src/main/java` | Code chính | Có, dạng `.class` |
| `src/main/resources` | File cấu hình, dữ liệu | Có, chép nguyên |
| `src/test/java` | Code test | **Không** |
| `src/test/resources` | Dữ liệu test | **Không** |
| `target` | Mọi thứ Maven sinh ra | Chính là nơi chứa jar |

Một số thư mục ít gặp hơn: `src/main/webapp` cho dự án `war`, `src/it` cho test tích hợp, `src/main/filters` cho file lọc.

---

## 3.3 Code chính và code test

Code test **tách riêng** khỏi code chính nhưng dùng **cùng package**:

```text
src/main/java/com/backend/demo/PriceCalculator.java
src/test/java/com/backend/demo/PriceCalculatorTest.java
```

Cùng package nên test gọi được method `package-private`, không cần để mọi thứ `public`.

Hai classpath khác nhau:

| Classpath | Gồm | Dùng khi |
|---|---|---|
| Compile classpath | `target/classes` và phụ thuộc scope `compile`, `provided` | Biên dịch code chính |
| Test classpath | `target/test-classes`, `target/classes`, mọi phụ thuộc kể cả scope `test` | Biên dịch và chạy test |

Hệ quả:

- Code test dùng được class của code chính.
- Code chính **không** dùng được class của code test, cũng không dùng được thư viện scope `test` như JUnit. Viết `import org.junit...` trong `src/main/java` sẽ lỗi biên dịch.

---

## 3.4 Thư mục resources

File trong `src/main/resources` được chép **nguyên cấu trúc** vào `target/classes`, rồi vào gốc file jar. Đọc bằng classpath, không bằng đường dẫn file:

```java
try (InputStream in = App.class.getResourceAsStream("/application.properties")) {
    Properties props = new Properties();
    props.load(in);
}
```

```text
src/main/resources/application.properties    ->  target/classes/application.properties
src/main/resources/db/schema.sql             ->  target/classes/db/schema.sql
```

Sai lầm thường gặp:

| Sai | Đúng |
|---|---|
| Đặt `config.properties` cạnh file `.java` trong `src/main/java` | Đặt trong `src/main/resources` |
| `new FileReader("src/main/resources/config.properties")` | `getResourceAsStream("/config.properties")`, vì khi chạy từ jar không có thư mục `src` |

Maven có thể **thay biến** trong file resources lúc build, gọi là filtering, xem phần 07-profiles-and-resources.

---

## 3.5 Thư mục target

Sau `mvn package`:

```text
target/
├── classes/                    .class của code chính và resources
├── test-classes/               .class của code test
├── generated-sources/          code sinh tự động, ví dụ từ annotation processor
├── maven-status/               trạng thái biên dịch tăng dần
├── surefire-reports/           kết quả test dạng txt và xml
├── maven-archiver/pom.properties
└── demo-1.0-SNAPSHOT.jar       sản phẩm cuối
```

Quy tắc:

- `target` **luôn** được sinh lại được từ mã nguồn, nên **không commit**. Thêm `target/` vào `.gitignore`.
- `mvn clean` xóa toàn bộ `target`. Dùng khi build cho kết quả lạ, ví dụ class đã xóa nhưng vẫn còn trong `target/classes`.
- Đọc `target/surefire-reports` khi test hỏng trên máy CI.

---

## 3.6 Package và đường dẫn thư mục

Tên package phải khớp đường dẫn **tính từ** `src/main/java`:

```text
package com.backend.demo.order;
->  src/main/java/com/backend/demo/order/OrderService.java
```

Quy ước đặt tên package giống `groupId`: tên miền đảo ngược, rồi tên dự án:

| `groupId` | `artifactId` | Package gốc |
|---|---|---|
| `com.backend` | `demo` | `com.backend.demo` |
| `vn.shop` | `order-service` | `vn.shop.order` |

Lỗi thường gặp: đặt file ở `src/main/java/App.java` nhưng khai báo `package com.backend;`. `javac` vẫn có thể biên dịch nhưng IDE báo lỗi và class nằm sai chỗ trong jar.

---

## 3.7 Ghi đè quy ước

Có thể đổi quy ước trong `pom.xml`, chủ yếu khi chuyển dự án cũ sang Maven:

```xml
<build>
    <sourceDirectory>src</sourceDirectory>
    <testSourceDirectory>test</testSourceDirectory>
    <directory>build</directory>
    <finalName>shop</finalName>
</build>
```

| Thẻ | Mặc định |
|---|---|
| `sourceDirectory` | `src/main/java` |
| `testSourceDirectory` | `src/test/java` |
| `directory` | `target` |
| `finalName` | `${artifactId}-${version}` |

Lời khuyên: **đừng đổi** trừ khi bắt buộc. Riêng `finalName` thường được đổi để tên jar gọn, ví dụ `app.jar` cho Dockerfile.

Giá trị mặc định này đến từ **Super POM**, POM gốc mà mọi dự án ngầm kế thừa. Xem bằng lệnh `mvn help:effective-pom`, chi tiết ở phần 01.

---

## 3.8 Câu hỏi ôn tập

1. Vẽ cây thư mục chuẩn của một dự án Maven.
2. Thư mục nào được đóng gói vào jar, thư mục nào không?
3. Vì sao code test đặt cùng package với code chính?
4. Vì sao code trong `src/main/java` không dùng được JUnit?
5. Đọc file trong `src/main/resources` thế nào cho đúng? Vì sao không dùng `FileReader` với đường dẫn `src/...`?
6. Có nên commit thư mục `target` không? Khi nào cần `mvn clean`?
7. Giá trị mặc định của `finalName` là gì?
