# 1. Khai báo biến và đặt tên

## Mục lục

1. [Biến là gì](#11-biến-là-gì)
2. [Cú pháp khai báo](#12-cú-pháp-khai-báo)
3. [Khai báo, khởi tạo và gán lại](#13-khai-báo-khởi-tạo-và-gán-lại)
4. [Kiểu tĩnh và ý nghĩa của nó](#14-kiểu-tĩnh-và-ý-nghĩa-của-nó)
5. [Quy tắc đặt tên bắt buộc](#15-quy-tắc-đặt-tên-bắt-buộc)
6. [Quy ước đặt tên](#16-quy-ước-đặt-tên)
7. [Đặt tên tốt](#17-đặt-tên-tốt)
8. [Câu hỏi ôn tập](#18-câu-hỏi-ôn-tập)

---

## 1.1 Biến là gì

**Biến** là một vùng nhớ được đặt tên, dùng để lưu dữ liệu mà chương trình cần đọc hoặc thay đổi trong lúc chạy.

Có thể hình dung biến như một chiếc hộp có dán nhãn:

- **Nhãn** là tên biến, giúp lập trình viên gọi tới chiếc hộp mà không cần biết địa chỉ bộ nhớ thật.
- **Hình dạng hộp** là kiểu dữ liệu, quyết định hộp chứa được loại dữ liệu nào và lớn bao nhiêu.
- **Thứ bên trong hộp** là giá trị hiện tại của biến.

Mỗi biến trong Java luôn có ba thành phần:

| Thành phần | Ví dụ | Ý nghĩa |
|---|---|---|
| **Kiểu** | `int` | Loại dữ liệu và kích thước vùng nhớ |
| **Tên** | `age` | Định danh để truy cập biến |
| **Giá trị** | `20` | Dữ liệu đang được lưu |

Với kiểu primitive như `int`, giá trị được lưu trực tiếp trong biến. Với kiểu tham chiếu như `String`, biến chỉ lưu **địa chỉ** của object nằm trên Heap. Phần này sẽ được học kỹ ở chủ đề kiểu dữ liệu.

---

## 1.2 Cú pháp khai báo

Cú pháp tổng quát:

```java
kiểu tên = giá trị;
```

Ví dụ:

```java
int age = 20;
double price = 99.5;
boolean active = true;
String name = "Duy";
```

Những điểm cần nhớ:

- Mỗi câu lệnh kết thúc bằng dấu chấm phẩy `;`.
- Dấu `=` là **phép gán**, không phải phép so sánh. Phép so sánh bằng là `==`.
- Biến **phải được khai báo trước khi sử dụng**. Dùng một tên chưa khai báo sẽ gây lỗi biên dịch `cannot find symbol`.
- Trong cùng một phạm vi, **không được khai báo hai biến trùng tên**.

---

## 1.3 Khai báo, khởi tạo và gán lại

Ba thao tác này thường bị gộp chung nhưng thực chất khác nhau:

| Thao tác | Ví dụ | Ý nghĩa |
|---|---|---|
| **Khai báo** | `int count;` | Báo cho trình biên dịch biết có một biến tên `count` kiểu `int` |
| **Khởi tạo** | `count = 10;` | Gán giá trị **đầu tiên** cho biến |
| **Gán lại** | `count = 15;` | Thay giá trị cũ bằng giá trị mới, giá trị cũ bị mất |

Có thể khai báo và khởi tạo trong cùng một câu lệnh, đây là cách viết phổ biến nhất:

```java
int total = 0;
```

Khai báo nhiều biến cùng kiểu trên một dòng:

```java
int x = 1, y = 2, z = 3;
```

Cách viết này hợp lệ nhưng nên hạn chế. Mỗi biến một dòng giúp code dễ đọc và dễ xem thay đổi trong git hơn.

Giá trị gán cho biến có thể là một biểu thức, không nhất thiết là một hằng số:

```java
int a = 5;
int b = a * 2 + 1;   // b bằng 11
a = a + 1;           // đọc a, cộng 1, rồi ghi lại vào a
```

Câu lệnh `a = a + 1` không có nghĩa là "a bằng a cộng 1" theo kiểu toán học. JVM tính vế phải trước, sau đó ghi kết quả vào biến ở vế trái.

---

## 1.4 Kiểu tĩnh và ý nghĩa của nó

Java là ngôn ngữ **kiểu tĩnh**: kiểu của biến được xác định khi khai báo và **không bao giờ thay đổi**.

```java
int age = 20;
age = 21;        // hợp lệ: vẫn là int
age = "hai mươi"; // lỗi biên dịch: incompatible types
```

So với các ngôn ngữ kiểu động như JavaScript hay Python, nơi một biến có thể lúc chứa số, lúc chứa chuỗi, kiểu tĩnh mang lại các lợi ích:

- **Bắt lỗi sớm:** sai kiểu bị phát hiện ngay khi biên dịch, trước khi chương trình chạy.
- **IDE hỗ trợ tốt hơn:** gợi ý code, tự động đổi tên, tìm chỗ sử dụng đều chính xác.
- **Code tự giải thích:** nhìn khai báo là biết biến chứa gì.
- **Hiệu năng:** JVM biết trước kích thước dữ liệu nên tối ưu được tốt hơn.

---

## 1.5 Quy tắc đặt tên bắt buộc

Tên biến, gọi chung là **identifier**, phải tuân theo các quy tắc sau. Vi phạm sẽ gây lỗi biên dịch.

| Quy tắc | Hợp lệ | Không hợp lệ |
|---|---|---|
| Ký tự đầu tiên là chữ cái, `_` hoặc `$` | `age`, `_count`, `$price` | `2age` |
| Các ký tự tiếp theo chỉ gồm chữ, số, `_`, `$` | `user1`, `max_value` | `my-name`, `a+b`, `email@` |
| Không chứa khoảng trắng | `userName` | `user name` |
| Không trùng từ khóa | `clazz`, `newValue` | `class`, `new`, `int` |
| Không trùng literal `true`, `false`, `null` | `isTrue` | `true` |
| Không dùng riêng một dấu `_`, từ Java 9 | `_value` | `_` |

Thêm hai điểm quan trọng:

- **Java phân biệt chữ hoa và chữ thường.** `age`, `Age` và `AGE` là ba biến khác nhau. Không nên tận dụng điều này vì rất dễ gây nhầm lẫn.
- **`var` không phải từ khóa** mà là tên kiểu dành riêng. Về mặt kỹ thuật `int var = 1;` vẫn hợp lệ, nhưng tuyệt đối không nên đặt tên như vậy.

Một số từ khóa thường gặp: `class`, `public`, `private`, `static`, `final`, `void`, `int`, `long`, `double`, `boolean`, `if`, `else`, `for`, `while`, `return`, `new`, `this`, `super`, `try`, `catch`.

Java cho phép dùng chữ có dấu như `tuổi` làm tên biến vì hỗ trợ Unicode. Tuy vậy, quy ước chung là **chỉ dùng chữ tiếng Anh không dấu** để tránh lỗi mã hóa và giúp mọi người đều đọc được.

---

## 1.6 Quy ước đặt tên

Quy ước không bắt buộc về mặt cú pháp, nhưng là chuẩn chung của cộng đồng Java. Code không theo quy ước sẽ bị đánh giá là thiếu chuyên nghiệp khi review.

| Thành phần | Kiểu viết | Ví dụ |
|---|---|---|
| Biến, tham số, method | **camelCase**: chữ đầu viết thường, mỗi từ sau viết hoa chữ cái đầu | `totalPrice`, `userName`, `calculateTax` |
| Hằng số | **UPPER_SNAKE_CASE**: viết hoa toàn bộ, nối bằng `_` | `MAX_SIZE`, `DEFAULT_TIMEOUT` |
| Class, interface, enum, record | **PascalCase**: viết hoa chữ cái đầu của mọi từ | `UserService`, `OrderStatus` |
| Package | **chữ thường**, các phần nối bằng dấu chấm | `com.backend.javacore` |

Một số quy ước bổ sung:

- Biến kiểu `boolean` nên bắt đầu bằng `is`, `has`, `can`, `should`: `isActive`, `hasPermission`, `canEdit`.
- Biến chứa danh sách nên dùng danh từ số nhiều: `users`, `orderItems`.
- Không dùng `$` trong tên tự đặt. Ký tự này được trình biên dịch dùng cho các class sinh tự động.
- Không bắt đầu tên bằng `_`. Cách này phổ biến ở ngôn ngữ khác nhưng không phải phong cách Java.

---

## 1.7 Đặt tên tốt

Tên biến là tài liệu rẻ nhất và hiệu quả nhất. Code được đọc nhiều hơn được viết rất nhiều lần.

| Tên kém | Tên tốt | Lý do |
|---|---|---|
| `d` | `daysUntilExpiry` | Nói rõ ý nghĩa và đơn vị |
| `list` | `activeUsers` | Nói rõ chứa gì |
| `flag` | `isPaid` | Nói rõ điều kiện đúng sai |
| `temp`, `data` | `discountedPrice` | Tên chung chung không mang thông tin |
| `userNameString` | `userName` | Không cần lặp lại kiểu trong tên |

Ngoại lệ được chấp nhận: biến đếm trong vòng lặp ngắn có thể dùng `i`, `j`, `k`.

---

## 1.8 Câu hỏi ôn tập

1. Ba thành phần của một biến là gì?
2. Phân biệt khai báo, khởi tạo và gán lại.
3. Câu lệnh `a = a + 1` được JVM thực hiện theo thứ tự nào?
4. Vì sao `age = "hai mươi"` gây lỗi khi `age` đã khai báo là `int`?
5. Trong các tên sau, tên nào không hợp lệ và vì sao: `_total`, `2nd`, `first-name`, `$cost`, `class`, `Class`?
6. Hằng số và biến thường được đặt tên theo quy ước nào?
7. Đặt tên cho biến `boolean` cho biết đơn hàng đã được giao hay chưa.
