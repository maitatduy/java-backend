# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp khi chạy](#53-lỗi-thường-gặp-khi-chạy)
4. [Cách chạy](#54-cách-chạy)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.springframework.configuration`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi cách cấu hình một package nhỏ.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
src/main/java/com/backend/springframework/
└── configuration/
    ├── theory/
    │   ├── xml/
    │   │   ├── Clock.java
    │   │   ├── SystemClock.java
    │   │   ├── ReportService.java
    │   │   └── XmlConfigApp.java
    │   ├── scan/
    │   │   ├── ScanConfig.java
    │   │   ├── OrderService.java
    │   │   ├── OrderRepository.java
    │   │   └── ComponentScanApp.java
    │   ├── javaconfig/
    │   │   ├── AppConfig.java
    │   │   ├── DataConfig.java
    │   │   ├── ServiceConfig.java
    │   │   └── JavaConfigApp.java
    │   └── qualifier/
    │       ├── PaymentMethod.java
    │       ├── CardPayment.java
    │       ├── WalletPayment.java
    │       ├── Fast.java
    │       └── QualifierApp.java
    └── exercises/
        ├── Ex01XmlBeans.java
        ├── Ex02SameAppThreeWays.java
        ├── Ex03ScanFilter.java
        ├── Ex04BeanNameConflict.java
        ├── Ex05ConfigurationProxy.java
        ├── Ex06LibraryBean.java
        ├── Ex07PrimaryAndQualifier.java
        ├── Ex08CustomQualifier.java
        └── Ex09GenericMatching.java

src/main/resources/
└── configuration/
    └── beans.xml
```

Quy tắc đặt tên và tổ chức:

- Mỗi package con trong `theory` có một class `...App` chứa `main` và chỉ quét đúng package đó, để bean của các cách cấu hình không lẫn vào nhau.
- File XML đặt trong `src/main/resources/configuration/` và nạp bằng `new ClassPathXmlApplicationContext("configuration/beans.xml")`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài. Bài cần nhiều class dùng class lồng static.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `xml/*`, `beans.xml` | Ghi chú 1 | Bean với `constructor-arg`, `property`, một `<list>` |
| `scan/*` | Ghi chú 2 | `@Service`, `@Repository`, `@ComponentScan` có `excludeFilters` |
| `javaconfig/*` | Ghi chú 3 | `@Bean Clock`, `@Import`, in class của `AppConfig` để thấy CGLIB |
| `qualifier/*` | Ghi chú 4 | `@Primary`, `@Qualifier` theo tên, qualifier `@Fast` |

Gợi ý khi viết:

- Trong mỗi `App`, in danh sách bean đã lọc bỏ bean nội bộ để thấy cách cấu hình đó tạo ra những gì.
- In `ctx.getBean(AppConfig.class).getClass().getName()` để thấy tên class proxy chứa `$$SpringCGLIB$$`.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `IOException parsing XML document from class path resource` | Sai đường dẫn file XML | Kiểm tra file nằm trong `src/main/resources` |
| `ClassNotFoundException` từ XML | Sai tên class đầy đủ trong `class="..."` | Chép đúng package và tên class |
| `Invalid property 'x' of bean class` | Thiếu setter `setX` | Thêm setter hoặc sửa tên trong `<property>` |
| `ConflictingBeanDefinitionException` | Hai class trùng tên ở hai package được quét | Đặt tên bean riêng |
| `NoUniqueBeanDefinitionException` | Thiếu `@Primary`, `@Qualifier` | Xem ghi chú 4 |
| `@Bean method ... must not be private or final` | Method `@Bean` trong `@Configuration` là `private` | Bỏ `private` |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`, hoặc bằng Maven từ thư mục gốc của `12-spring-framework`:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.configuration.theory.javaconfig.JavaConfigApp"
```

Bước `compile` của Maven chép file trong `src/main/resources` vào `target/classes`. Nếu sửa XML mà chạy thấy chưa đổi, chạy lại `mvn compile` hoặc Rebuild trong IntelliJ.

---

## 5.5 Bài tập

1. **Bean bằng XML:** khai báo `GreetingService` nhận `Clock` qua `constructor-arg` và một `List<String>` tên người qua `property`. In lời chào cho từng người.
2. **Một ứng dụng ba cách:** viết `UserRepository` và `UserService` rồi cấu hình bằng cả XML, quét annotation, Java config. Ghi nhận xét về độ dài và mức kiểm tra lúc biên dịch.
3. **Lọc khi quét:** trong một package có ba class `@Component` và hai class tên kết thúc bằng `Stub` không có annotation. Viết `@ComponentScan` loại một class bằng `ASSIGNABLE_TYPE` và nạp hai class `Stub` bằng `REGEX`.
4. **Trùng tên bean:** tạo hai class `Validator` ở hai package con cùng có `@Component`. Ghi lại lỗi và sửa bằng tên riêng.
5. **Proxy của @Configuration:** trong class cấu hình, `@Bean B` gọi thẳng `a()`. In `ctx.getBean(A.class) == ctx.getBean(B.class).getA()`. Chạy với `@Configuration`, rồi với `@Configuration(proxyBeanMethods = false)`, rồi với `@Component`. Giải thích ba kết quả.
6. **Bean từ thư viện:** khai báo `@Bean Clock` và một `OrderService` có method `isWeekend()` dùng `LocalDate.now(clock)`. Trong `main`, tạo `OrderService` với `Clock.fixed` vào một ngày Chủ nhật và kiểm tra kết quả.
7. **Primary và Qualifier:** ba cài đặt `NotificationChannel`: email, SMS, push. Đặt email là `@Primary`. Một service nhận mặc định, một service nhận SMS bằng `@Qualifier`, một service nhận tất cả qua `List`.
8. **Qualifier tự định nghĩa:** chuyển `@Qualifier("sms")` ở bài 7 thành annotation `@Sms`. Thử gõ sai tên để thấy lỗi biên dịch.
9. **Khớp generic:** viết `Exporter<T>` với `CsvUserExporter implements Exporter<User>` và `CsvOrderExporter implements Exporter<Order>`. Tiêm `Exporter<User>` không cần qualifier.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Ba cách cấu hình bean và khi nào dùng cách nào.
- Spring quét những package nào và vì sao bean có thể không được tìm thấy.
- Vì sao `@Configuration` cần proxy CGLIB và hậu quả khi thiếu nó.
- Cách chọn một bean trong nhiều bean cùng kiểu, và cái nào thắng khi dùng cùng lúc.
