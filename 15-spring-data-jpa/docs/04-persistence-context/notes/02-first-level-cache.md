# 2. Bộ đệm cấp một

## Mục lục

1. [Một dòng, một đối tượng](#21-một-dòng-một-đối-tượng)
2. [Truy vấn JPQL vẫn chạy SQL](#22-truy-vấn-jpql-vẫn-chạy-sql)
3. [Bộ đệm làm dữ liệu cũ](#23-bộ-đệm-làm-dữ-liệu-cũ)
4. [Bộ nhớ khi đọc nhiều](#24-bộ-nhớ-khi-đọc-nhiều)
5. [Không phải bộ đệm dùng chung](#25-không-phải-bộ-đệm-dùng-chung)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Một dòng, một đối tượng

Trong một giao dịch, gọi `findById(1L)` hai lần. Kết quả thật:

```text
same=true contains=true
select ... from products p1_0 where p1_0.id=?       chỉ một lần
```

Lần thứ hai không có câu SQL, và trả về **đúng đối tượng** của lần đầu. Persistence context giữ một bảng tra từ `(lớp, id)` tới đối tượng. `findById` tra bảng này trước khi hỏi CSDL.

Đây gọi là bộ đệm cấp một. Nó đảm bảo trong một giao dịch, một dòng chỉ có **một** đối tượng Java, nên mọi chỗ trong code nhìn thấy cùng một trạng thái.

---

## 2.2 Truy vấn JPQL vẫn chạy SQL

Đọc sản phẩm 1 bằng `findById`, rồi đọc lại bằng một `@Query` theo tên. Kết quả thật:

```text
select ... where p1_0.id=?
select ... where p1_0.name=?
same=true
```

Câu SQL thứ hai **vẫn chạy**: bộ đệm cấp một chỉ tra theo `id`, nó không biết điều kiện `name = ?` khớp với dòng nào nếu không hỏi CSDL. Nhưng khi kết quả về, Hibernate thấy dòng có `id = 1` đã có đối tượng trong context, nên trả đối tượng **cũ** và bỏ dữ liệu vừa đọc.

---

## 2.3 Bộ đệm làm dữ liệu cũ

Điều ở mục 2.2 giải thích thí nghiệm của phần 02 ghi chú 4: sau `update` hàng loạt, `findById` vẫn trả giá cũ, cùng đối tượng. Câu `update` thay đổi CSDL, nhưng đối tượng trong context không biết.

Các trường hợp tương tự:

- Một luồng khác, một ứng dụng khác sửa dòng đó trong lúc giao dịch của bạn đang chạy.
- `JdbcClient` sửa dòng đó trong cùng giao dịch.

Cách xử lý: `entityManager.refresh(entity)` đọc lại một đối tượng, hoặc `clear()` xóa toàn bộ context. Phần lớn trường hợp, giao dịch ngắn là đủ để không gặp vấn đề.

---

## 2.4 Bộ nhớ khi đọc nhiều

Mọi entity đọc trong giao dịch đều nằm trong context cho tới khi giao dịch kết thúc. Theo tài liệu Hibernate, mỗi entity còn kèm một **bản chụp** trạng thái ban đầu để so sánh ở ghi chú 3.

Một tác vụ đọc 500 000 sản phẩm trong một giao dịch giữ 500 000 đối tượng cộng 500 000 bản chụp trong bộ nhớ. Hướng xử lý:

- Projection, phần 02: không được theo dõi.
- Xử lý theo lô, sau mỗi lô gọi `flush()` rồi `clear()`, phần 05.
- `Stream` kết hợp `detach` từng đối tượng.

---

## 2.5 Không phải bộ đệm dùng chung

| | Bộ đệm cấp một | Bộ đệm cấp hai |
|---|---|---|
| Phạm vi | Một persistence context, một giao dịch | Cả ứng dụng, mọi giao dịch |
| Bật | Luôn có, không tắt được | Phải cấu hình, theo tài liệu Hibernate cần thư viện như Ehcache |
| Mục đích | Một dòng một đối tượng | Giảm truy vấn cho dữ liệu ít đổi |

Kết quả thật trong log khởi động của lab: `HHH000026: Second-level cache disabled`. Bộ đệm cấp hai nằm ngoài phạm vi module này.

---

## 2.6 Câu hỏi ôn tập

1. Gọi `findById` hai lần trong một giao dịch sinh mấy câu SQL? Hai đối tượng có bằng nhau theo `==` không?
2. Vì sao truy vấn theo tên vẫn chạy SQL dù đối tượng đã có trong context? Đối tượng trả về là đối tượng nào?
3. Giải thích vì sao `findById` trả giá cũ sau `update` hàng loạt.
4. Đọc 500 000 entity trong một giao dịch có vấn đề gì?
5. So sánh bộ đệm cấp một và cấp hai.
