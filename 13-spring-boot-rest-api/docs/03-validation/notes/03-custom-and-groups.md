# 3. Constraint tự viết và groups

## Mục lục

1. [Khi nào cần tự viết constraint](#31-khi-nào-cần-tự-viết-constraint)
2. [Annotation và validator](#32-annotation-và-validator)
3. [Chạy thử](#33-chạy-thử)
4. [Kiểm tra liên trường](#34-kiểm-tra-liên-trường)
5. [Validator có thể là bean](#35-validator-có-thể-là-bean)
6. [Groups](#36-groups)
7. [Groups hay hai DTO](#37-groups-hay-hai-dto)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Khi nào cần tự viết constraint

- Một quy tắc lặp lại ở nhiều DTO: số điện thoại Việt Nam, mã số thuế, mã sản phẩm.
- Một quy tắc mà `@Pattern` viết ra khó đọc.
- Một quy tắc liên quan tới **nhiều trường**: ngày kết thúc sau ngày bắt đầu, nhập lại mật khẩu phải trùng.

Viết một lần dưới dạng annotation, dùng ở mọi nơi với một cái tên có nghĩa như `@VnPhone`.

---

## 3.2 Annotation và validator

Một constraint gồm hai phần: annotation mô tả và lớp validator kiểm tra.

```java
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = VnPhone.Validator.class)
public @interface VnPhone {
    String message() default "{app.vnphone}";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};

    class Validator implements ConstraintValidator<VnPhone, String> {
        @Override
        public boolean isValid(String value, ConstraintValidatorContext ctx) {
            if (value == null) return true;
            return value.matches("0(3|5|7|8|9)[0-9]{8}");
        }
    }
}
```

| Phần | Vai trò |
|---|---|
| `@Target` | Nơi được đặt annotation, xem lưu ý bên dưới |
| `@Retention(RUNTIME)` | Annotation còn tồn tại lúc chạy để validator đọc được |
| `@Constraint(validatedBy)` | Chỉ ra lớp kiểm tra |
| `message`, `groups`, `payload` | Ba thuộc tính **bắt buộc** theo đặc tả |
| `"{app.vnphone}"` | Khóa tra trong file thông điệp, xem ghi chú 4 |
| `ConstraintValidator<VnPhone, String>` | Áp dụng cho trường kiểu `String` |
| `if (value == null) return true` | Theo quy ước ở ghi chú 1: `null` để `@NotNull` lo |

Hai lỗi dễ mắc, kết quả thật:

- Thiếu `payload`: ứng dụng vẫn khởi động bình thường. Lỗi chỉ hiện khi có request đầu tiên cần validate, và là **500**:

  ```text
  ConstraintDefinitionException: HV000074: ...Broken contains Constraint annotation, but does not contain a payload parameter.
  ```

- `@Target` chỉ có `RECORD_COMPONENT`: annotation đặt trên record **bị bỏ qua hoàn toàn**, không lỗi, không cảnh báo, request sai vẫn được 200. Java chỉ chép annotation của thành phần record sang field, accessor hay tham số constructor khi `@Target` cho phép những nơi đó, mà Hibernate Validator đọc annotation ở field và getter. Luôn có `FIELD` trong `@Target`.

---

## 3.3 Chạy thử

```java
public record Contact(@VnPhone String phone) {}
```

Kết quả thật:

| Gửi | Kết quả |
|---|---|
| `"0912345678"` | qua |
| `"0212345678"` | `phone: Số điện thoại không hợp lệ` |
| `{}` | qua, vì `null` hợp lệ |

Muốn bắt buộc: `@NotBlank @VnPhone String phone`. Tách hai việc ra hai annotation giúp `@VnPhone` dùng được cả cho trường không bắt buộc.

---

## 3.4 Kiểm tra liên trường

Một constraint trên một trường chỉ nhìn thấy trường đó. Để so `from` với `to`, đặt annotation lên **cả lớp**:

```java
@DateRange
public record Booking(@NotNull LocalDate from, @NotNull LocalDate to) {}
```

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = DateRange.Validator.class)
public @interface DateRange {
    String message() default "Ngày kết thúc phải sau ngày bắt đầu";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};

    class Validator implements ConstraintValidator<DateRange, Booking> {
        @Override
        public boolean isValid(Booking b, ConstraintValidatorContext ctx) {
            if (b.from() == null || b.to() == null) return true;
            if (b.to().isAfter(b.from())) return true;
            ctx.disableDefaultConstraintViolation();
            ctx.buildConstraintViolationWithTemplate(ctx.getDefaultConstraintMessageTemplate())
               .addPropertyNode("to").addConstraintViolation();
            return false;
        }
    }
}
```

Kết quả thật khi gửi `{"from":"2026-12-26","to":"2026-12-24"}`:

```text
to : Ngày kết thúc phải sau ngày bắt đầu
```

Ba dòng `ctx...` gắn lỗi vào trường `to` thay vì cả đối tượng. Không có chúng, lỗi là **lỗi toàn cục** của đối tượng. Kết quả thật với một validator chỉ `return` mà không có ba dòng đó:

```text
field=0 global=[booking2:Ngày kết thúc phải sau ngày bắt đầu]
```

Không có lỗi trường nào, lỗi nằm trong `getGlobalErrors()` và gắn với tên đối tượng `booking2`. Code chỉ đọc `getFieldErrors()` sẽ bỏ sót nó, và giao diện không biết tô đỏ ô nào.

Validator cho `null` đi qua để `@NotNull` trên từng trường báo lỗi rõ hơn.

---

## 3.5 Validator có thể là bean

Trong Spring, lớp validator được tạo bởi Spring nên có thể nhận bean qua constructor, theo tài liệu Spring Framework:

```java
public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    private final UserRepository repo;
    public UniqueEmailValidator(UserRepository repo) { this.repo = repo; }
    public boolean isValid(String email, ConstraintValidatorContext ctx) {
        return email == null || !repo.existsByEmail(email);
    }
}
```

Làm được, nhưng nên cân nhắc:

- Validation chạy trước mọi thứ, kể cả khi request còn lỗi khác. Mỗi request sai định dạng vẫn tốn một truy vấn cơ sở dữ liệu.
- Kiểm tra rồi mới lưu có khoảng hở: hai request cùng email đến cùng lúc đều qua kiểm tra. Chỉ ràng buộc `UNIQUE` trong cơ sở dữ liệu ở module 00-sql mới chắc chắn.

Quy tắc của ghi chú 1: kiểm tra cần tra cứu dữ liệu là **nghiệp vụ**, đặt ở service.

---

## 3.6 Groups

Cùng một DTO cho cả tạo và sửa: khi tạo, `id` phải để trống; khi sửa, `id` bắt buộc.

```java
public interface OnCreate {}
public interface OnUpdate {}

public record ProductForm(
        @Null(groups = OnCreate.class) @NotNull(groups = OnUpdate.class) Long id,
        @NotBlank String name) {}

@PostMapping("/form")
public Object create(@Validated({OnCreate.class, Default.class}) @RequestBody ProductForm f, ...)

@PutMapping("/form")
public Object update(@Validated({OnUpdate.class, Default.class}) @RequestBody ProductForm f, ...)
```

Kết quả thật:

| Request | Lỗi |
|---|---|
| `POST {"id":5,"name":""}` | `id: must be null`, `name: must not be blank` |
| `PUT {"name":""}` | `id: must not be null`, `name: must not be blank` |
| `PATCH` với chỉ `@Validated(OnUpdate.class)` | chỉ `id: must not be null` |

Dòng cuối là bẫy: constraint không ghi `groups` thuộc nhóm `Default`. Chỉ định `OnUpdate` mà quên `Default`, thì `@NotBlank` trên `name` **không chạy**. Luôn liệt kê cả `Default.class`.

`@Valid` không nhận groups. Muốn dùng groups phải dùng `@Validated` của Spring.

---

## 3.7 Groups hay hai DTO

| | Groups | Hai DTO |
|---|---|---|
| Số lớp | Một | Hai |
| Đọc DTO biết được trường nào dùng khi nào | Khó, phải đọc từng annotation | Dễ |
| Gán trường tùy ý ở phần 02 | `id` vẫn có trong lớp, chỉ bị chặn bởi annotation | `CreateRequest` không có `id`, không thể gán |
| Hợp khi | Hai thao tác gần giống nhau | Hai thao tác khác nhau nhiều |

Phần 02 đã khuyên mỗi thao tác một DTO. Với cách đó, phần lớn trường hợp cần groups biến mất. Hãy biết groups để đọc được code cũ, nhưng ưu tiên hai record nhỏ.

---

## 3.8 Câu hỏi ôn tập

1. Một constraint tự viết gồm những phần nào? Ba thuộc tính bắt buộc của annotation là gì?
2. Vì sao validator nên trả `true` khi giá trị là `null`?
3. Muốn so sánh hai trường, đặt annotation ở đâu? Làm sao để lỗi gắn vào trường `to`?
4. Kiểm tra email chưa được đăng ký bằng validator có vấn đề gì?
5. Chỉ định `@Validated(OnUpdate.class)` thì constraint không có `groups` có chạy không?
6. So sánh groups với cách dùng hai DTO.
