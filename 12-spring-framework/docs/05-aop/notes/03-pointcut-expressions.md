# 3. Biểu thức pointcut

## Mục lục

1. [Pointcut designator](#31-pointcut-designator)
2. [execution](#32-execution)
3. [within](#33-within)
4. [@annotation và @within](#34-annotation-và-within)
5. [bean](#35-bean)
6. [args và lấy tham số](#36-args-và-lấy-tham-số)
7. [Ghép điều kiện](#37-ghép-điều-kiện)
8. [@Pointcut dùng lại](#38-pointcut-dùng-lại)
9. [Annotation tự định nghĩa](#39-annotation-tự-định-nghĩa)
10. [Câu hỏi ôn tập](#310-câu-hỏi-ôn-tập)

---

## 3.1 Pointcut designator

Biểu thức pointcut bắt đầu bằng một **designator**, cho biết chọn join point theo tiêu chí gì:

| Designator | Chọn theo |
|---|---|
| `execution` | Chữ ký method: kiểu trả về, package, class, tên, tham số |
| `within` | Class hoặc package chứa method |
| `@annotation` | Method có annotation chỉ định |
| `@within` | Class có annotation chỉ định |
| `bean` | Tên bean, riêng của Spring |
| `args` | Kiểu tham số lúc chạy |
| `this`, `target` | Kiểu của proxy, kiểu của object gốc |

Hai designator dùng nhiều nhất trong thực tế là `execution` và `@annotation`.

---

## 3.2 execution

Cú pháp đầy đủ, phần trong ngoặc vuông là tùy chọn:

```text
execution( [modifier] kiểu-trả-về [package.Class.]tên-method(tham-số) [throws ...] )
```

Hai ký tự đại diện:

| Ký tự | Nghĩa |
|---|---|
| `*` | Khớp **một** phần bất kỳ: một kiểu, một tên, một đoạn package |
| `..` | Trong package: khớp **nhiều** cấp package. Trong tham số: khớp **mọi số** tham số |

Ví dụ:

```text
execution(public * *(..))                       mọi method public
execution(* set*(..))                           tên bắt đầu bằng set
execution(* com.x.OrderService.*(..))           mọi method của OrderService
execution(* com.x.service.*.*(..))              mọi class trực tiếp trong package service
execution(* com.x..*.*(..))                     package com.x và mọi package con
execution(* *(..))                              mọi method
execution(* *())                                method không tham số
execution(* *(String))                          đúng một tham số String
execution(* *(String, ..))                      tham số đầu là String, sau đó bao nhiêu cũng được
execution(java.util.List<*> com.x..*.find*(..)) trả về List, tên bắt đầu bằng find
```

Lỗi hay gặp:

- `com.x.service.*` chỉ khớp class **trực tiếp** trong `service`, không khớp `service.impl`. Muốn gồm cả package con dùng `com.x.service..*`.
- Tên class viết thiếu package, ví dụ `execution(* OrderService.*(..))`, sẽ không khớp gì.
- Viết sai package thì advice im lặng không chạy, không có lỗi. Kiểm tra bằng cách in một dòng trong advice.

---

## 3.3 within

```text
within(com.x.service.OrderService)       mọi method của class này
within(com.x.service.*)                  mọi class trực tiếp trong package
within(com.x.service..*)                 package và mọi package con
```

`within` ngắn hơn `execution` khi chỉ cần chọn theo vị trí, không quan tâm chữ ký method.

---

## 3.4 @annotation và @within

```text
@annotation(com.x.aop.Timed)                          method có @Timed
@within(org.springframework.stereotype.Service)       mọi method trong class có @Service
```

Đây là cách **rõ ràng nhất**: người đọc code nhìn thấy `@Timed` trên method là biết có aspect chạy ở đó. Với `execution` theo package, không có dấu hiệu gì trên method.

Lưu ý: annotation phải là tên đầy đủ có package, trừ khi annotation nằm cùng package với aspect.

---

## 3.5 bean

```text
bean(orderService)        bean tên orderService
bean(*Service)            mọi bean tên kết thúc bằng Service
bean(order*)              mọi bean tên bắt đầu bằng order
```

`bean` là designator **riêng của Spring**, AspectJ không có. Chọn theo tên bean dễ vỡ khi đổi tên, nên ít dùng.

---

## 3.6 args và lấy tham số

`args` vừa lọc theo kiểu tham số lúc chạy, vừa **truyền tham số vào advice**:

```java
@Before("execution(* com.x.service.*.*(..)) && args(id, ..)")
public void logId(Long id) {
    System.out.println("id = " + id);
}
```

- `args(id, ..)`: tham số đầu tiên được gán cho tham số `id` của advice.
- Kiểu của `id` trong advice, ở đây `Long`, cũng là điều kiện lọc: method có tham số đầu là `String` sẽ không khớp.

Tương tự, `@annotation` có thể truyền chính annotation vào advice để đọc thuộc tính:

```java
@Around("@annotation(timed)")
public Object time(ProceedingJoinPoint pjp, Timed timed) throws Throwable {
    System.out.println("Nhãn: " + timed.value());
    return pjp.proceed();
}
```

Khi dùng tên tham số thay cho tên kiểu, Spring dựa vào tên tham số trong bytecode, nên cần `maven.compiler.parameters` đã bật trong `pom.xml`.

---

## 3.7 Ghép điều kiện

| Toán tử | Nghĩa |
|---|---|
| `&&` | Và |
| `\|\|` | Hoặc |
| `!` | Phủ định |

```text
within(com.x.service..*) && @annotation(com.x.aop.Timed)
execution(* com.x..*.*(..)) && !within(com.x.health..*)
bean(*Service) || bean(*Repository)
```

---

## 3.8 @Pointcut dùng lại

Biểu thức dài lặp lại ở nhiều advice thì đặt tên bằng `@Pointcut`:

```java
@Aspect
@Component
public class AppPointcuts {

    @Pointcut("within(com.backend.springframework.aop..service..*)")
    public void serviceLayer() { }

    @Pointcut("within(com.backend.springframework.aop..repository..*)")
    public void repositoryLayer() { }

    @Pointcut("serviceLayer() || repositoryLayer()")
    public void appLayer() { }
}
```

- Method `@Pointcut` có thân rỗng, kiểu `void`. Nó chỉ là cái tên cho biểu thức.
- Dùng trong cùng aspect: `@Before("serviceLayer()")`.
- Dùng từ aspect khác: ghi tên đầy đủ `@Before("com.backend.springframework.aop.theory.AppPointcuts.serviceLayer()")`.

Gom mọi pointcut chung vào một class giúp sửa một chỗ khi đổi cấu trúc package.

---

## 3.9 Annotation tự định nghĩa

Cách được ưa chuộng nhất trong dự án thực tế:

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed {
    String value() default "";
}
```

```java
@Service
public class OrderService {
    @Timed("đặt hàng")
    public void placeOrder(Order o) { ... }
}
```

```java
@Around("@annotation(timed)")
public Object time(ProceedingJoinPoint pjp, Timed timed) throws Throwable { ... }
```

`@Retention(RetentionPolicy.RUNTIME)` là **bắt buộc**. Mặc định annotation có retention `CLASS`, bị bỏ khi nạp class, nên lúc chạy Spring không thấy và advice không chạy.

Ưu điểm so với `execution` theo package:

- Chọn chính xác từng method, không áp nhầm.
- Nhìn method là biết có aspect.
- Đổi tên package không làm hỏng pointcut.

---

## 3.10 Câu hỏi ôn tập

1. Phân biệt `*` và `..` trong biểu thức `execution`.
2. `execution(* com.x.service.*.*(..))` có khớp class trong `com.x.service.impl` không?
3. Viết pointcut chọn mọi method có tham số đầu là `Long` trong package `com.x.service` và package con.
4. Vì sao `@annotation` được ưa chuộng hơn `execution` theo package?
5. Làm sao truyền tham số của method và annotation vào advice?
6. Thiếu `@Retention(RUNTIME)` trên annotation tự định nghĩa thì chuyện gì xảy ra?
7. `@Pointcut` giải quyết vấn đề gì?
