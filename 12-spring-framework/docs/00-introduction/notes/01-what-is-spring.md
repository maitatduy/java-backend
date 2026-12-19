# 1. Spring là gì

## Mục lục

1. [Vấn đề khi tự tạo object](#11-vấn-đề-khi-tự-tạo-object)
2. [Spring Framework là gì](#12-spring-framework-là-gì)
3. [IoC container và bean](#13-ioc-container-và-bean)
4. [Spring làm gì cho bạn](#14-spring-làm-gì-cho-bạn)
5. [Lịch sử và phiên bản](#15-lịch-sử-và-phiên-bản)
6. [Spring không phải là gì](#16-spring-không-phải-là-gì)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vấn đề khi tự tạo object

Trong một ứng dụng Java thuần, mỗi class tự tạo những object mà nó cần:

```java
public class OrderService {
    private final OrderRepository repo = new MySqlOrderRepository();
    private final EmailSender email = new SmtpEmailSender("smtp.gmail.com", 587);

    public void placeOrder(Order order) {
        repo.save(order);
        email.send(order.customerEmail(), "Đặt hàng thành công");
    }
}
```

Cách viết này có nhiều vấn đề khi ứng dụng lớn dần:

- **Phụ thuộc chặt:** `OrderService` biết chính xác class cài đặt là `MySqlOrderRepository`. Muốn đổi sang PostgreSQL phải sửa code của `OrderService`.
- **Khó test:** không thể thay `SmtpEmailSender` bằng một bản giả khi viết unit test, mỗi lần test sẽ gửi email thật.
- **Cấu hình rải rác:** địa chỉ SMTP, cổng, mật khẩu nằm lẫn trong code nghiệp vụ.
- **Tạo trùng lặp:** mỗi service lại tự `new` một repository riêng, trong khi chỉ cần một object dùng chung.
- **Thứ tự khởi tạo:** khi có hàng trăm class phụ thuộc nhau, tự quản lý việc tạo theo đúng thứ tự là rất mệt.

---

## 1.2 Spring Framework là gì

**Spring Framework** là một framework mã nguồn mở cho Java, ra đời để giải quyết đúng các vấn đề trên. Ý tưởng cốt lõi:

> Bạn mô tả các object cần có và chúng phụ thuộc nhau ra sao. Spring tạo, nối và quản lý chúng cho bạn.

Viết lại ví dụ trên theo cách của Spring:

```java
@Service
public class OrderService {
    private final OrderRepository repo;
    private final EmailSender email;

    public OrderService(OrderRepository repo, EmailSender email) {
        this.repo = repo;
        this.email = email;
    }
}
```

`OrderService` không còn `new` bất kỳ thứ gì. Nó chỉ khai báo cần một `OrderRepository` và một `EmailSender`. Việc chọn class cài đặt nào là trách nhiệm của Spring.

---

## 1.3 IoC container và bean

Hai khái niệm quan trọng nhất của Spring:

| Khái niệm | Nghĩa |
|---|---|
| **IoC container** | Thành phần của Spring tạo object, tiêm phụ thuộc và quản lý vòng đời của chúng |
| **Bean** | Object do container tạo và quản lý |

**IoC** là viết tắt của Inversion of Control, tức đảo ngược quyền điều khiển. Bình thường code của bạn điều khiển việc tạo object. Với Spring, quyền đó được giao cho container.

Container cần hai thứ để làm việc:

1. **Các class** của bạn, ví dụ `OrderService`, `MySqlOrderRepository`.
2. **Cấu hình**, cho biết class nào là bean và nối với nhau thế nào. Cấu hình có thể viết bằng annotation, Java config hoặc XML.

Từ hai thứ đó, container tạo ra một ứng dụng đã được nối sẵn, sẵn sàng sử dụng.

Không phải object nào cũng là bean. Các object dữ liệu như `Order`, `User`, DTO vẫn được tạo bằng `new` như bình thường. Bean thường là các thành phần **dịch vụ** sống suốt ứng dụng: service, repository, controller, client gọi API, cấu hình.

---

## 1.4 Spring làm gì cho bạn

| Việc | Không có Spring | Có Spring |
|---|---|---|
| Tạo object | Tự `new` ở khắp nơi | Container tạo |
| Nối phụ thuộc | Tự truyền qua constructor | Container tự tiêm |
| Chia sẻ object | Tự viết singleton | Bean mặc định là singleton |
| Cấu hình | Hardcode hoặc tự đọc file | `@Value`, `Environment`, profile |
| Logic dùng chung | Lặp lại ở mọi method | AOP |
| Transaction | Tự `commit`, `rollback` | `@Transactional` |

Những lợi ích này tích lũy dần. Ở phần này bạn mới thấy phần đầu tiên là tạo và nối object. Các phần sau sẽ lần lượt đi qua cấu hình, vòng đời và AOP.

---

## 1.5 Lịch sử và phiên bản

| Năm | Mốc |
|---|---|
| 2002 | Rod Johnson viết cuốn sách về J2EE, chứa nền tảng ý tưởng của Spring |
| 2004 | Spring Framework 1.0, cấu hình chủ yếu bằng XML |
| 2009 | Spring 3.0, hỗ trợ Java config với `@Configuration` |
| 2014 | Spring Boot 1.0 ra đời |
| 2017 | Spring 5, hỗ trợ lập trình reactive với WebFlux |
| 2022 | Spring 6, yêu cầu Java 17, chuyển từ `javax` sang `jakarta` |

Bộ ghi chú này dùng **Spring Framework 6.2** với **Java 17**. Điểm cần nhớ khi đọc tài liệu cũ: từ Spring 6, các annotation như `@PostConstruct` nằm trong package `jakarta.annotation`, không còn là `javax.annotation`.

---

## 1.6 Spring không phải là gì

- **Không phải ngôn ngữ mới:** Spring chỉ là thư viện Java, code vẫn là Java thuần.
- **Không bắt buộc dùng hết:** bạn có thể chỉ dùng phần IoC container mà không cần web hay database.
- **Không phải Spring Boot:** Spring Boot là một dự án xây trên Spring Framework, giúp cấu hình tự động. Hiểu Spring Framework trước giúp bạn biết Spring Boot đang làm gì bên dưới.
- **Không phải phép màu:** mọi thứ Spring làm đều dựa trên reflection, proxy và các quy tắc rõ ràng. Hiểu các quy tắc đó là mục tiêu của module này.

---

## 1.7 Câu hỏi ôn tập

1. Nêu ba vấn đề của việc tự `new` object phụ thuộc trong class.
2. IoC là gì? Quyền điều khiển nào bị đảo ngược?
3. Bean là gì? Có phải mọi object trong ứng dụng Spring đều là bean không?
4. Container cần những gì để tạo ra ứng dụng?
5. Vì sao từ Spring 6 phải dùng `jakarta.annotation.PostConstruct` thay cho `javax.annotation.PostConstruct`?
6. Spring Framework và Spring Boot khác nhau thế nào?
