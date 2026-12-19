# 1. Vòng đời test

## Mục lục

1. [Bốn annotation vòng đời](#11-bốn-annotation-vòng-đời)
2. [Thứ tự chạy thật](#12-thứ-tự-chạy-thật)
3. [Mỗi test một instance](#13-mỗi-test-một-instance)
4. [Khi nào dùng loại nào](#14-khi-nào-dùng-loại-nào)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Bốn annotation vòng đời

| Annotation | Chạy | Yêu cầu mặc định |
|---|---|---|
| `@BeforeAll` | Một lần, trước mọi test của lớp | `static` |
| `@BeforeEach` | Trước **mỗi** test | Không static |
| `@AfterEach` | Sau mỗi test, kể cả khi test hỏng | Không static |
| `@AfterAll` | Một lần, sau mọi test | `static` |

---

## 1.2 Thứ tự chạy thật

```java
class LifeTest {
    static int created = 0;
    int counter = 0;
    LifeTest() { created++; System.out.println("constructor #" + created); }

    @BeforeAll static void beforeAll() { System.out.println("BeforeAll"); }
    @AfterAll  static void afterAll()  { System.out.println("AfterAll, instances=" + created); }
    @BeforeEach void beforeEach(TestInfo info) { System.out.println("  BeforeEach " + info.getDisplayName()); }
    @AfterEach  void afterEach() { System.out.println("  AfterEach"); }

    @Test @DisplayName("Test thu nhat") void first() { counter++; System.out.println("    first counter=" + counter); }
    @Test void second() { counter++; System.out.println("    second counter=" + counter); }
    @Test @Disabled("Dang sua bug #42") void skipped() {}
}
```

Kết quả thật:

```text
BeforeAll
constructor #1
  BeforeEach second()
    second counter=1
  AfterEach
constructor #2
  BeforeEach Test thu nhat
    first counter=1
  AfterEach
AfterAll, instances=2
```

Nhận xét:

- `@BeforeAll` chạy **trước** khi có instance nào, nên phải `static`.
- Mỗi test chạy trên một **instance mới**: constructor chạy trước mỗi test.
- `second` chạy trước `first`. Thứ tự mặc định cố định nhưng **không theo thứ tự viết**. Ghi chú 4 bàn về thứ tự.
- Test `@Disabled` không tạo instance nào.

Kết quả đầy đủ có thêm lớp `@Nested`, xem ghi chú 3.

---

## 1.3 Mỗi test một instance

Cả `first` và `second` đều in `counter=1`. Trường `counter` không được chia sẻ, vì mỗi test có một đối tượng riêng.

Đây là chủ ý của JUnit: test **không phụ thuộc nhau**. Trạng thái do test trước để lại không làm hỏng test sau.

Hệ quả:

- Khởi tạo đối tượng được test ngay ở **khai báo trường** là đủ: `Calculator calc = new Calculator();`.
- Trường `static` thì **được** chia sẻ. Dùng `static` thay đổi được trong test là nguồn gây test phụ thuộc nhau, phần 07 có ví dụ thật.

---

## 1.4 Khi nào dùng loại nào

| Nhu cầu | Dùng |
|---|---|
| Tạo đối tượng mới, dữ liệu mẫu cho mỗi test | Khởi tạo ở trường, hoặc `@BeforeEach` |
| Xóa file tạm, reset trạng thái sau mỗi test | `@AfterEach` |
| Việc tốn kém làm một lần: khởi động server giả, nạp file lớn | `@BeforeAll` |
| Giải phóng tài nguyên của `@BeforeAll` | `@AfterAll` |

Không nên đưa phần **Arrange** riêng của từng test vào `@BeforeEach`. Người đọc phải cuộn lên mới hiểu test, và mọi test phải chịu dữ liệu không cần thiết.

---

## 1.5 Câu hỏi ôn tập

1. Bốn annotation vòng đời chạy khi nào?
2. Vì sao `@BeforeAll` mặc định phải static?
3. Vì sao `first` và `second` đều in `counter=1`?
4. Test `@Disabled` có tạo instance không?
5. Trường static trong lớp test có rủi ro gì?
6. Khi nào không nên dùng `@BeforeEach`?
