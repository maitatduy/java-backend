# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng dự án](#52-nội-dung-từng-dự-án)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
04-junit/practice/
├── 00-introduction/
└── 01-assertions/
    ├── theory/
    │   ├── jupiter-assertions/      AssertTest: mỗi assertion một test qua, một test hỏng
    │   └── assertj-assertions/      AssertJTest: cùng tình huống viết bằng AssertJ
    └── exercises/
        ├── ex01-equals-and-records/
        ├── ex02-doubles/
        ├── ex03-arrays-and-lists/
        ├── ex04-exceptions/
        ├── ex05-assert-all/
        ├── ex06-lazy-message/
        ├── ex07-timeouts/
        ├── ex08-assertj-collections/
        ├── ex09-soft-and-recursive/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng dự án

| Dự án | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `jupiter-assertions` | Ghi chú 1 đến 3 | Số thực, mảng, `assertSame`, `assertThrows`, `assertAll`, thông báo lambda |
| `assertj-assertions` | Ghi chú 4 | Chuỗi, collection, `extracting`, ngoại lệ, soft assertion, so sánh đệ quy |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `expected: <0.3> but was: <0.30000000000000004>` | So số thực không có độ lệch | `assertEquals(0.3, x, 1e-9)` hoặc `isCloseTo` |
| `expected: [I@5f4d427e<[1, 2]> but was: [I@10c8f62<[1, 2]>` | `assertEquals` với mảng | `assertArrayEquals` |
| Hai đối tượng cùng dữ liệu không bằng nhau | Lớp không ghi đè `equals` | Record, ghi đè `equals`, hoặc `usingRecursiveComparison` |
| Test ngoại lệ luôn qua | Try catch rỗng | `assertThrows` |
| `Unexpected exception type thrown` | `assertThrowsExactly` gặp lớp con | Đổi loại mong đợi hoặc dùng `assertThrows` |
| Chỉ thấy lỗi đầu tiên | Nhiều assertion liên tiếp | `assertAll` hoặc `SoftAssertions` |
| Test AssertJ luôn qua | `assertThat(x)` không gọi kiểm tra, hoặc quên `softly.assertAll()` | Gọi kiểm tra cụ thể |
| Mô tả `as` không hiện | Đặt `as` sau kiểm tra | Đặt `as` ngay sau `assertThat` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
mvn test -Dtest=AssertTest
mvn test -Dtest='AssertJTest#soft*'
java -jar junit-platform-console-standalone-6.1.3.jar execute -cp out --select-class AssertTest
```

---

## 5.5 Bài tập

1. **Equals và record**: viết lớp `Money` bình thường và record `MoneyRecord`. Chứng minh `assertEquals` hỏng với lớp thường, qua với record. Sửa lớp thường bằng `equals` và `hashCode`.

2. **Số thực**: viết `average(int...)`. Test với `1, 2` cho `1.5`, và với `0.1 + 0.2` để thấy cần độ lệch.

3. **Mảng và danh sách**: viết `sortDesc(int[])` và `top3(List<Integer>)`. Chứng minh `assertEquals` hỏng với mảng, sửa bằng `assertArrayEquals`.

4. **Ngoại lệ**: viết `withdraw(amount)` ném `IllegalArgumentException` khi số âm, `IllegalStateException` khi không đủ tiền. Test cả loại và thông báo.

5. **assertAll**: viết `parseUser("An,17,an@mail.com")` trả về record. Kiểm tra ba trường bằng `assertAll`, cố tình làm hỏng hai trường để thấy cả hai lỗi.

6. **Thông báo lambda**: chứng minh bằng `System.out.println` rằng thông báo `String` luôn được tạo, còn `Supplier` thì không.

7. **Thời gian**: viết một hàm chậm 300 ms. So sánh thông báo và thời gian chạy của `assertTimeout` và `assertTimeoutPreemptively`.

8. **AssertJ collection**: với danh sách sản phẩm, kiểm tra tên bằng `extracting`, lọc sản phẩm giá trên 10 bằng `filteredOn`, phân biệt `containsOnly` và `containsExactly`.

9. **Soft và đệ quy**: viết lại bài 5 bằng `SoftAssertions`. So sánh hai đối tượng lớp thường bằng `usingRecursiveComparison`, bỏ qua trường `id`.

10. **Tìm bug**: lớp test sau có năm vấn đề, hãy tìm và sửa:

```java
class WalletTest {
    Wallet wallet = new Wallet(100.0);

    @Test void withdraw() {
        wallet.withdraw(30.1);
        assertEquals(wallet.balance(), 69.9);
    }

    @Test void tooMuch() {
        assertThrows(Exception.class, () -> wallet.withdraw(1000));
    }

    @Test void history() {
        assertEquals(new double[]{30.1}, wallet.history());
    }

    @Test void owner() {
        assertThat(wallet.owner()).as("chu vi").isNotNull();
        assertThat(wallet.owner().length() > 0);
    }

    @Test void all() {
        SoftAssertions softly = new SoftAssertions();
        softly.assertThat(wallet.balance()).isPositive();
        softly.assertThat(wallet.currency()).isEqualTo("VND");
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Các assertion cơ bản, `equals` quyết định gì, số thực, mảng, `assertSame`.
- `assertThrows`, `assertThrowsExactly`, `assertDoesNotThrow`, hai loại timeout.
- `assertAll`, thông báo tùy chọn, thông báo lambda, `fail`.
- AssertJ: chuỗi, collection, ngoại lệ, soft assertion, `as`, so sánh đệ quy, bẫy quên gọi kiểm tra.
