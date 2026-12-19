# 4. Autowiring và Qualifier

## Mục lục

1. [Bài toán nhiều bean cùng kiểu](#41-bài-toán-nhiều-bean-cùng-kiểu)
2. [@Primary](#42-primary)
3. [@Qualifier](#43-qualifier)
4. [Qualifier tự định nghĩa](#44-qualifier-tự-định-nghĩa)
5. [@Primary và @Qualifier cùng lúc](#45-primary-và-qualifier-cùng-lúc)
6. [Khớp theo generic](#46-khớp-theo-generic)
7. [@Autowired đặt ở đâu](#47-autowired-đặt-ở-đâu)
8. [Chọn cách cấu hình nào](#48-chọn-cách-cấu-hình-nào)
9. [Lỗi thường gặp](#49-lỗi-thường-gặp)
10. [Câu hỏi ôn tập](#410-câu-hỏi-ôn-tập)

---

## 4.1 Bài toán nhiều bean cùng kiểu

```java
public interface PaymentMethod { void pay(long amount); }

@Component class CardPayment implements PaymentMethod { ... }
@Component class WalletPayment implements PaymentMethod { ... }

@Service
class CheckoutService {
    CheckoutService(PaymentMethod payment) { }   // chọn cái nào?
}
```

Spring không đoán. Nó báo `NoUniqueBeanDefinitionException` và chờ bạn chỉ rõ. Ghi chú này đi qua các cách chỉ rõ đó.

---

## 4.2 @Primary

`@Primary` đặt ở **phía bean**, đánh dấu bean mặc định cho kiểu của nó:

```java
@Component
@Primary
class CardPayment implements PaymentMethod { }
```

Mọi nơi tiêm `PaymentMethod` mà không chỉ định gì sẽ nhận `CardPayment`. Dùng được cả với `@Bean`:

```java
@Bean @Primary
DataSource mainDataSource() { ... }
```

Hai bean cùng kiểu cùng `@Primary` sẽ lại báo lỗi `more than one 'primary' bean found`.

Từ Spring 6.2 có thêm `@Fallback`, ngược với `@Primary`: bean có `@Fallback` chỉ được chọn khi không còn ứng viên nào khác.

---

## 4.3 @Qualifier

`@Qualifier` đặt ở **phía chỗ tiêm**, chọn đích danh một bean:

```java
@Service
class RefundService {
    RefundService(@Qualifier("walletPayment") PaymentMethod payment) { }
}
```

Giá trị trong `@Qualifier` mặc định khớp với **tên bean**. Có thể gắn nhãn riêng cho bean:

```java
@Component
@Qualifier("fast")
class WalletPayment implements PaymentMethod { }

RefundService(@Qualifier("fast") PaymentMethod payment) { }
```

Nhãn không cần duy nhất. Nhiều bean cùng nhãn `"fast"` thì tiêm `@Qualifier("fast") List<PaymentMethod>` nhận được cả nhóm.

Lưu ý với Lombok: `@RequiredArgsConstructor` không chép `@Qualifier` từ field sang tham số constructor, trừ khi cấu hình `lombok.copyableAnnotations` trong file `lombok.config`.

---

## 4.4 Qualifier tự định nghĩa

Chuỗi trong `@Qualifier("fast")` dễ gõ sai. Thay bằng annotation riêng:

```java
@Target({ElementType.TYPE, ElementType.PARAMETER, ElementType.FIELD, ElementType.METHOD})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface Fast { }
```

```java
@Component @Fast
class WalletPayment implements PaymentMethod { }

RefundService(@Fast PaymentMethod payment) { }
```

Gõ sai tên annotation sẽ lỗi biên dịch, và IDE tìm được mọi nơi dùng nó.

---

## 4.5 @Primary và @Qualifier cùng lúc

| | `@Primary` | `@Qualifier` |
|---|---|---|
| Đặt ở | Bean | Chỗ tiêm, có thể cả bean |
| Ý nghĩa | "Tôi là mặc định" | "Tôi muốn đúng cái này" |
| Phạm vi | Toàn ứng dụng | Một chỗ tiêm |

Khi cả hai cùng có, **`@Qualifier` thắng**. Mô hình hay dùng: đánh `@Primary` cho bean phổ biến nhất, chỗ nào cần khác thì dùng `@Qualifier`.

```java
@Component @Primary class CardPayment implements PaymentMethod { }
@Component          class WalletPayment implements PaymentMethod { }

CheckoutService(PaymentMethod p)                          // CardPayment
RefundService(@Qualifier("walletPayment") PaymentMethod p) // WalletPayment
```

---

## 4.6 Khớp theo generic

Spring so khớp cả tham số generic, nên nhiều khi không cần qualifier:

```java
interface Repository<T> { }

@Component class UserRepo  implements Repository<User> { }
@Component class OrderRepo implements Repository<Order> { }

@Service
class UserService {
    UserService(Repository<User> repo) { }    // chỉ UserRepo khớp
}
```

Spring đọc thông tin generic từ chữ ký class, nhờ đó phân biệt được `Repository<User>` và `Repository<Order>` dù Java xóa generic lúc chạy. Với `@Bean`, kiểu trả về của method phải ghi rõ generic để việc khớp này hoạt động.

---

## 4.7 @Autowired đặt ở đâu

| Vị trí | Ghi chú |
|---|---|
| Constructor | Khuyên dùng, bỏ được khi class chỉ có một constructor |
| Setter, method bất kỳ | Phụ thuộc tùy chọn |
| Field | Không khuyên dùng |
| Tham số method `@Bean` | Tự động, không cần ghi |

`@Inject` của `jakarta.inject` tương đương `@Autowired`, và `@Named` tương đương `@Qualifier`. Spring hỗ trợ cả hai nếu có thư viện `jakarta.inject-api`, nhưng dự án Spring thường dùng annotation của Spring.

---

## 4.8 Chọn cách cấu hình nào

| Tình huống | Nên dùng |
|---|---|
| Class do bạn viết | `@Component` và constructor injection |
| Class của thư viện, logic tạo phức tạp | `@Bean` trong `@Configuration` |
| Nhiều bean cùng kiểu, có một cái phổ biến | `@Primary` |
| Chọn bean cụ thể ở một chỗ | `@Qualifier` hoặc qualifier tự định nghĩa |
| Dự án cũ có sẵn XML | `@ImportResource`, chuyển dần sang Java |

Một dự án thực tế thường trộn cả ba: phần lớn là `@Component`, vài class `@Configuration` cho thư viện, và đôi khi một file XML cũ.

---

## 4.9 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchBeanDefinitionException` | Quên `@ComponentScan`, class nằm ngoài package quét | Sửa package quét |
| `ConflictingBeanDefinitionException` | Hai class `@Component` trùng tên bean | Đặt tên riêng |
| `NoUniqueBeanDefinitionException` | Nhiều ứng viên, thiếu `@Qualifier`, `@Primary` | Thêm một trong hai |
| `more than one 'primary' bean found` | Hai bean cùng kiểu cùng `@Primary` | Bỏ một `@Primary` |
| Có hai object của một bean | `@Bean` nằm trong class không có `@Configuration` | Thêm `@Configuration` hoặc nhận qua tham số |
| `@Qualifier` trên field bị bỏ qua | Lombok sinh constructor không chép annotation | Cấu hình `lombok.config` hoặc tự viết constructor |

---

## 4.10 Câu hỏi ôn tập

1. `@Primary` và `@Qualifier` khác nhau về vị trí đặt và ý nghĩa ra sao?
2. Khi bean có `@Primary` và chỗ tiêm có `@Qualifier` trỏ tới bean khác, bean nào được chọn?
3. Vì sao nên tạo qualifier tự định nghĩa thay cho chuỗi?
4. Làm sao Spring phân biệt `Repository<User>` và `Repository<Order>` dù Java xóa generic?
5. `@Fallback` trong Spring 6.2 dùng để làm gì?
6. Một dự án thực tế thường trộn các cách cấu hình thế nào?
