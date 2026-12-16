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

Đặt code của phần này trong package `com.backend.springframework.aop`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết.
- `exercises` chứa lời giải bài tập ở mục 5.5.

```text
src/main/java/com/backend/springframework/
└── aop/
    ├── theory/
    │   ├── AopConfig.java
    │   ├── AopApp.java
    │   ├── Timed.java
    │   ├── service/
    │   │   ├── PaymentService.java
    │   │   ├── CardPaymentService.java
    │   │   └── OrderService.java
    │   └── aspect/
    │       ├── AppPointcuts.java
    │       ├── LoggingAspect.java
    │       ├── AdviceOrderAspect.java
    │       ├── TimingAspect.java
    │       └── SecurityAspect.java
    └── exercises/
        ├── Ex01FirstAspect.java
        ├── Ex02AllAdviceTypes.java
        ├── Ex03TimedAnnotation.java
        ├── Ex04SimpleCache.java
        ├── Ex05Retry.java
        ├── Ex06AspectOrder.java
        ├── Ex07ProxyType.java
        ├── Ex08SelfInvocation.java
        └── Ex09ExceptionTranslation.java
```

Quy tắc đặt tên và tổ chức:

- Tách `service` và `aspect` thành hai package để biểu thức pointcut theo package dễ viết và dễ kiểm tra.
- `AopConfig` có `@EnableAspectJAutoProxy` và `@ComponentScan` quét đúng package `aop.theory`.
- Bài tập cần cả service và aspect thì đặt chúng thành class lồng static trong file bài, kèm class cấu hình riêng. Biểu thức pointcut theo kiểu lồng dùng dấu `$`, ví dụ `within(com.backend.springframework.aop.exercises.Ex01FirstAspect$*)`, hoặc đơn giản hơn là dùng `@annotation`.
- File bài tập bắt đầu bằng `Ex01` tới `Ex09` theo đúng số bài.

---

## 5.2 Nội dung từng file

Bảng dưới đây mô tả các file trong package `theory`.

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `AopConfig.java` | Ghi chú 1 | `@EnableAspectJAutoProxy`, thử bật tắt `proxyTargetClass` |
| `AopApp.java` | Ghi chú 1, 4 | Gọi service, in tên class của bean, `AopUtils.isAopProxy` |
| `Timed.java` | Ghi chú 3 | Annotation có `@Retention(RUNTIME)` và thuộc tính `value` |
| `service/*` | Ghi chú 4 | Một bean có interface và một bean không có interface |
| `AppPointcuts.java` | Ghi chú 3 | Các `@Pointcut` đặt tên theo lớp |
| `LoggingAspect.java` | Ghi chú 1 | `@Before` in tên method và tham số qua `JoinPoint` |
| `AdviceOrderAspect.java` | Ghi chú 2 | Đủ năm loại advice cho cùng một method, in thứ tự |
| `TimingAspect.java` | Ghi chú 2, 3 | `@Around` với `@annotation(timed)` |
| `SecurityAspect.java` | Ghi chú 2 | `@Order(1)` và `@Before` ném exception khi không có quyền |

Gợi ý khi viết:

- Mỗi advice in tiền tố riêng như `[LOG]`, `[TIME]`, `[SEC]` để dễ nhìn thứ tự.
- Trong `OrderService` có sẵn một method gọi method khác trong cùng class, để luôn thấy được hiện tượng self-invocation.

---

## 5.3 Lỗi thường gặp khi chạy

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Không thấy dòng in của advice | Thiếu `@EnableAspectJAutoProxy` hoặc `@Component` trên aspect | Xem ghi chú 1 |
| Không thấy dòng in của advice | Pointcut sai package | Đổi sang `@annotation` để thử, rồi sửa biểu thức |
| `error Type referred to is not an annotation type` | Tên annotation trong pointcut sai hoặc thiếu package | Ghi tên đầy đủ |
| `formal unbound in pointcut` | Tên trong `args`, `returning`, `throwing` không trùng tên tham số advice | Sửa cho trùng |
| `NoSuchBeanDefinitionException` theo class cài đặt | JDK proxy | Lấy theo interface |
| `NullPointerException` sau khi thêm `@Around` | Quên `return` với kiểu trả về primitive | `return pjp.proceed()` |

---

## 5.4 Cách chạy

Chạy trong IntelliJ bằng nút cạnh method `main`, hoặc bằng Maven từ thư mục gốc của `12-spring-framework`:

```powershell
mvn -q compile exec:java "-Dexec.mainClass=com.backend.springframework.aop.theory.AopApp"
```

Xem `aspectjweaver` đã có trong classpath chưa:

```powershell
mvn dependency:tree "-Dincludes=org.aspectj"
```

---

## 5.5 Bài tập

1. **Aspect đầu tiên:** viết `ProductService` có ba method. Viết aspect `@Before` in tên method và tham số cho mọi method của service. Sau đó bỏ `@EnableAspectJAutoProxy` và quan sát.
2. **Đủ năm loại advice:** cho một method có tham số `boolean fail`, ném exception khi `fail` là `true`. Viết đủ năm advice in ra thứ tự. Chạy với `fail` là `false` rồi `true`, vẽ lại sơ đồ thứ tự.
3. **@Timed:** viết annotation `@Timed` và aspect `@Around` in thời gian chạy theo mili giây kèm nhãn `value`. Đặt lên hai method có `Thread.sleep` khác nhau. Thử bỏ `@Retention(RUNTIME)`.
4. **Cache đơn giản:** viết annotation `@SimpleCache` và aspect `@Around` lưu kết quả vào `ConcurrentHashMap` theo tên method và tham số. Gọi một method chậm hai lần với cùng tham số và đo thời gian.
5. **Thử lại:** viết `@Retry(times = 3)` và aspect gọi lại method khi gặp `IOException`. Viết method giả lập lỗi hai lần đầu, thành công ở lần thứ ba.
6. **Thứ tự aspect:** viết `SecurityAspect` và `LoggingAspect` cùng dùng `@Around`. In dòng khi vào và khi ra. Đổi `@Order` và quan sát thứ tự thay đổi.
7. **Loại proxy:** cho `PaymentService` là interface và `CardPaymentService` cài đặt nó, có aspect áp lên. In tên class của bean, thử `getBean(CardPaymentService.class)`. Sau đó bật `proxyTargetClass = true` và chạy lại.
8. **Self-invocation:** viết `ReportService` có `generate()` gọi `this.export()`, với `export` có `@Timed`. Chứng minh advice không chạy. Sửa bằng ba cách: tách bean, tiêm `@Lazy` chính nó, và `AopContext.currentProxy()`.
9. **Đổi exception:** viết `RepositoryAspect` với `@AfterThrowing` bắt `SQLException` từ package `repository` và ném ra `DataAccessFailedException` tự định nghĩa có thông điệp tiếng Việt.

---

## 5.6 Tự kiểm tra

Sau khi hoàn thành, bạn nên tự trả lời được mà không cần xem tài liệu:

- Các thuật ngữ AOP và cách chúng ứng với code của bạn.
- Năm loại advice, thứ tự chạy, và khi nào dùng loại nào.
- Cách viết pointcut theo package, theo annotation, và cách lấy tham số vào advice.
- Spring tạo proxy loại nào, khi nào, và hệ quả với `getBean`.
- Vì sao self-invocation làm mất advice, kèm cách sửa, và liên hệ với `@Transactional`.
