# 4. Tạo dự án và lỗi thường gặp

## Mục lục

1. [Cấu trúc dự án Maven](#41-cấu-trúc-dự-án-maven)
2. [File pom.xml](#42-file-pomxml)
3. [Bean đầu tiên](#43-bean-đầu-tiên)
4. [Hai bean nối với nhau](#44-hai-bean-nối-với-nhau)
5. [Đọc stack trace của Spring](#45-đọc-stack-trace-của-spring)
6. [Bảng lỗi thường gặp](#46-bảng-lỗi-thường-gặp)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Cấu trúc dự án Maven

```text
12-spring-framework/
├── pom.xml
├── docs/
└── src/
    └── main/
        ├── java/
        │   └── com/backend/springframework/
        │       ├── introduction/
        │       ├── ioc/
        │       ├── configuration/
        │       ├── lifecycle/
        │       ├── environment/
        │       └── aop/
        └── resources/
            ├── beans.xml
            └── app.properties
```

- `src/main/java` chứa code Java.
- `src/main/resources` chứa file cấu hình, được Maven chép vào classpath khi build. Đường dẫn `classpath:app.properties` sẽ tìm ở đây.
- Mỗi phần của module có một package riêng, chia tiếp thành `theory` và `exercises`.

---

## 4.2 File pom.xml

Các điểm quan trọng trong `pom.xml` của module:

```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <maven.compiler.parameters>true</maven.compiler.parameters>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <spring.version>6.2.19</spring.version>
</properties>
```

| Property | Lý do |
|---|---|
| `source`, `target` 17 | Spring 6 yêu cầu tối thiểu Java 17 |
| `parameters` true | Giữ tên tham số trong bytecode. Spring cần tên này khi chọn bean theo tên tham số |
| `sourceEncoding` UTF-8 | Chuỗi tiếng Việt trong code không bị lỗi font |
| `spring.version` | Dùng chung cho mọi module Spring |

Thiếu `parameters` thì Spring 6.1 trở lên không còn tự đọc được tên tham số, một số chỗ sẽ báo lỗi kiểu không xác định được tên. IntelliJ đọc property này khi import dự án Maven.

---

## 4.3 Bean đầu tiên

Ba file tối thiểu: một bean, một class cấu hình, một `main`.

```java
package com.backend.springframework.introduction.theory;

import org.springframework.stereotype.Component;

@Component
public class GreetingService {
    public String greet(String name) {
        return "Xin chào " + name;
    }
}
```

```java
@Configuration
@ComponentScan
public class AppConfig { }
```

`@ComponentScan` không có tham số sẽ quét package chứa `AppConfig` và mọi package con.

```java
public class FirstBeanApp {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
            var service = ctx.getBean(GreetingService.class);
            System.out.println(service.greet("Duy"));
            System.out.println(service == ctx.getBean(GreetingService.class));  // true
        }
    }
}
```

Dòng cuối in `true` vì bean mặc định là **singleton**: gọi `getBean` bao nhiêu lần cũng nhận cùng một object.

---

## 4.4 Hai bean nối với nhau

```java
@Component
public class Clock {
    public String now() { return java.time.LocalTime.now().toString(); }
}

@Component
public class GreetingService {
    private final Clock clock;

    public GreetingService(Clock clock) {     // Spring tự truyền bean Clock
        this.clock = clock;
    }

    public String greet(String name) {
        return "[" + clock.now() + "] Xin chào " + name;
    }
}
```

Không cần `@Autowired`: khi class chỉ có **một constructor**, Spring tự dùng constructor đó và tìm bean phù hợp cho từng tham số. Đây là dạng **constructor injection**, sẽ học kỹ ở phần 01.

---

## 4.5 Đọc stack trace của Spring

Lỗi của Spring thường rất dài, nhưng có cấu trúc lồng nhau. Hãy đọc **dòng `Caused by` cuối cùng** trước.

```text
Exception in thread "main" org.springframework.beans.factory.UnsatisfiedDependencyException:
  Error creating bean with name 'greetingService' ...
  Unsatisfied dependency expressed through constructor parameter 0:
  No qualifying bean of type 'com.backend...Clock' available:
  expected at least 1 bean which qualifies as autowire candidate.
```

Cách đọc:

1. `Error creating bean with name 'greetingService'`: bean nào bị lỗi.
2. `constructor parameter 0`: tham số thứ mấy của constructor.
3. `No qualifying bean of type '...Clock'`: thiếu bean kiểu gì.
4. `expected at least 1 bean`: cần ít nhất một bean, nhưng không có.

Nguyên nhân thường gặp là `Clock` thiếu `@Component` hoặc nằm ngoài package được quét.

---

## 4.6 Bảng lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException` | Thiếu `@Component`, class nằm ngoài package quét | Thêm annotation, sửa `@ComponentScan` |
| `NoUniqueBeanDefinitionException` | Nhiều bean cùng kiểu | `@Primary`, `@Qualifier`, phần 02 |
| `UnsatisfiedDependencyException` | Bọc lỗi thiếu phụ thuộc của một bean khác | Đọc `Caused by` cuối |
| `BeanCurrentlyInCreationException` | Phụ thuộc vòng tròn qua constructor | Thiết kế lại, phần 01 |
| `BeanCreationException` | Constructor hoặc `@PostConstruct` ném exception | Xem exception gốc bên trong |
| `ClassNotFoundException` của Spring | Thiếu phụ thuộc trong `pom.xml` | Thêm phụ thuộc, reload Maven |
| `IllegalStateException` chưa refresh | Tạo context rỗng mà quên `refresh` | Gọi `ctx.refresh()` |
| `No default constructor found` | Nhiều constructor mà không chỉ định | Đánh dấu một constructor bằng `@Autowired` |

---

## 4.7 Câu hỏi ôn tập

1. File trong `src/main/resources` được truy cập bằng tiền tố gì?
2. Vì sao cần bật `maven.compiler.parameters`?
3. `@ComponentScan` không tham số sẽ quét những package nào?
4. Vì sao `GreetingService` có thể không cần `@Autowired` trên constructor?
5. Khi gặp một stack trace dài của Spring, nên đọc dòng nào trước?
6. Phân biệt `NoSuchBeanDefinitionException` và `NoUniqueBeanDefinitionException`.
