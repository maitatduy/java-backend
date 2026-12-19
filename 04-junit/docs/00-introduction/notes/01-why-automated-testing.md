# 1. Vì sao cần kiểm thử tự động

## Mục lục

1. [Kiểm thử thủ công và tự động](#11-kiểm-thử-thủ-công-và-tự-động)
2. [Unit test là gì](#12-unit-test-là-gì)
3. [Kim tự tháp kiểm thử](#13-kim-tự-tháp-kiểm-thử)
4. [Lợi ích](#14-lợi-ích)
5. [Giới hạn](#15-giới-hạn)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Kiểm thử thủ công và tự động

Cách kiểm tra mà người mới hay làm:

```java
public static void main(String[] args) {
    Calculator calc = new Calculator();
    System.out.println(calc.add(2, 3));   // nhìn màn hình, thấy 5 là đúng
}
```

Vấn đề:

- Phải **nhìn bằng mắt** để biết đúng sai.
- Mỗi lần sửa code phải chạy lại và nhìn lại.
- Không ai làm lại với hàng trăm trường hợp sau mỗi lần sửa.

Kiểm thử tự động viết **kết quả mong đợi** vào code, để máy tự so sánh:

```java
@Test
void addTwoNumbers() {
    assertEquals(5, calc.add(2, 3));
}
```

Chạy hàng nghìn test chỉ trong vài giây, sau mỗi lần sửa, trên mọi máy và trên CI.

---

## 1.2 Unit test là gì

**Unit test** kiểm tra một đơn vị nhỏ, thường là một lớp hoặc một phương thức, **tách biệt** khỏi phần còn lại:

| Đặc điểm | Unit test tốt |
|---|---|
| Nhanh | Vài mili giây mỗi test |
| Độc lập | Không phụ thuộc thứ tự, không phụ thuộc test khác |
| Lặp lại được | Chạy bao nhiêu lần cũng cùng kết quả |
| Không dùng tài nguyên ngoài | Không cơ sở dữ liệu thật, không mạng, không file thật |
| Tự kiểm tra | Kết quả là qua hoặc hỏng, không cần người đọc |

Năm đặc điểm này thường gọi tắt là **FIRST**: Fast, Independent, Repeatable, Self-validating, Timely. Phần 07 bàn kỹ hơn.

---

## 1.3 Kim tự tháp kiểm thử

```text
            /\
           /  \      End-to-end: qua giao diện, ít, chậm, dễ vỡ
          /----\
         /      \    Integration: nhiều thành phần, cơ sở dữ liệu thật
        /--------\
       /          \  Unit: một lớp, nhiều, nhanh
      /------------\
```

| Tầng | Số lượng | Tốc độ | Khi hỏng, biết lỗi ở đâu |
|---|---|---|---|
| Unit | Nhiều nhất | Nhanh nhất | Rất rõ |
| Integration | Vừa | Chậm hơn | Khá rõ |
| End-to-end | Ít nhất | Chậm nhất | Khó tìm |

Module này tập trung vào **unit test** với JUnit và Mockito. JUnit cũng là nền để viết integration test ở các module sau.

---

## 1.4 Lợi ích

- **Phát hiện lỗi sớm**: lỗi tìm ra khi viết code rẻ hơn nhiều so với khi đã lên production.
- **Sửa code tự tin**: refactor xong chạy test, test vẫn qua thì hành vi không đổi.
- **Tài liệu sống**: test cho thấy cách dùng một lớp và kết quả mong đợi.
- **Thiết kế tốt hơn**: code khó test thường là code phụ thuộc chặt, nhiều trách nhiệm.
- **CI**: mọi pull request được kiểm tra tự động trước khi merge.

---

## 1.5 Giới hạn

- Test chỉ chứng minh code đúng với **những trường hợp đã viết**, không chứng minh không còn lỗi.
- Test viết sai cũng qua. Phần 06 cho thấy một test không có assertion nào vẫn đạt độ phủ 100%.
- Test tốn công viết và bảo trì. Test gắn chặt vào chi tiết cài đặt sẽ hỏng mỗi lần refactor.

Mục tiêu không phải là có thật nhiều test, mà là có test **bắt được lỗi thật** và **dễ bảo trì**.

---

## 1.6 Câu hỏi ôn tập

1. Kiểm tra bằng `System.out.println` có những vấn đề gì?
2. Unit test là gì? Năm đặc điểm FIRST là gì?
3. Vẽ kim tự tháp kiểm thử. Vì sao tầng unit nhiều nhất?
4. Kể bốn lợi ích của kiểm thử tự động.
5. Vì sao tất cả test đều qua chưa chắc code đã đúng?
