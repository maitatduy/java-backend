# 3. Giao dịch trong test

## Mục lục

1. [Mỗi test là một giao dịch](#31-mỗi-test-là-một-giao-dịch)
2. [Test che lỗi rollback](#32-test-che-lỗi-rollback)
3. [Test che lỗi gọi trong cùng lớp](#33-test-che-lỗi-gọi-trong-cùng-lớp)
4. [Vì sao bị che](#34-vì-sao-bị-che)
5. [Tắt giao dịch của test](#35-tắt-giao-dịch-của-test)
6. [Nên làm gì](#36-nên-làm-gì)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Mỗi test là một giao dịch

Kết quả thật với `@JdbcTest`:

```text
giao dịch có đang chạy trong test     : true
khách hàng đầu test 1                 : 2
sau khi thêm 1 dòng trong test 1      : 3
khách hàng ở test 2                   : 2
```

Spring mở giao dịch trước mỗi test và rollback sau đó. Test không cần dọn dẹp, test này không ảnh hưởng test kia. Đây là lý do `@JdbcTest` tiện.

Áp dụng cho mọi test có `@Transactional`, kể cả khi bạn tự đặt lên một lớp `@SpringBootTest`. Với `@SpringBootTest` không có annotation đó, kết quả thật là không có giao dịch.

---

## 3.2 Test che lỗi rollback

Service `Writer.runtime` thêm hai khách hàng rồi ném `IllegalStateException`, phần 04 ghi chú 1 mục 1.2. Test muốn chứng minh không dòng nào được lưu:

```java
@JdbcTest
@Import(TxServices.Writer.class)
class WriterTest {
    @Test
    void runtimeException_rollsBack() {
        assertThatThrownBy(() -> w.runtime("hide1@x.com", "hide2@x.com"));
        assertThat(count("hide%")).isEqualTo(0);      // thất bại
    }
}
```

Kết quả thật:

```text
service ném              : boom
số dòng thấy trong test  : 2
```

Service **đã rollback đúng** khi chạy thật, nhưng test lại thấy 2 dòng và thất bại. Người viết test có thể kết luận sai rằng service có lỗi, hoặc tệ hơn, sửa assertion thành `isEqualTo(2)`.

---

## 3.3 Test che lỗi gọi trong cùng lớp

Ngược lại cũng xảy ra. `Writer.outerCallsThis` gọi `this.innerTx`, bẫy proxy của phần 04 ghi chú 3 mục 3.1: chạy thật thì **không có giao dịch**, hai dòng vẫn được lưu sau khi lỗi.

Kết quả thật:

| | Trong giao dịch test | Không có giao dịch test |
|---|---|---|
| Trạng thái bên trong `innerTx` | `active=true`, tên giao dịch là tên method test | `active=false` |
| Sau khi lỗi | Test rollback tất cả | 2 dòng còn lại |

Với giao dịch test, `innerTx` **trông như có giao dịch**, vì nó chạy bên trong giao dịch của test. Lỗi chỉ lộ ra trên môi trường thật.

---

## 3.4 Vì sao bị che

```text
giao dịch của test  ───────────────────────────────────────── rollback
   └── Writer.runtime  REQUIRED: tham gia, không tạo mới
          insert, insert, ném lỗi
          -> chỉ đánh dấu rollback-only, không rollback được
   └── đếm dòng: vẫn trong cùng giao dịch -> thấy 2
```

Mọi method `REQUIRED` được gọi từ test **tham gia** giao dịch của test. Không method nào thực sự commit hay rollback. Chỉ test mới kết thúc giao dịch, và test luôn rollback.

Hệ quả, theo tài liệu Spring và từ các thí nghiệm trên:

- Không test được rollback của service.
- Không phát hiện được method thiếu giao dịch.
- Lỗi xảy ra lúc commit, ví dụ ràng buộc kiểm tra trễ, không bao giờ xảy ra.
- `REQUIRES_NEW` vẫn commit thật, dữ liệu đó không bị rollback cùng test.

---

## 3.5 Tắt giao dịch của test

```java
@JdbcTest
@Transactional(propagation = Propagation.NOT_SUPPORTED)
@Import(TxServices.Writer.class)
class WriterRealTxTest { ... }
```

Kết quả thật với cùng hai thí nghiệm:

```text
runtime ném lỗi              : boom
số dòng sau đó               : 0
gọi trong cùng lớp, số dòng  : 2, đúng như khi chạy thật
```

Bây giờ test thấy đúng hành vi thật. Đổi lại, không có rollback tự động: test phải tự dọn bằng `@Sql` pha `AFTER_TEST_METHOD` hoặc `delete` trong `@AfterEach`, ghi chú 2 mục 2.3.

---

## 3.6 Nên làm gì

| Loại test | Giao dịch của test |
|---|---|
| Test repository: truy vấn, ánh xạ, phân trang | Bật, rollback tự động rất tiện |
| Test service có `@Transactional`: rollback, propagation | Tắt, tự dọn dữ liệu |
| Test chạy song song nhiều luồng | Tắt, luồng khác không thấy giao dịch của test |
| Test toàn ứng dụng qua HTTP | Không có sẵn, server chạy luồng khác |

Quy tắc ngắn: test **truy vấn** thì để rollback, test **giao dịch** thì tắt.

---

## 3.7 Câu hỏi ôn tập

1. `@JdbcTest` làm gì với giao dịch trước và sau mỗi test?
2. Vì sao test thấy 2 dòng sau khi service đã ném lỗi và lẽ ra rollback?
3. Giao dịch của test che lỗi gọi trong cùng lớp thế nào?
4. Kể bốn hệ quả của việc mọi method tham gia giao dịch của test.
5. Viết annotation tắt giao dịch của test. Mất gì khi tắt?
6. Loại test nào nên bật, loại nào nên tắt giao dịch của test?
