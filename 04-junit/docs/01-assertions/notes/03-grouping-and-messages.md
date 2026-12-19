# 3. Gom assertion và thông báo lỗi

## Mục lục

1. [Vấn đề của nhiều assertion liên tiếp](#31-vấn-đề-của-nhiều-assertion-liên-tiếp)
2. [assertAll](#32-assertall)
3. [Thông báo tùy chọn](#33-thông-báo-tùy-chọn)
4. [Thông báo dạng lambda](#34-thông-báo-dạng-lambda)
5. [fail](#35-fail)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Vấn đề của nhiều assertion liên tiếp

```java
@Test void noGroup() {
    User u = new User("An", 17);
    assertEquals("Binh", u.name());
    assertTrue(u.age() >= 18, "phai du 18 tuoi");
}
```

Kết quả thật:

```text
noGroup() [X] expected: <Binh> but was: <An>
```

Chỉ thấy lỗi **đầu tiên**. Sửa xong chạy lại mới thấy lỗi thứ hai.

---

## 3.2 assertAll

```java
@Test void groupedAll() {
    User u = new User("An", 17);
    assertAll("user",
        () -> assertEquals("Binh", u.name()),
        () -> assertTrue(u.age() >= 18, "phai du 18 tuoi"));
}
```

Kết quả thật:

```text
groupedAll() [X] user (2 failures)
    org.opentest4j.AssertionFailedError: expected: <Binh> but was: <An>
    org.opentest4j.AssertionFailedError: phai du 18 tuoi ==> expected: <true> but was: <false>
```

- Mọi lambda đều chạy, lỗi được gom vào `MultipleFailuresError`.
- Tham số đầu `"user"` là tiêu đề nhóm.
- Hợp khi kiểm tra nhiều thuộc tính của **cùng một kết quả**.

---

## 3.3 Thông báo tùy chọn

Mọi assertion nhận thêm một tham số cuối là thông báo:

```java
assertEquals(6, calc.add(2, 3), "2 + 3 phai bang 6");
```

```text
2 + 3 phai bang 6 ==> expected: <6> but was: <5>
```

Thông báo nên nói **ý nghĩa nghiệp vụ**, không lặp lại điều thông báo mặc định đã nói. `"phai du 18 tuoi"` có ích. `"age phai bang 18"` thì thừa.

---

## 3.4 Thông báo dạng lambda

```java
@Test void eagerMessage() { assertTrue(true, build()); }
@Test void lazyMessage()  { assertTrue(true, () -> { System.out.println("tao message"); return "m"; }); }

String build() { System.out.println("tao message eager"); return "m"; }
```

Cả hai test đều qua. Kết quả thật trên màn hình chỉ có:

```text
tao message eager
```

- Thông báo kiểu `String` được tạo **trước** khi gọi assertion, kể cả khi test qua.
- Thông báo kiểu `Supplier<String>` chỉ được tạo khi assertion **hỏng**.

Dùng lambda khi thông báo tốn công tạo, ví dụ ghép chuỗi lớn, gọi `toString` của đối tượng lớn.

---

## 3.5 fail

```java
@Test void failNow() { fail("chua viet xong"); }
```

Kết quả thật:

```text
failNow() [X] chua viet xong
```

Dùng khi một nhánh code **không được phép** chạy tới, ví dụ trong callback. Với ngoại lệ, dùng `assertThrows` thay cho try catch kèm `fail`.

---

## 3.6 Câu hỏi ôn tập

1. Nhiều assertion liên tiếp có nhược điểm gì khi có nhiều lỗi?
2. `assertAll` chạy thế nào? Báo lỗi ra sao?
3. Thông báo tùy chọn nằm ở tham số nào? Viết thông báo thế nào cho có ích?
4. Thông báo `String` và `Supplier<String>` khác nhau thế nào? Chứng minh bằng ví dụ.
5. Khi nào dùng `fail`?
