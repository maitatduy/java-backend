# 4. Bean có điều kiện

## Mục lục

1. [@Conditional](#41-conditional)
2. [Viết Condition](#42-viết-condition)
3. [ConditionContext có gì](#43-conditioncontext-có-gì)
4. [Annotation điều kiện tự định nghĩa](#44-annotation-điều-kiện-tự-định-nghĩa)
5. [@Profile là một @Conditional](#45-profile-là-một-conditional)
6. [Spring Boot và @ConditionalOn](#46-spring-boot-và-conditionalon)
7. [Lỗi thường gặp](#47-lỗi-thường-gặp)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 @Conditional

`@Profile` chỉ dựa trên tên profile. Khi điều kiện phức tạp hơn, như "có property này", "đang chạy trên Windows", "có class này trong classpath", dùng `@Conditional`:

```java
@Bean
@Conditional(OnWindows.class)
public PathResolver windowsPaths() { return new WindowsPathResolver(); }

@Bean
@Conditional(OnLinux.class)
public PathResolver linuxPaths() { return new LinuxPathResolver(); }
```

Bean chỉ được đăng ký khi method `matches` của class điều kiện trả về `true`. Điều kiện được kiểm tra lúc **đọc cấu hình**, trước khi tạo bất kỳ bean nào.

`@Conditional` đặt được trên class `@Component`, class `@Configuration` và method `@Bean`.

---

## 4.2 Viết Condition

```java
public class OnWindows implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        String os = context.getEnvironment().getProperty("os.name", "");
        return os.startsWith("Windows");
    }
}
```

Ví dụ bật tính năng theo property:

```java
public class OnFeatureEnabled implements Condition {
    @Override
    public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
        return context.getEnvironment()
                      .getProperty("feature.recommend.enabled", Boolean.class, false);
    }
}
```

```java
@Service
@Conditional(OnFeatureEnabled.class)
public class RecommendationService { }
```

Class `Condition` **không phải bean**. Spring tạo nó bằng constructor rỗng, nên không thể tiêm gì vào nó. Mọi thông tin cần thiết lấy qua `ConditionContext`.

Nhiều `@Conditional` trên cùng chỗ, hoặc một `@Conditional` có nhiều class, thì **mọi điều kiện phải đúng**.

---

## 4.3 ConditionContext có gì

| Method | Trả về | Dùng để |
|---|---|---|
| `getEnvironment()` | `Environment` | Đọc property, profile |
| `getBeanFactory()` | `ConfigurableListableBeanFactory` | Kiểm tra BeanDefinition đã có chưa |
| `getRegistry()` | `BeanDefinitionRegistry` | Xem các BeanDefinition |
| `getClassLoader()` | `ClassLoader` | Kiểm tra class có trong classpath |
| `getResourceLoader()` | `ResourceLoader` | Kiểm tra file tồn tại |

Ví dụ kiểm tra thư viện có trong classpath:

```java
public class OnJacksonPresent implements Condition {
    @Override
    public boolean matches(ConditionContext ctx, AnnotatedTypeMetadata md) {
        return ClassUtils.isPresent("com.fasterxml.jackson.databind.ObjectMapper",
                                    ctx.getClassLoader());
    }
}
```

`AnnotatedTypeMetadata` cho biết các annotation đặt trên class hoặc method đang được xét, dùng ở mục sau.

Lưu ý khi kiểm tra bean đã tồn tại: kết quả phụ thuộc thứ tự đọc cấu hình. Bean được khai báo sau chưa có trong registry lúc điều kiện được xét. Đây là lý do Spring Boot xử lý các class tự cấu hình sau cùng.

---

## 4.4 Annotation điều kiện tự định nghĩa

Gắn `@Conditional` vào annotation riêng để code dễ đọc và truyền tham số:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Conditional(OnFeatureCondition.class)
public @interface ConditionalOnFeature {
    String value();
}
```

```java
public class OnFeatureCondition implements Condition {
    @Override
    public boolean matches(ConditionContext ctx, AnnotatedTypeMetadata md) {
        var attrs = md.getAnnotationAttributes(ConditionalOnFeature.class.getName());
        String feature = (String) attrs.get("value");
        return ctx.getEnvironment()
                  .getProperty("feature." + feature + ".enabled", Boolean.class, false);
    }
}
```

```java
@Service
@ConditionalOnFeature("recommend")
public class RecommendationService { }
```

Đây chính là cách Spring Boot xây dựng cả họ annotation `@ConditionalOn...`.

---

## 4.5 @Profile là một @Conditional

Mở mã nguồn của `@Profile`:

```java
@Target({ElementType.TYPE, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Conditional(ProfileCondition.class)
public @interface Profile {
    String[] value();
}
```

`ProfileCondition` đọc giá trị trong `@Profile` qua `AnnotatedTypeMetadata` và gọi `environment.acceptsProfiles(...)`. Nói cách khác, `@Profile` chỉ là một trường hợp đặc biệt của `@Conditional`, đúng như mẫu ở mục 4.4.

| | `@Profile` | `@Conditional` |
|---|---|---|
| Điều kiện | Tên profile | Bất kỳ logic nào |
| Viết thêm class | Không | Có, cài đặt `Condition` |
| Dùng khi | Chọn bean theo môi trường | Theo property, hệ điều hành, classpath, bean khác |

---

## 4.6 Spring Boot và @ConditionalOn

Spring Boot tự cấu hình hàng trăm bean dựa trên các annotation điều kiện có sẵn:

| Annotation | Bean được tạo khi |
|---|---|
| `@ConditionalOnClass` | Có class trong classpath |
| `@ConditionalOnMissingClass` | Không có class |
| `@ConditionalOnBean` | Đã có bean kiểu chỉ định |
| `@ConditionalOnMissingBean` | Chưa có bean kiểu chỉ định |
| `@ConditionalOnProperty` | Property có giá trị chỉ định |
| `@ConditionalOnWebApplication` | Đang chạy ứng dụng web |

Ví dụ cách Boot tạo `ObjectMapper`:

```java
@Bean
@ConditionalOnClass(ObjectMapper.class)
@ConditionalOnMissingBean
ObjectMapper jacksonObjectMapper() { ... }
```

Nghĩa là: nếu có Jackson trong classpath **và** bạn chưa tự khai báo `ObjectMapper`, Boot tạo một cái mặc định. Bạn tự khai báo thì Boot lùi lại. Hiểu `@Conditional` là chìa khóa để hiểu toàn bộ cơ chế tự cấu hình của Spring Boot.

---

## 4.7 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Could not resolve placeholder` | Thiếu key, sai tên file | Kiểm tra key, đường dẫn `@PropertySource` |
| `FileNotFoundException` khi khởi động | Sai đường dẫn trong `@PropertySource` | Sửa đường dẫn hoặc `ignoreResourceNotFound = true` |
| Bean theo profile không được tạo | Bật profile sau `refresh` | Đặt profile trước `refresh` hoặc dùng `-D` |
| `NoSuchBeanDefinitionException` khi đổi profile | Không có bean nào cho profile đang bật | Thêm bean cho profile đó hoặc bean `default` |
| `NoUniqueBeanDefinitionException` | Bật hai profile cùng cung cấp một kiểu bean | Dùng biểu thức profile loại trừ nhau |
| Tiếng Việt trong properties bị lỗi font | Đọc file bằng ISO-8859-1 | `@PropertySource(encoding = "UTF-8")` |
| `Condition` tiêm phụ thuộc bị lỗi | `Condition` không phải bean | Lấy thông tin qua `ConditionContext` |

---

## 4.8 Câu hỏi ôn tập

1. Khi nào dùng `@Conditional` thay cho `@Profile`?
2. Điều kiện được kiểm tra vào thời điểm nào trong quá trình khởi động?
3. Vì sao không thể tiêm bean vào class `Condition`?
4. Viết một `Condition` chỉ bật bean khi property `app.mode` bằng `batch`.
5. `@Profile` được cài đặt bằng `@Conditional` thế nào?
6. Giải thích ý nghĩa của `@ConditionalOnMissingBean` trong Spring Boot.
