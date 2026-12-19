# 4. Test lặp và test động

## Mục lục

1. [@RepeatedTest](#41-repeatedtest)
2. [@TestFactory và DynamicTest](#42-testfactory-và-dynamictest)
3. [So sánh ba cách](#43-so-sánh-ba-cách)
4. [Câu hỏi ôn tập](#44-câu-hỏi-ôn-tập)

---

## 4.1 @RepeatedTest

Chạy **cùng một** test nhiều lần:

```java
@RepeatedTest(value = 3, name = "lan {currentRepetition}/{totalRepetitions}")
void repeated(RepetitionInfo info) {
    System.out.println("repeat " + info.getCurrentRepetition());
}
```

Kết quả thật:

```text
repeat 1
repeat 2
repeat 3
|   +-- repeated(RepetitionInfo) [OK]
|   | +-- lan 1/3 [OK]
|   | +-- lan 2/3 [OK]
|   | '-- lan 3/3 [OK]
```

- Mỗi lần lặp có đủ vòng đời `@BeforeEach`, `@AfterEach`.
- `RepetitionInfo` cho biết đang ở lần thứ mấy.
- Dùng để kiểm tra code có yếu tố ngẫu nhiên, hoặc phát hiện test **hỏng ngẫu nhiên**. Phần 07 dùng `@RepeatedTest(20)` để tái hiện lỗi chạy song song.

---

## 4.2 @TestFactory và DynamicTest

Test thường được xác định lúc **biên dịch**. Test động được **tạo lúc chạy**:

```java
@TestFactory
Stream<DynamicTest> dynamic() {
    return Stream.of(3, 5, 8)
        .map(n -> DynamicTest.dynamicTest("so le " + n, () -> assertEquals(1, n % 2)));
}
```

Kết quả thật:

```text
|   '-- dynamic() [OK]
|     +-- so le 3 [OK]
|     +-- so le 5 [OK]
|     '-- so le 8 [X] expected: <1> but was: <0>
```

- Phương thức `@TestFactory` trả về `Stream`, `Collection` hoặc `Iterable` của `DynamicTest`.
- Mỗi `DynamicTest` gồm tên và một `Executable`.
- **Không** có `@BeforeEach`, `@AfterEach` riêng cho từng test động. Kết quả thật với ba test động và một test tham số hóa hai lần chạy:

```text
BeforeEach
  dynamic 1
  dynamic 2
  dynamic 3
BeforeEach
sel 1
BeforeEach
sel 2
```

`@BeforeEach` chỉ chạy một lần cho cả ba test động, nhưng chạy trước mỗi lần của test tham số hóa.

Dùng khi danh sách test phụ thuộc dữ liệu lúc chạy, ví dụ mỗi file trong một thư mục là một test.

---

## 4.3 So sánh ba cách

| | `@ParameterizedTest` | `@RepeatedTest` | `@TestFactory` |
|---|---|---|---|
| Dữ liệu | Khác nhau mỗi lần | Giống nhau | Tạo lúc chạy |
| Vòng đời mỗi lần | Có | Có | Không |
| Dùng nhiều nhất | Có | Ít | Ít |
| Ví dụ | Bảng đầu vào và kết quả | Code ngẫu nhiên, test không ổn định | Mỗi file dữ liệu một test |

Bắt đầu với `@ParameterizedTest`. Chỉ dùng test động khi thật sự không biết trước danh sách test.

---

## 4.4 Câu hỏi ôn tập

1. `@RepeatedTest` khác `@ParameterizedTest` thế nào?
2. `RepetitionInfo` cung cấp gì? Đặt tên lần lặp thế nào?
3. Khi nào dùng `@RepeatedTest`?
4. Test động khác test thường ở điểm nào?
5. Test động có `@BeforeEach` cho từng test không?
6. Chọn cách nào cho: bảng 20 cặp đầu vào và kết quả, mỗi file JSON trong thư mục, hàm sinh số ngẫu nhiên?
