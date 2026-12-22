# 4. Thông điệp lỗi

## Mục lục

1. [Thông điệp mặc định](#41-thông-điệp-mặc-định)
2. [Thuộc tính message](#42-thuộc-tính-message)
3. [Tham số trong thông điệp](#43-tham-số-trong-thông-điệp)
4. [ValidationMessages.properties](#44-validationmessagesproperties)
5. [Ghi đè thông điệp mặc định](#45-ghi-đè-thông-điệp-mặc-định)
6. [Ngôn ngữ theo Accept-Language](#46-ngôn-ngữ-theo-accept-language)
7. [Thông điệp cho ai đọc](#47-thông-điệp-cho-ai-đọc)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Thông điệp mặc định

Các ghi chú trước toàn thấy thông điệp tiếng Anh: `must not be blank`, `must be greater than 0`. Chúng đến từ file thông điệp có sẵn trong jar của Hibernate Validator. Có bốn cách thay đổi, từ cụ thể tới tổng quát:

| Cách | Phạm vi |
|---|---|
| Viết thẳng chuỗi vào `message` | Một trường |
| `message = "{khóa}"` và khai báo khóa trong file | Mọi chỗ dùng khóa đó |
| Ghi đè khóa mặc định trong file | Mọi constraint cùng loại trong ứng dụng |
| File theo ngôn ngữ | Theo `Accept-Language` của client |

---

## 4.2 Thuộc tính message

```java
public record Msg(
        @NotBlank(message = "Tên không được để trống") String name,
        @Size(min = 3, max = 10, message = "{app.size}") String code,
        @Min(value = 18, message = "Tuổi phải từ {value} trở lên") Integer age,
        @NotNull String other) {}
```

Gửi `{"name":"","code":"ab","age":15}`, kết quả thật:

```text
age   : Tuổi phải từ 18 trở lên
code  : Độ dài phải từ 3 đến 10 ký tự
name  : Tên không được để trống
other : must not be null
```

Viết thẳng chuỗi thì nhanh, nhưng cùng câu "không được để trống" sẽ bị chép lại ở hàng chục DTO, và không dịch được sang ngôn ngữ khác.

---

## 4.3 Tham số trong thông điệp

Trong thông điệp, `{tên thuộc tính}` được thay bằng giá trị của thuộc tính đó trên annotation:

| Thông điệp | Annotation | Kết quả thật |
|---|---|---|
| `Tuổi phải từ {value} trở lên` | `@Min(value = 18)` | `Tuổi phải từ 18 trở lên` |
| `Độ dài phải từ {min} đến {max} ký tự` | `@Size(min = 3, max = 10)` | `Độ dài phải từ 3 đến 10 ký tự` |

Không phải lặp lại con số trong chuỗi. Đổi `@Size(max = 20)` thì thông điệp tự đổi theo.

Dấu ngoặc nhọn có nghĩa riêng: `{...}` là tham số hoặc khóa tra cứu. Theo tài liệu Hibernate Validator, còn có biểu thức dạng `${...}`. Đừng bao giờ ghép **dữ liệu của người dùng** vào thông điệp mẫu rồi đưa cho validator xử lý: thông điệp mẫu được diễn giải như biểu thức.

---

## 4.4 ValidationMessages.properties

Tạo file `src/main/resources/ValidationMessages.properties`:

```properties
app.vnphone=Số điện thoại không hợp lệ
app.size=Độ dài phải từ {min} đến {max} ký tự
```

Dùng bằng `message = "{app.size}"`, hoặc làm giá trị mặc định cho constraint tự viết như `@VnPhone` ở ghi chú 3.

Về bảng mã: phần 00 đã cho thấy `application.properties` đọc theo ISO-8859-1 nên tiếng Việt hiện thành `tá»«`. File `ValidationMessages.properties` được đọc qua `ResourceBundle` của Java, từ Java 9 đọc theo UTF-8. Kết quả thật: file lưu UTF-8 với chữ tiếng Việt viết thẳng cho ra đúng `Số điện thoại không hợp lệ`. Hai file cùng đuôi `.properties`, cách đọc khác nhau.

Tên file và vị trí là cố định theo đặc tả: đúng tên `ValidationMessages`, nằm ở gốc classpath.

---

## 4.5 Ghi đè thông điệp mặc định

Khóa của các constraint có sẵn có dạng `jakarta.validation.constraints.TênConstraint.message`. Thêm vào file:

```properties
jakarta.validation.constraints.NotNull.message=Không được để trống
```

Kết quả thật với trường `other` chỉ có `@NotNull`, không viết `message`:

```text
other : Không được để trống
```

Mọi `@NotNull` trong ứng dụng đổi theo. Các khóa hay ghi đè:

```properties
jakarta.validation.constraints.NotNull.message=Không được để trống
jakarta.validation.constraints.NotBlank.message=Không được để trống
jakarta.validation.constraints.NotEmpty.message=Phải có ít nhất một phần tử
jakarta.validation.constraints.Size.message=Độ dài phải từ {min} đến {max}
jakarta.validation.constraints.Min.message=Phải lớn hơn hoặc bằng {value}
jakarta.validation.constraints.Max.message=Phải nhỏ hơn hoặc bằng {value}
jakarta.validation.constraints.Positive.message=Phải lớn hơn 0
jakarta.validation.constraints.Email.message=Email không hợp lệ
```

---

## 4.6 Ngôn ngữ theo Accept-Language

Spring đưa ngôn ngữ từ header `Accept-Language` vào validator. Kết quả thật với trường `@NotNull String other`, file thông điệp chỉ có hai khóa `app.*`:

| `Accept-Language` | Thông điệp |
|---|---|
| không gửi | `must not be null` |
| `fr` | `ne doit pas être nul` |
| `de` | `darf nicht null sein` |
| `vi` | `must not be null` |

Hibernate Validator có sẵn bản dịch cho nhiều ngôn ngữ nhưng không có tiếng Việt, nên `vi` rơi về tiếng Anh. Muốn hỗ trợ nhiều ngôn ngữ, tạo thêm file theo hậu tố: `ValidationMessages_vi.properties`, `ValidationMessages_en.properties`.

Với một ứng dụng chỉ phục vụ người Việt, cách đơn giản nhất là ghi đè khóa mặc định trong `ValidationMessages.properties` như mục 4.5. File của bạn được tra **trước** bản dịch có sẵn, kết quả thật khi gửi `Accept-Language: fr`:

| Trường | Có ghi đè khóa trong file của bạn | Thông điệp |
|---|---|---|
| `@NotNull` | Có | `Không được để trống` |
| `@NotBlank` | Không | `ne doit pas être vide` |

Khóa nào chưa ghi đè thì client vẫn nhận bản dịch có sẵn theo ngôn ngữ của họ. Ứng dụng một ngôn ngữ nên ghi đè đủ mọi constraint đang dùng để thông điệp nhất quán.

---

## 4.7 Thông điệp cho ai đọc

Thông điệp validation có hai người đọc:

| Người đọc | Cần |
|---|---|
| Lập trình viên giao diện | Tên trường, mã lỗi ổn định để xử lý bằng code |
| Người dùng cuối | Câu dễ hiểu, đúng ngôn ngữ |

Đừng để giao diện so sánh chuỗi `"Không được để trống"` để quyết định hành vi: sửa câu chữ là làm hỏng giao diện. Phần 04 sẽ trả về cả tên trường, mã constraint như `NotBlank`, và thông điệp, trong một định dạng thống nhất.

Không đưa thông tin nội bộ vào thông điệp: tên bảng, tên lớp, biểu thức chính quy dài. Thông điệp mặc định của `@Pattern` là `must match "0[0-9]{9}"`, lộ ra biểu thức và vô nghĩa với người dùng, nên luôn viết `message` riêng cho `@Pattern`.

---

## 4.8 Câu hỏi ôn tập

1. Nêu bốn cách thay đổi thông điệp validation, từ cụ thể tới tổng quát.
2. `{value}`, `{min}`, `{max}` trong thông điệp được thay bằng gì?
3. Vì sao tiếng Việt trong `ValidationMessages.properties` hiện đúng còn trong `application.properties` thì không?
4. Viết dòng ghi đè thông điệp của mọi `@NotBlank` trong ứng dụng.
5. Client gửi `Accept-Language: fr` thì nhận thông điệp ngôn ngữ nào? Còn `vi`?
6. Vì sao giao diện không nên dựa vào nội dung thông điệp? Vì sao nên viết `message` riêng cho `@Pattern`?
