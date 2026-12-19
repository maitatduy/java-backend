# 1. Assumption

## Mục lục

1. [Assumption là gì](#11-assumption-là-gì)
2. [assumeTrue](#12-assumetrue)
3. [assumingThat](#13-assumingthat)
4. [Assumption và assertion](#14-assumption-và-assertion)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Assumption là gì

Assumption là **điều kiện tiên quyết** để test có ý nghĩa. Không thỏa thì test **dừng lại**, không bị tính là hỏng.

Ví dụ: test cần chạy trên CI, cần một biến môi trường, cần một dịch vụ đang chạy.

```java
import static org.junit.jupiter.api.Assumptions.*;
```

---

## 1.2 assumeTrue

```java
@Test void onlyOnCi() {
    assumeTrue("true".equals(System.getenv("CI")), "chi chay tren CI");
    fail("khong toi day");
}
```

Kết quả thật trên máy không có biến `CI`:

```text
|   +-- onlyOnCi() [A] Assumption failed: chi chay tren CI
[         1 tests aborted         ]
```

- Trạng thái `[A]`, **aborted**: test đã bắt đầu chạy rồi dừng.
- Dòng `fail(...)` không bao giờ chạy tới.
- Có thêm `assumeFalse`.

---

## 1.3 assumingThat

Chỉ một **phần** của test phụ thuộc điều kiện:

```java
@Test void partial() {
    assumingThat(false, () -> fail("bi bo qua"));
    System.out.println("assumingThat: phan con lai van chay");
}
```

Kết quả thật:

```text
assumingThat: phan con lai van chay
|   +-- partial() [OK]
```

Điều kiện sai thì bỏ qua lambda, phần còn lại vẫn chạy và test vẫn được tính là qua.

---

## 1.4 Assumption và assertion

| | Assumption | Assertion |
|---|---|---|
| Không thỏa thì | Test aborted, không hỏng | Test hỏng |
| Nghĩa | Môi trường chưa đủ để test | Code sai |
| Ví dụ | Không có cơ sở dữ liệu, không chạy trên CI | Tổng tiền sai |

Cẩn thận: dùng assumption quá tay thì test **âm thầm không chạy** và không ai biết. Nếu test bắt buộc phải chạy trên CI, để nó hỏng thay vì aborted.

---

## 1.5 Câu hỏi ôn tập

1. Assumption khác assertion thế nào?
2. Test có assumption sai hiển thị trạng thái gì?
3. Dòng code sau `assumeTrue` sai có chạy không?
4. `assumingThat` khác `assumeTrue` thế nào?
5. Rủi ro khi dùng assumption quá nhiều?
