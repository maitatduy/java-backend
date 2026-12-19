# 3. Đặt tên và lồng nhau

## Mục lục

1. [Đặt tên phương thức test](#31-đặt-tên-phương-thức-test)
2. [@DisplayName](#32-displayname)
3. [@DisplayNameGeneration](#33-displaynamegeneration)
4. [@Nested](#34-nested)
5. [TestInfo](#35-testinfo)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Đặt tên phương thức test

Tên test nên nói **tình huống** và **kết quả mong đợi**, đọc tên là hiểu khi nó hỏng:

| Kém | Tốt |
|---|---|
| `test1()` | `addTwoPositiveNumbers()` |
| `testWithdraw()` | `withdrawMoreThanBalanceThrows()` |
| `checkUser()` | `userUnder18IsNotAdult()` |

Một mẫu hay dùng: `hanhDong_tinhHuong_ketQua`, ví dụ `withdraw_amountNegative_throwsException`.

---

## 3.2 @DisplayName

```java
@DisplayName("Vong doi test")
class LifeTest {
    @Test @DisplayName("Test thu nhat") void first() { ... }
}
```

Kết quả thật trong cây:

```text
| '-- Vong doi test [OK]
|   +-- Test thu nhat [OK]
```

Tên hiển thị có thể có dấu cách, dấu tiếng Việt, ký tự đặc biệt. IDE và báo cáo HTML dùng tên này.

---

## 3.3 @DisplayNameGeneration

Tự sinh tên từ tên phương thức, không phải viết `@DisplayName` cho từng test:

```java
@DisplayNameGeneration(DisplayNameGenerator.ReplaceUnderscores.class)
class Name_Test {
    @Test void tong_hai_so_duong_tra_ve_so_duong() {}
}
```

Kết quả thật:

```text
| +-- Name Test [OK]
| | '-- tong hai so duong tra ve so duong [OK]
```

Dấu `_` được thay bằng dấu cách, cả ở tên lớp lẫn tên phương thức.

---

## 3.4 @Nested

Lớp lồng gom các test theo **tình huống**, mỗi tình huống có `@BeforeEach` riêng:

```java
class LifeTest {
    @BeforeEach void beforeEach(TestInfo info) { ... }

    @Nested @DisplayName("Khi gio hang rong")
    class WhenEmpty {
        @BeforeEach void nestedBefore() { System.out.println("    nested BeforeEach"); }
        @Test void isEmpty() { System.out.println("      nested test"); }
    }
}
```

Kết quả thật:

```text
constructor #3
constructor #4
  BeforeEach isEmpty()
    nested BeforeEach
      nested test
  AfterEach

| '-- Vong doi test [OK]
|   '-- Khi gio hang rong [OK]
|     '-- isEmpty() [OK]
```

- Test lồng tạo **hai** instance: lớp ngoài rồi lớp trong.
- `@BeforeEach` của lớp ngoài chạy **trước** `@BeforeEach` của lớp trong.
- Lớp `@Nested` phải là lớp trong **không static**.

Quên `@Nested`, kết quả thật:

```text
WARNING: (1) [WARNING] Inner class 'OuterTest$NoAnnotation' looks like it was intended to be a test class
but will not be executed. It must be static or annotated with @Nested.
```

Test trong lớp đó **không chạy**, chỉ có một dòng cảnh báo dễ bị bỏ qua.

---

## 3.5 TestInfo

JUnit tự truyền `TestInfo` vào phương thức test hoặc vòng đời:

```java
@BeforeEach void beforeEach(TestInfo info) {
    System.out.println("BeforeEach " + info.getDisplayName());
}
```

Kết quả thật: `BeforeEach second()`, `BeforeEach Test thu nhat`. `TestInfo` cho biết tên hiển thị, tag, lớp, phương thức. Cơ chế truyền tham số này là `ParameterResolver`, phần 04.

---

## 3.6 Câu hỏi ôn tập

1. Tên test tốt cần nói những gì? Cho một ví dụ.
2. `@DisplayName` hiển thị ở đâu?
3. `ReplaceUnderscores` làm gì?
4. `@Nested` dùng để làm gì? Thứ tự `@BeforeEach` của lớp ngoài và lớp trong?
5. Quên `@Nested` trên lớp trong thì chuyện gì xảy ra?
6. `TestInfo` cung cấp những thông tin gì?
