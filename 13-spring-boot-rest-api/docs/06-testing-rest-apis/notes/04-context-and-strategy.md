# 4. Context và chiến lược test

## Mục lục

1. [Context được dùng lại](#41-context-được-dùng-lại)
2. [Số đo thật](#42-số-đo-thật)
3. [Cái giá của @MockitoBean](#43-cái-giá-của-mockitobean)
4. [Giữ số context ít](#44-giữ-số-context-ít)
5. [Kim tự tháp test](#45-kim-tự-tháp-test)
6. [Test gì ở tầng nào](#46-test-gì-ở-tầng-nào)
7. [Những thứ không nên test](#47-những-thứ-không-nên-test)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Context được dùng lại

Dựng một context Spring tốn thời gian. Spring Test giữ các context đã dựng trong một **bộ nhớ đệm**, khóa là toàn bộ cấu hình của test: lớp cấu hình, profile, thuộc tính, các bean bị thay bằng mock. Hai lớp test có cùng cấu hình dùng chung **một** context.

Kiểm chứng bằng cách in mã định danh của context trong ba lớp test:

```java
@SpringBootTest(webEnvironment = RANDOM_PORT) class TestedControllerIT { ... }   // không mock
@SpringBootTest(webEnvironment = RANDOM_PORT) class SecondIT { ... }             // không mock
@SpringBootTest(webEnvironment = RANDOM_PORT) class ThirdMockIT {
    @MockitoBean ProductService service;                                          // có mock
}
```

Kết quả thật:

```text
SECONDIT ctx=1666419636 beans=349
FIRSTIT  ctx=1666419636 PORT=52664
THIRDIT  ctx=1417802244
```

`SecondIT` và `TestedControllerIT` cùng một context. `ThirdMockIT` có thêm `@MockitoBean`, cấu hình khác, nên Spring phải dựng context **mới**.

---

## 4.2 Số đo thật

Kết quả thật của một lần chạy cả bộ:

| Lớp test | Loại | Dòng `Started ... in` | Tổng thời gian lớp |
|---|---|---|---|
| `SecondIT` | Toàn bộ, dựng context mới | 23,2 giây | 29,7 giây |
| `SliceContentsTest` | Lát cắt, dựng context mới | 7,3 giây | 7,6 giây |
| `TestedControllerIT` | Toàn bộ, **dùng lại** context của `SecondIT` | Không có | 8,9 giây |
| `TestedControllerWebMvcTest` | Lát cắt, **dùng lại** context của `SliceContentsTest` | Không có | 2,0 giây cho 5 test |
| `ThirdMockIT` | Toàn bộ, có `@MockitoBean`, dựng context mới | 22,2 giây | 22,3 giây |

Số tuyệt đối phụ thuộc máy, máy thử nghiệm này khá chậm. Điều quan trọng là tỉ lệ:

- Dựng context lát cắt nhanh gấp khoảng ba lần context toàn bộ.
- Dùng lại context gần như miễn phí: năm test lát cắt chạy trong 2 giây.
- Mỗi cấu hình khác nhau là một lần dựng context nữa.

`Started` không xuất hiện ở lớp dùng lại context, vì Spring không khởi động lại gì cả.

---

## 4.3 Cái giá của @MockitoBean

`ThirdMockIT` chỉ khác `SecondIT` đúng một dòng `@MockitoBean`, và tốn thêm 22 giây. Trong một dự án có 30 lớp `@SpringBootTest`, mỗi lớp mock một tổ hợp bean khác nhau, bộ test phải dựng 30 context.

Ngoài thời gian, theo tài liệu Spring, bộ nhớ đệm giữ tối đa 32 context. Mỗi context toàn bộ giữ một Tomcat, các luồng, kết nối cơ sở dữ liệu. Nhiều context có thể làm cạn bộ nhớ của máy CI.

---

## 4.4 Giữ số context ít

- Trong `@SpringBootTest`, hạn chế `@MockitoBean`. Test toàn bộ nên dùng bean thật, đó là ý nghĩa của nó.
- Khi cần mock trong test toàn bộ, ví dụ một dịch vụ thanh toán bên ngoài, đưa mock đó vào **một lớp cơ sở chung** để mọi lớp test dùng cùng một cấu hình.
- Cùng profile, cùng thuộc tính cho mọi test toàn bộ.
- Tránh `@DirtiesContext`: nó buộc Spring bỏ context sau test và dựng lại.

---

## 4.5 Kim tự tháp test

```text
                /\
               /  \         ít:  @SpringBootTest RANDOM_PORT, luồng chính đầu cuối
              /----\
             /      \       vừa: @WebMvcTest cho mọi endpoint, mọi mã lỗi
            /--------\
           /          \     nhiều: unit test thuần cho service, mapper, validator
          /------------\
```

| Tầng | Tốc độ | Bắt được lỗi |
|---|---|---|
| Unit test thuần, không Spring | Mili giây | Logic nghiệp vụ |
| `@WebMvcTest` | Giây, context nhỏ | Đường dẫn, JSON, validation, mã trạng thái, advice |
| `@SpringBootTest` | Chục giây | Cấu hình, các tầng phối hợp, filter |

Unit test thuần cho service không cần annotation Spring nào: `new ProductService()` rồi gọi method, như module 04-junit.

---

## 4.6 Test gì ở tầng nào

| Cần kiểm tra | Tầng |
|---|---|
| Giảm giá tính đúng | Unit test service |
| `POST` thiếu tên trả 400 với `errors[0].field = "name"` | `@WebMvcTest` |
| `ProductNotFoundException` thành 404 ProblemDetail | `@WebMvcTest` |
| `If-Match` cũ trả 412 | `@WebMvcTest`, service mock ném ngoại lệ |
| Tạo rồi đọc lại được, dữ liệu lưu thật | `@SpringBootTest` |
| Ứng dụng khởi động được với cấu hình thật | `@SpringBootTest`, một test là đủ |
| Câu truy vấn đúng | `@DataJpaTest`, module 15 |
| Chỉ người có quyền mới gọi được | `@WebMvcTest` cùng Spring Security, module 17 |

Spring Initializr tạo sẵn một test `contextLoads()` trống với `@SpringBootTest`. Nó kiểm tra ứng dụng khởi động được, và nên được giữ lại.

---

## 4.7 Những thứ không nên test

- Code của Spring: không cần test rằng `@GetMapping` hoạt động.
- Getter, setter, record.
- Lặp lại cùng một kiểm tra ở cả ba tầng.
- Chi tiết không thuộc hợp đồng: thứ tự trường trong JSON, câu chữ chính xác của `detail` khi đã có `code`.

Test tốt mô tả **hành vi** mà client nhìn thấy. Khi refactor bên trong mà hành vi không đổi, test không nên đỏ.

---

## 4.8 Câu hỏi ôn tập

1. Spring Test dùng lại context khi nào? Khóa của bộ nhớ đệm gồm những gì?
2. Vì sao thêm một `@MockitoBean` vào `@SpringBootTest` làm bộ test chậm hơn?
3. Nêu ba cách giữ số context ít.
4. Vẽ kim tự tháp test và nêu tốc độ, loại lỗi của mỗi tầng.
5. Kiểm tra "thiếu tên trả 400" nên viết ở tầng nào? Vì sao không dùng `@SpringBootTest`?
6. Kể ba thứ không nên test.
