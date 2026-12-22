# 4. Chiến lược test

## Mục lục

1. [H2 không phải CSDL thật](#41-h2-không-phải-csdl-thật)
2. [CSDL thật trong container](#42-csdl-thật-trong-container)
3. [@DataJpaTest hay @SpringBootTest](#43-datajpatest-hay-springboottest)
4. [Test nào đáng viết](#44-test-nào-đáng-viết)
5. [Test số câu SQL](#45-test-số-câu-sql)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 H2 không phải CSDL thật

H2 nhanh và không cần cài gì, nhưng khác CSDL production ở nhiều điểm:

- Cú pháp native query riêng của PostgreSQL hay MySQL.
- Kiểu dữ liệu như `jsonb`, mảng, `enum` của PostgreSQL.
- Hành vi khóa, mức cô lập, thứ tự sắp xếp chuỗi tiếng Việt.
- `ddl-auto` tạo bảng trong test, nhưng production dùng script migration.

Test xanh trên H2 chỉ chứng minh code đúng **trên H2**.

---

## 4.2 CSDL thật trong container

Theo tài liệu Spring Boot, Testcontainers chạy CSDL thật trong Docker cho mỗi lần test:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Testcontainers
class ProductRepositoryPostgresTest {
    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16");
}
```

- `replace = NONE` tắt việc thay bằng CSDL nhúng.
- `@ServiceConnection` tự đặt URL, tài khoản cho `DataSource`.

Module này chạy không có Docker nên đoạn trên chưa được chạy thử. Cách dùng phổ biến: H2 cho vòng phản hồi nhanh khi viết code, container cho bộ test chạy trên CI.

---

## 4.3 @DataJpaTest hay @SpringBootTest

| | `@DataJpaTest` | `@SpringBootTest` |
|---|---|---|
| Nạp | Lát cắt JPA, kết quả thật 105 bean | Toàn bộ ứng dụng |
| Giao dịch | Mỗi test một giao dịch, rollback | Không, trừ khi tự đặt `@Transactional` |
| CSDL | Nhúng, thay thế mặc định | Như cấu hình |
| Hợp với | Repository, ánh xạ, truy vấn | Luồng xuyên tầng, giao dịch thật |

Các thí nghiệm ở phần 03 đến 05 dùng `@SpringBootTest` với `TransactionTemplate` chính vì cần ranh giới giao dịch **thật**, không bị giao dịch của test che như ghi chú 3.

---

## 4.4 Test nào đáng viết

| Đáng test | Không cần test |
|---|---|
| Method truy vấn tự viết bằng `@Query` | `save`, `findById`, `deleteById` có sẵn |
| Method theo tên phức tạp | Getter, setter của entity |
| Ánh xạ đặc biệt: converter, embeddable, enum | Spring Data đã được kiểm thử |
| Ràng buộc: duy nhất, khóa ngoại, `@Version` | |
| Số câu SQL của truy vấn nóng | |

Kiểm tra truy vấn với dữ liệu biên: rỗng, một phần tử, giá trị `null`, chuỗi có ký tự `%`.

---

## 4.5 Test số câu SQL

Từ phần 05: một test khẳng định truy vấn danh sách đơn hàng không quá một số câu SQL nhất định.

```java
@Test
void orderListHasNoNPlusOne() {
    tem.flush(); tem.clear();
    SqlCapture.clear();
    orderListService.list();
    assertThat(SqlCapture.all()).hasSizeLessThanOrEqualTo(2);
}
```

`flush` và `clear` trước khi đếm để bộ đệm cấp một không làm số câu ít hơn thực tế. Test này bảo vệ hiệu năng khi người khác thêm một getter vào mapper DTO.

---

## 4.6 Câu hỏi ôn tập

1. Kể ba điểm H2 có thể khác CSDL production.
2. `replace = NONE` và `@ServiceConnection` làm gì?
3. So sánh `@DataJpaTest` và `@SpringBootTest`.
4. Method nào của repository đáng viết test, method nào không?
5. Vì sao cần `flush` và `clear` trước khi đếm câu SQL?
