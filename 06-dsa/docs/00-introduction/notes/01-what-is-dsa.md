# 1. DSA là gì

## Mục lục

1. [Cấu trúc dữ liệu và giải thuật](#11-cấu-trúc-dữ-liệu-và-giải-thuật)
2. [Một thí nghiệm nhỏ](#12-một-thí-nghiệm-nhỏ)
3. [Vì sao lập trình viên backend cần DSA](#13-vì-sao-lập-trình-viên-backend-cần-dsa)
4. [Lộ trình của module](#14-lộ-trình-của-module)
5. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## 1.1 Cấu trúc dữ liệu và giải thuật

| Khái niệm | Là gì | Ví dụ |
|---|---|---|
| Cấu trúc dữ liệu | Cách **tổ chức** dữ liệu trong bộ nhớ để thao tác hiệu quả | Mảng, danh sách liên kết, bảng băm, cây, đồ thị |
| Giải thuật | Một dãy bước **giải** một bài toán | Tìm kiếm nhị phân, sắp xếp trộn, BFS |

Hai thứ đi cùng nhau: chọn cấu trúc dữ liệu tốt làm giải thuật đơn giản và nhanh. Mỗi cấu trúc mạnh ở vài thao tác và yếu ở thao tác khác:

| Cấu trúc | Truy cập theo vị trí | Tìm theo giá trị | Thêm vào đầu |
|---|---|---|---|
| Mảng, `ArrayList` | Rất nhanh | Chậm, phải duyệt | Chậm, phải dời |
| Bảng băm, `HashSet` | Không có | Rất nhanh | Không có thứ tự |
| Danh sách liên kết | Chậm | Chậm | Rất nhanh |

---

## 1.2 Một thí nghiệm nhỏ

Có 100 000 số. Kiểm tra 10 000 số có nằm trong đó không, lần lượt bằng `ArrayList` và `HashSet`.

```java
List<Integer> list = new ArrayList<>();
Set<Integer> set = new HashSet<>();
for (int i = 0; i < n; i++) { list.add(i); set.add(i); }

for (int q = 0; q < queries; q++) if (list.contains(n - 1 - q)) found++;
for (int q = 0; q < queries; q++) if (set.contains(n - 1 - q)) found2++;
```

Kết quả thật:

```text
ArrayList.contains: found=10000 time=7355 ms
HashSet.contains:   found=10000 time=1 ms
```

Cùng kết quả, chênh nhau **hàng nghìn lần**:

- `ArrayList.contains` so sánh từng phần tử từ đầu. Số cần tìm nằm gần cuối nên mỗi lần gần 100 000 phép so sánh.
- `HashSet.contains` tính mã băm rồi nhảy thẳng tới ô chứa phần tử, gần như không phụ thuộc số phần tử.

Không cần máy mạnh hơn, chỉ cần chọn đúng cấu trúc.

---

## 1.3 Vì sao lập trình viên backend cần DSA

| Tình huống | Kiến thức liên quan |
|---|---|
| Kiểm tra email đã tồn tại trong danh sách lớn | Bảng băm, phần 04 |
| Gộp đơn hàng theo khách hàng | `HashMap`, nhóm dữ liệu |
| Phân trang, sắp xếp kết quả | Sắp xếp, phần 06 |
| Index của database | B-tree, họ hàng của cây tìm kiếm, phần 07 |
| Hàng đợi xử lý công việc, giới hạn tốc độ | Queue, phần 03 |
| Gợi ý bạn bè, tìm đường, phụ thuộc giữa các module | Đồ thị, phần 08 |
| Cache, LRU | Bảng băm kết hợp danh sách liên kết |
| Phỏng vấn kỹ thuật | Gần như mọi công ty đều hỏi |

Code chạy đúng với 100 bản ghi ở máy dev có thể treo với một triệu bản ghi ở production. Phân tích độ phức tạp giúp thấy trước điều đó.

---

## 1.4 Lộ trình của module

| Phần | Chủ đề |
|---|---|
| 00 | Nhập môn, Big-O, đo hiệu năng |
| 01 | Mảng và chuỗi: hai con trỏ, cửa sổ trượt, tổng tiền tố |
| 02 | Danh sách liên kết |
| 03 | Stack và queue |
| 04 | Bảng băm |
| 05 | Đệ quy và quay lui |
| 06 | Sắp xếp và tìm kiếm |
| 07 | Cây và heap |
| 08 | Đồ thị |
| 09 | Quy hoạch động |

Mỗi phần vừa tự cài đặt cấu trúc để hiểu bên trong, vừa chỉ ra class có sẵn trong Java nên dùng trong code thật.

---

## 1.5 Câu hỏi ôn tập

1. Cấu trúc dữ liệu và giải thuật khác nhau thế nào? Cho ví dụ mỗi loại.
2. Vì sao `HashSet.contains` nhanh hơn `ArrayList.contains` rất nhiều?
3. Kể một thao tác mà danh sách liên kết nhanh hơn mảng.
4. Kể ba tình huống backend cần kiến thức DSA.
5. Vì sao code chạy tốt ở máy dev vẫn có thể chậm ở production?
