# 4. Tag, tắt và thứ tự

## Mục lục

1. [@Disabled](#41-disabled)
2. [@Tag](#42-tag)
3. [Chạy theo tag](#43-chạy-theo-tag)
4. [Thứ tự test](#44-thứ-tự-test)
5. [Quy tắc tìm lớp test](#45-quy-tắc-tìm-lớp-test)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 @Disabled

```java
@Test @Disabled("Dang sua bug #42") void skipped() {}
```

Kết quả thật:

```text
|   +-- skipped() [S] Dang sua bug #42
```

- Luôn ghi **lý do**, tốt nhất kèm mã lỗi.
- `@Disabled` đặt trên lớp thì tắt cả lớp.
- Test bị tắt lâu ngày là nợ kỹ thuật. Sửa hoặc xóa.

---

## 4.2 @Tag

```java
class TagTest {
    @Test @Tag("fast") void fast1() {}
    @Test @Tag("slow") void slow1() {}
    @Test @Tag("slow") @Tag("db") void slowDb() {}
}
```

Tag phân loại test để chọn chạy một phần: test nhanh chạy mỗi lần sửa, test chậm chạy trên CI. Một test có thể có nhiều tag. Tag đặt trên lớp áp dụng cho mọi test trong lớp.

---

## 4.3 Chạy theo tag

Console launcher, chọn tag `slow` nhưng bỏ tag `db`, kết quả thật:

```text
--include-tag slow --exclude-tag db

| '-- TagTest [OK]
|   '-- slow1() [OK]
[         1 tests successful      ]
```

Maven với `-Dgroups=slow`, kết quả thật: chỉ in `RAN slowOne`.

| Công cụ | Chọn | Bỏ |
|---|---|---|
| Maven | `-Dgroups=slow` | `-DexcludedGroups=db` |
| Gradle | `useJUnitPlatform { includeTags("slow") }` | `excludeTags("db")` |
| Console launcher | `--include-tag slow` | `--exclude-tag db` |

Tag còn nhận biểu thức như `slow & !db`, `fast | smoke`.

---

## 4.4 Thứ tự test

Thứ tự mặc định **cố định nhưng cố ý không rõ ràng**, như ví dụ ghi chú 1 chạy `second` trước `first`. Test tốt không phụ thuộc thứ tự.

Khi thật sự cần thứ tự, ví dụ test tích hợp đi qua nhiều bước:

```java
@TestMethodOrder(MethodOrderer.OrderAnnotation.class)
class OrderedTest {
    @Test @Order(2) void createOrder() { System.out.println("order 2"); }
    @Test @Order(1) void login()       { System.out.println("order 1"); }
    @Test @Order(3) void pay()         { System.out.println("order 3"); }
}
```

Kết quả thật:

```text
order 1
order 2
order 3
```

| `MethodOrderer` | Thứ tự |
|---|---|
| `OrderAnnotation` | Theo `@Order` |
| `MethodName` | Theo tên phương thức |
| `DisplayName` | Theo tên hiển thị |
| `Random` | Ngẫu nhiên, giúp phát hiện test phụ thuộc nhau |

Unit test cần `@Order` thường là dấu hiệu test dùng chung trạng thái.

---

## 4.5 Quy tắc tìm lớp test

Không phải lớp nào có `@Test` cũng được chạy. Thử với năm lớp `PriceCalculatorTest`, `PriceCalculatorTests`, `TestPrice`, `PriceCheck`, `PriceTestHelper`.

Kết quả thật với Maven Surefire 3.6.1:

```text
RAN PriceCalculatorTest
RAN PriceCalculatorTests
RAN TestPrice
```

`PriceCheck` và `PriceTestHelper` **không chạy**, không có cảnh báo nào. Mẫu mặc định của Surefire là `**/Test*.java`, `**/*Test.java`, `**/*Tests.java`, `**/*TestCase.java`.

Cùng lớp `PriceCheck` với Gradle, kết quả thật: `RAN PriceCheck`. Gradle chạy mọi lớp test đã biên dịch.

Console launcher với `--scan-classpath` cũng lọc theo tên: lớp `OuterTest$NotNested` không được tìm thấy.

Quy tắc an toàn: tên lớp test luôn kết thúc bằng `Test`.

---

## 4.6 Câu hỏi ôn tập

1. Vì sao `@Disabled` nên kèm lý do?
2. Tag dùng để làm gì? Một test có nhiều tag được không?
3. Chạy test tag `slow` nhưng không có tag `db` bằng Maven, Gradle, console launcher thế nào?
4. Thứ tự test mặc định có theo thứ tự viết không?
5. Khi nào dùng `@TestMethodOrder`? Unit test cần thứ tự nói lên điều gì?
6. Lớp `PriceCheck` có chạy với Maven không? Với Gradle thì sao?
