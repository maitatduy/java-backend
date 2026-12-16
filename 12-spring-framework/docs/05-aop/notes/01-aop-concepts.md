# 1. Khái niệm AOP

## Mục lục

1. [Logic cắt ngang](#11-logic-cắt-ngang)
2. [AOP là gì](#12-aop-là-gì)
3. [Thuật ngữ](#13-thuật-ngữ)
4. [Spring AOP và AspectJ](#14-spring-aop-và-aspectj)
5. [Bật AOP](#15-bật-aop)
6. [Aspect đầu tiên](#16-aspect-đầu-tiên)
7. [JoinPoint cho biết gì](#17-joinpoint-cho-biết-gì)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Logic cắt ngang

```java
public void placeOrder(Order o) {
    log.info("Bắt đầu placeOrder");                 // log
    checkPermission("ORDER_CREATE");                 // bảo mật
    long start = System.nanoTime();                  // đo thời gian
    try {
        repo.save(o);                                // nghiệp vụ thật
    } finally {
        metrics.record("placeOrder", System.nanoTime() - start);
    }
}
```

Chỉ một dòng là nghiệp vụ thật, còn lại là log, bảo mật, đo thời gian. Và những dòng đó lặp lại ở **mọi method** của mọi service.

Những mối quan tâm như vậy gọi là **cross-cutting concern**, logic cắt ngang: chúng không thuộc về một class nào mà cắt ngang qua toàn bộ ứng dụng.

| Cross-cutting concern | Ví dụ |
|---|---|
| Log | Ghi lại method nào được gọi, tham số gì |
| Đo hiệu năng | Thời gian chạy của mỗi method |
| Bảo mật | Kiểm tra quyền trước khi gọi |
| Transaction | Mở, commit, rollback |
| Cache | Trả kết quả đã lưu thay vì tính lại |
| Thử lại | Gọi lại khi gặp lỗi mạng |

Viết lặp như trên có các vấn đề: code nghiệp vụ khó đọc, dễ quên ở một method nào đó, muốn đổi cách log phải sửa hàng trăm chỗ.

---

## 1.2 AOP là gì

**AOP**, Aspect Oriented Programming, là cách lập trình **gom logic cắt ngang vào một chỗ** gọi là aspect, rồi khai báo nó áp dụng cho những method nào.

```java
@Aspect
@Component
class TimingAspect {
    @Around("within(com.backend..service..*)")
    Object time(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed();
        } finally {
            System.out.println(pjp.getSignature() + ": " + (System.nanoTime() - start));
        }
    }
}
```

Method nghiệp vụ trở lại gọn gàng:

```java
public void placeOrder(Order o) {
    repo.save(o);
}
```

AOP **bổ sung** cho OOP chứ không thay thế. OOP chia ứng dụng theo chiều dọc thành các class. AOP xử lý những thứ cắt ngang qua các class đó.

---

## 1.3 Thuật ngữ

| Thuật ngữ | Nghĩa | Trong ví dụ trên |
|---|---|---|
| **Aspect** | Class chứa logic cắt ngang | `TimingAspect` |
| **Advice** | Đoạn code chạy, và chạy lúc nào | Method `time` với `@Around` |
| **Join point** | Điểm có thể chèn advice. Với Spring AOP, đó luôn là **lời gọi method** | Lời gọi `placeOrder` |
| **Pointcut** | Biểu thức chọn ra các join point | `within(com.backend..service..*)` |
| **Target** | Object gốc bị chèn advice | Bean `OrderService` thật |
| **Proxy** | Object bọc ngoài target, chạy advice rồi gọi target | Object Spring tiêm vào thay cho `OrderService` |
| **Weaving** | Quá trình gắn aspect vào target | Spring tạo proxy lúc khởi động |

Câu tóm tắt: **Aspect = Pointcut + Advice.** Pointcut trả lời "ở đâu", advice trả lời "làm gì và khi nào".

---

## 1.4 Spring AOP và AspectJ

| | Spring AOP | AspectJ đầy đủ |
|---|---|---|
| Cách gắn | Proxy lúc chạy | Sửa bytecode lúc biên dịch hoặc lúc nạp class |
| Join point | Chỉ lời gọi method public trên bean | Method, constructor, truy cập field, khối static |
| Áp cho | Chỉ bean do Spring quản lý | Mọi object, kể cả tạo bằng `new` |
| Cài đặt | Không cần công cụ thêm | Cần compiler `ajc` hoặc agent lúc chạy |
| Độ phức tạp | Thấp | Cao |

Spring AOP **mượn cú pháp annotation** của AspectJ như `@Aspect`, `@Before`, biểu thức `execution(...)`, nhưng **không dùng trình dệt** của AspectJ. Đó là lý do cần thư viện `aspectjweaver` trong classpath: Spring dùng nó để phân tích biểu thức pointcut, không phải để sửa bytecode.

Spring AOP đủ cho hầu hết nhu cầu của ứng dụng backend. Module này chỉ học Spring AOP.

---

## 1.5 Bật AOP

Hai bước:

**1. Thêm phụ thuộc** `spring-aspects`, đã có trong `pom.xml` của module. Nó kéo theo `aspectjweaver`.

**2. Bật tự động tạo proxy** trong class cấu hình:

```java
@Configuration
@EnableAspectJAutoProxy
@ComponentScan
public class AopConfig { }
```

`@EnableAspectJAutoProxy` đăng ký một `BeanPostProcessor` tên `AnnotationAwareAspectJAutoProxyCreator`. Như đã học ở phần 03, BPP này kiểm tra từng bean ở bước `postProcessAfterInitialization`: nếu có aspect nào khớp với method của bean, nó trả về proxy thay cho bean gốc.

Thiếu `@EnableAspectJAutoProxy` thì aspect vẫn là bean bình thường, nhưng **không advice nào chạy và không có lỗi gì**. Đây là lỗi hay gặp nhất khi mới học.

Spring Boot tự bật AOP khi có `spring-boot-starter-aop`, không cần annotation này.

---

## 1.6 Aspect đầu tiên

```java
package com.backend.springframework.aop.theory;

@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.backend.springframework.aop.theory.service.*.*(..))")
    public void logStart(JoinPoint jp) {
        System.out.println("Gọi " + jp.getSignature().getName()
                + " với tham số " + Arrays.toString(jp.getArgs()));
    }
}
```

```java
@Service
public class OrderService {
    public void placeOrder(String item) {
        System.out.println("Đặt hàng " + item);
    }
}
```

```text
Gọi placeOrder với tham số [laptop]
Đặt hàng laptop
```

Ba điều kiện để aspect chạy:

1. Class có `@Aspect`, đây là annotation của AspectJ, không phải của Spring.
2. Class là **bean**, nên cần `@Component` hoặc khai báo bằng `@Bean`. `@Aspect` không tự biến class thành bean.
3. Context có `@EnableAspectJAutoProxy`.

---

## 1.7 JoinPoint cho biết gì

Tham số `JoinPoint` của advice chứa thông tin về lời gọi hiện tại:

| Method | Trả về |
|---|---|
| `getSignature().getName()` | Tên method |
| `getSignature().toShortString()` | Dạng ngắn như `OrderService.placeOrder(..)` |
| `getSignature().getDeclaringTypeName()` | Tên class khai báo method |
| `getArgs()` | Mảng tham số thực tế |
| `getTarget()` | Object gốc |
| `getThis()` | Object proxy |

Ép kiểu sang `MethodSignature` để lấy thêm `Method` và kiểu trả về:

```java
MethodSignature sig = (MethodSignature) jp.getSignature();
Method method = sig.getMethod();
Timed timed = method.getAnnotation(Timed.class);
```

`@Around` dùng `ProceedingJoinPoint`, là `JoinPoint` có thêm method `proceed`, ghi chú 2.

---

## 1.8 Câu hỏi ôn tập

1. Cross-cutting concern là gì? Kể năm ví dụ.
2. Giải thích các thuật ngữ aspect, advice, join point, pointcut, target, proxy, weaving.
3. Với Spring AOP, join point luôn là gì?
4. Spring AOP khác AspectJ đầy đủ ở những điểm nào?
5. Vì sao Spring AOP vẫn cần `aspectjweaver` dù không dệt bytecode?
6. Nêu ba điều kiện để một aspect chạy được.
7. `@EnableAspectJAutoProxy` đăng ký cái gì và nó hoạt động ở bước nào của vòng đời bean?
