# 2. Kim tự tháp test và test double

## Mục lục

1. [Kim tự tháp test](#21-kim-tự-tháp-test)
2. [Unit test là gì](#22-unit-test-là-gì)
3. [Fake hay mock](#23-fake-hay-mock)
4. [Test giòn khi refactor](#24-test-giòn-khi-refactor)
5. [Chọn test double](#25-chọn-test-double)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Kim tự tháp test

```text
            /\
           /E2E\          ít, chậm, đắt, gần người dùng nhất
          /------\
         /Integr- \       vừa phải: cơ sở dữ liệu, HTTP, Spring context
        /  ation   \
       /------------\
      /  Unit test   \    nhiều, nhanh, rẻ, chạy mỗi lần lưu file
     /________________\
```

| Tầng | Kiểm tra | Tốc độ | Khi hỏng |
|---|---|---|---|
| Unit | Một lớp hoặc vài lớp, không I/O | Mili giây | Biết ngay chỗ sai |
| Integration | Code với cơ sở dữ liệu, HTTP, framework thật | Giây | Biết khu vực sai |
| End-to-end | Cả hệ thống qua giao diện hoặc API | Phút | Chỉ biết có gì đó sai |

Bộ test lộn ngược, nhiều end-to-end và ít unit, thì chậm, hay hỏng ngẫu nhiên và khó tìm lỗi.

---

## 2.2 Unit test là gì

Có hai trường phái:

| | Cổ điển | Mockist |
|---|---|---|
| "Unit" là | Một hành vi, có thể đi qua nhiều lớp | Một lớp |
| Phụ thuộc | Dùng đối tượng thật, chỉ thay I/O bằng fake | Mock mọi phụ thuộc |
| Ưu điểm | Ít gắn cài đặt, refactor thoải mái | Cô lập tốt, biết ngay lớp nào sai |
| Nhược điểm | Một lỗi làm hỏng nhiều test | Test giòn khi refactor |

Thực tế hay dùng kết hợp: đối tượng thật cho logic, fake hoặc mock cho **ranh giới** như cơ sở dữ liệu, mạng, thời gian.

---

## 2.3 Fake hay mock

```java
interface ProductRepository {
    Optional<Product> findById(String id);
    List<Product> findAllById(List<String> ids);
}

class InMemoryProductRepository implements ProductRepository {
    private final Map<String, Product> data = new HashMap<>();
    void save(Product p) { data.put(p.id(), p); }
    public Optional<Product> findById(String id) { return Optional.ofNullable(data.get(id)); }
    public List<Product> findAllById(List<String> ids) {
        return ids.stream().map(data::get).filter(Objects::nonNull).toList();
    }
}
```

Hai test cho cùng `CartService.total`:

```java
@Test void totalWithMock() {
    when(repo.findById("a")).thenReturn(Optional.of(new Product("a", 100)));
    when(repo.findById("b")).thenReturn(Optional.of(new Product("b", 50)));
    assertEquals(150, new CartService(repo).total(List.of("a", "b")));
    verify(repo, times(2)).findById(anyString());
}

@Test void totalWithFake() {
    var repo = new InMemoryProductRepository();
    repo.save(new Product("a", 100)); repo.save(new Product("b", 50));
    assertEquals(150, new CartService(repo).total(List.of("a", "b")));
}
```

Với phiên bản đầu, gọi `findById` cho từng sản phẩm, cả hai test đều qua.

---

## 2.4 Test giòn khi refactor

Refactor để gọi cơ sở dữ liệu một lần thay vì nhiều lần. **Hành vi không đổi**, vẫn trả tổng tiền:

```java
int total(List<String> ids) {
    return repo.findAllById(ids).stream().mapToInt(Product::price).sum();
}
```

Kết quả thật:

```text
| +-- CartMockTest [OK]
| | '-- total() [X] expected: <150> but was: <0>
| '-- CartFakeTest [OK]
|   '-- total() [OK]
```

- Test dùng mock **hỏng** dù code đúng: mock chưa stub `findAllById` nên trả danh sách rỗng, tổng là 0.
- Test dùng fake **vẫn qua** vì fake cài đặt đầy đủ interface.

Test hỏng khi code vẫn đúng gọi là **test giòn**. Nó làm người ta sợ refactor, và dần dần bỏ qua test hỏng.

---

## 2.5 Chọn test double

| Tình huống | Nên dùng |
|---|---|
| Repository, cache, hàng đợi đơn giản | Fake trong bộ nhớ, dùng chung cho nhiều test |
| Cổng thanh toán, gửi email: chỉ cần biết đã được gọi | Mock với `verify` |
| Muốn giả lập lỗi hiếm: mạng đứt, timeout | Stub `thenThrow` |
| Thời gian | `Clock.fixed`, không cần mock |
| Logic thuần, value object | Đối tượng thật |

Fake tốn công viết một lần nhưng dùng lại được, và kiểm tra hành vi thay vì kiểm tra cách gọi.

---

## 2.6 Câu hỏi ôn tập

1. Vẽ kim tự tháp test. Vì sao tầng dưới cùng nhiều nhất?
2. So sánh unit, integration, end-to-end về tốc độ và khả năng chỉ ra chỗ sai.
3. Trường phái cổ điển và mockist khác nhau thế nào?
4. Fake khác mock thế nào?
5. Vì sao test dùng mock hỏng sau khi refactor `CartService`?
6. Test giòn là gì? Tác hại?
7. Chọn test double cho repository, cổng thanh toán, thời gian.
