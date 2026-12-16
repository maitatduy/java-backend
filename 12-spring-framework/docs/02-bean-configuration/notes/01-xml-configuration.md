# 1. Cấu hình bằng XML

## Mục lục

1. [Ba cách cấu hình bean](#11-ba-cách-cấu-hình-bean)
2. [File beans.xml đầu tiên](#12-file-beansxml-đầu-tiên)
3. [Tiêm qua constructor](#13-tiêm-qua-constructor)
4. [Tiêm qua setter](#14-tiêm-qua-setter)
5. [Các thuộc tính khác của bean](#15-các-thuộc-tính-khác-của-bean)
6. [Namespace context](#16-namespace-context)
7. [Trộn XML với Java config](#17-trộn-xml-với-java-config)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Ba cách cấu hình bean

Container cần biết class nào là bean và chúng nối với nhau ra sao. Spring cho ba cách mô tả:

| Cách | Viết ở đâu | Thời kỳ phổ biến |
|---|---|---|
| XML | File `beans.xml` | Spring 1 và 2, dự án cũ |
| Quét annotation | `@Component` trên class của bạn | Từ Spring 2.5 |
| Java config | Class `@Configuration` với method `@Bean` | Từ Spring 3, cùng annotation là chuẩn hiện nay |

Cả ba cách đều sinh ra cùng một thứ bên trong container: các **BeanDefinition**. Sau bước đọc cấu hình, container không còn phân biệt bean đến từ XML hay từ annotation.

Dự án mới hầu như không dùng XML, nhưng bạn vẫn cần đọc được nó khi gặp dự án cũ hoặc tài liệu cũ.

---

## 1.2 File beans.xml đầu tiên

Đặt file trong `src/main/resources/beans.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           https://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="clock" class="com.backend.springframework.configuration.theory.xml.SystemClock"/>

</beans>
```

Tạo context từ file XML:

```java
try (var ctx = new ClassPathXmlApplicationContext("beans.xml")) {
    Clock clock = ctx.getBean("clock", Clock.class);
}
```

| Thuộc tính | Ý nghĩa |
|---|---|
| `id` | Tên bean, duy nhất trong container |
| `class` | Tên class đầy đủ cả package |
| `name` | Các tên phụ, ngăn cách bằng dấu phẩy |

Tên class là chuỗi, nên gõ sai chỉ bị phát hiện **khi chạy** bằng `ClassNotFoundException`, không phải lúc biên dịch. Đây là nhược điểm lớn nhất của XML.

---

## 1.3 Tiêm qua constructor

```xml
<bean id="repo" class="...JdbcOrderRepository"/>

<bean id="orderService" class="...OrderService">
    <constructor-arg ref="repo"/>
    <constructor-arg value="5"/>
</bean>
```

- `ref` trỏ tới một bean khác theo `id`.
- `value` truyền giá trị đơn giản, Spring tự chuyển chuỗi sang kiểu của tham số.

Khi constructor có nhiều tham số cùng kiểu, chỉ rõ bằng `index` hoặc `name`:

```xml
<constructor-arg index="0" ref="repo"/>
<constructor-arg name="maxRetry" value="5"/>
```

Dùng `name` cần bật `maven.compiler.parameters` để tên tham số còn trong bytecode.

---

## 1.4 Tiêm qua setter

```xml
<bean id="reportService" class="...ReportService">
    <property name="formatter" ref="htmlFormatter"/>
    <property name="title" value="Báo cáo tháng"/>
</bean>
```

`name="formatter"` nghĩa là Spring gọi `setFormatter(...)`. Class phải có setter đúng tên, nếu không sẽ gặp lỗi `Invalid property 'formatter'`.

Truyền collection:

```xml
<property name="admins">
    <list>
        <value>an@x.com</value>
        <value>binh@x.com</value>
    </list>
</property>
```

Tương tự có `<set>`, `<map>` với `<entry key="..." value="..."/>`, và `<props>`.

---

## 1.5 Các thuộc tính khác của bean

```xml
<bean id="pool" class="...ConnectionPool"
      scope="singleton"
      lazy-init="true"
      init-method="start"
      destroy-method="stop"
      primary="true"/>
```

| Thuộc tính | Tương đương annotation |
|---|---|
| `scope` | `@Scope` |
| `lazy-init` | `@Lazy` |
| `init-method` | `@Bean(initMethod = ...)` hoặc `@PostConstruct` |
| `destroy-method` | `@Bean(destroyMethod = ...)` hoặc `@PreDestroy` |
| `primary` | `@Primary` |
| `depends-on` | `@DependsOn` |

Những khái niệm này sẽ được học kỹ ở phần 03. Ở đây chỉ cần biết XML có cách viết tương ứng cho từng annotation.

---

## 1.6 Namespace context

Muốn XML quét annotation thay vì khai báo từng bean, thêm namespace `context`:

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:context="http://www.springframework.org/schema/context"
       ...>

    <context:component-scan base-package="com.backend.springframework.configuration"/>
    <context:property-placeholder location="classpath:app.properties"/>

</beans>
```

| Thẻ XML | Tương đương |
|---|---|
| `<context:component-scan>` | `@ComponentScan` |
| `<context:property-placeholder>` | `@PropertySource` kèm `PropertySourcesPlaceholderConfigurer` |
| `<context:annotation-config>` | Bật xử lý `@Autowired`, `@PostConstruct`. Đã có sẵn trong `component-scan` |
| `<aop:aspectj-autoproxy>` | `@EnableAspectJAutoProxy` |

Đây là bước chuyển tiếp lịch sử: dự án dùng XML làm điểm vào, nhưng bean thật được khai báo bằng annotation.

---

## 1.7 Trộn XML với Java config

Hai chiều đều được:

```java
@Configuration
@ImportResource("classpath:legacy-beans.xml")    // Java config nạp thêm XML
public class AppConfig { }
```

```xml
<!-- XML nạp class Java config -->
<context:annotation-config/>
<bean class="com.backend.springframework.configuration.theory.AppConfig"/>
```

Cách đầu thường dùng khi chuyển dần một dự án cũ sang Java config: bean mới viết bằng Java, bean cũ giữ nguyên trong XML cho tới khi kịp chuyển.

---

## 1.8 Câu hỏi ôn tập

1. Ba cách cấu hình bean sinh ra cùng một thứ gì bên trong container?
2. Nhược điểm lớn nhất của XML so với Java config là gì?
3. Phân biệt `ref` và `value` trong `<constructor-arg>`.
4. `<property name="formatter">` yêu cầu class phải có gì?
5. `<context:component-scan>` tương đương annotation nào?
6. Làm sao nạp một file XML cũ vào ứng dụng dùng Java config?
