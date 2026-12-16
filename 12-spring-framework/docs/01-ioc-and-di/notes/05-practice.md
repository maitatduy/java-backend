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

Đặt code của phần này trong package `com.backend.springframework.ioc`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
src/main/java/com/backend/springframework/
└── ioc/
    ├── theory/
    │   ├── manual/
    │   │   ├── MessageSender.java
    │   │   ├── EmailSender.java
    │   │   ├── NotificationService.java
    │   │   └── ManualWiringApp.java
    │   ├── ConstructorInjectionDemo.java
    │   ├── SetterInjectionDemo.java
    │   ├── FieldInjectionDemo.java
    │   ├── OptionalDependencyDemo.java
    │   ├── CollectionInjectionDemo.java
    │   └── CircularDependencyDemo.java
    └── exercises/
        ├── Ex01ManualWiring.java
        ├── Ex02SpringWiring.java
        ├── Ex03FakeForTest.java
        ├── Ex04MultipleConstructors.java
        ├── Ex05FieldInjectionNull.java
        ├── Ex06OptionalCache.java
        ├── Ex07PaymentStrategy.java
        ├── Ex08OrderedFilters.java
        └── Ex09BreakCycle.java
```

Quy tắc đặt tên và tổ chức:

- Package `manual` không dùng annotation nào của Spring, để thấy DI là thiết kế chứ không phải tính năng của framework.
- Mỗi file `Demo` tự chứa các class nhỏ dưới dạng class lồng static và tự tạo context từ chính các class đó, ví dụ `new AnnotationConfigApplicationContext(Repo.class, Service.class)`. Cách này giúp các demo không quét nhầm bean của nhau.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `manual/*` | Ghi chú 1 | Interface, hai cài đặt, service nhận phụ thuộc qua constructor, `main` tự lắp ráp |
| `ConstructorInjectionDemo.java` | Ghi chú 2 | Một constructor không `@Autowired`, field `final` |
| `SetterInjectionDemo.java` | Ghi chú 2 | Setter có `required = false` và giá trị mặc định |
| `FieldInjectionDemo.java` | Ghi chú 2 | `@Autowired` trên field, tạo bằng `new` để thấy `null` |
| `OptionalDependencyDemo.java` | Ghi chú 3 | `Optional`, `@Nullable`, `ObjectProvider` khi không có bean |
| `CollectionInjectionDemo.java` | Ghi chú 3 | Tiêm `List`, `Map`, sắp xếp bằng `@Order` |
| `CircularDependencyDemo.java` | Ghi chú 4 | Vòng tròn qua constructor gây lỗi, sửa bằng `@Lazy` |

Gợi ý khi viết:

- Mỗi constructor in một dòng như `System.out.println("Tạo OrderService");` để thấy thứ tự Spring tạo bean.
- Với demo gây lỗi, bọc việc tạo context trong `try` và `catch (Exception e)`, in `e.getClass().getSimpleName()` và `e.getMessage()`.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException` | Bean phụ thuộc chưa được đăng ký vào context | Thêm class vào `AnnotationConfigApplicationContext` hoặc thêm `@Component` |
| `NoUniqueBeanDefinitionException` | Nhiều cài đặt của cùng interface | `@Primary`, `@Qualifier` hoặc tiêm `List` |
| `No default constructor found` | Nhiều constructor không có `@Autowired` | Đánh dấu constructor cần dùng |
| `BeanCurrentlyInCreationException` | Vòng tròn qua constructor | Xem ghi chú 4 |
| `NullPointerException` trong bean | Tạo bean bằng `new` hoặc tiêm field static | Lấy bean từ context, bỏ `static` |
| Class lồng không được quét | Class lồng không `static` | Thêm `static` vào class lồng |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`, hoặc bằng Maven từ thư mục gốc của `12-spring-framework`:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.ioc.theory.ConstructorInjectionDemo"
```

Package `manual` không cần Spring, có thể chạy thẳng file nguồn nếu gom các class vào một file:

```powershell
java src/main/java/com/backend/springframework/ioc/exercises/Ex01ManualWiring.java
```

---

## 5.5 Bài tập

1. **Lắp ráp bằng tay:** viết `Logger` là interface với hai cài đặt `ConsoleLogger`, `FileLogger`, và `UserService` nhận `Logger` qua constructor. Lắp ráp trong `main` không dùng Spring. Đổi sang `FileLogger` mà không sửa `UserService`.
2. **Lắp ráp bằng Spring:** chuyển bài 1 sang Spring với `@Component`. So sánh xem `UserService` có phải sửa dòng nào không.
3. **Bản giả để test:** viết `FakeLogger` lưu các dòng log vào `List`. Trong `main`, tạo `UserService` với `FakeLogger` và kiểm tra danh sách sau khi gọi method.
4. **Nhiều constructor:** viết class có hai constructor, không đánh dấu gì, không có constructor rỗng. Chạy để thấy lỗi, rồi sửa bằng `@Autowired`.
5. **Field injection và null:** viết bean dùng `@Autowired` trên field. Lấy bean từ context thì chạy đúng, tạo bằng `new` thì gặp `NullPointerException`. Viết lại bằng constructor injection.
6. **Phụ thuộc tùy chọn:** viết `ProductService` nhận `Cache` tùy chọn bằng ba cách: `Optional`, `@Nullable`, `ObjectProvider`. Chạy khi có và khi không có bean `Cache`.
7. **Strategy với Map:** viết interface `ShippingFee` với ba cài đặt `standard`, `express`, `sameDay`. Viết `ShippingCalculator` nhận `Map<String, ShippingFee>` và tính phí theo tên truyền vào. Thêm cách thứ tư mà không sửa `ShippingCalculator`.
8. **Thứ tự filter:** viết ba bean cài đặt `Filter` với `@Order` khác nhau, tiêm `List<Filter>` và in thứ tự. Đổi số `@Order` và quan sát.
9. **Phá vòng tròn:** tạo vòng tròn `OrderService` và `InvoiceService` qua constructor. Ghi lại lỗi. Sửa một lần bằng `@Lazy`, một lần bằng cách tách class thứ ba.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Một class được thiết kế theo DI trông thế nào, kể cả khi không có Spring.
- Vì sao constructor injection là lựa chọn mặc định.
- Spring chọn bean thế nào khi có nhiều ứng viên.
- Cách nhận nhiều bean cùng kiểu và cách sắp xếp chúng.
- Phụ thuộc vòng tròn là dấu hiệu gì và sửa ra sao.
