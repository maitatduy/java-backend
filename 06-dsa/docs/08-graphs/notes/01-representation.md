# 1. Biểu diễn đồ thị

## Mục lục

1. [Đồ thị là gì](#11-đồ-thị-là-gì)
2. [Các loại đồ thị](#12-các-loại-đồ-thị)
3. [Danh sách kề](#13-danh-sách-kề)
4. [Ma trận kề và bộ nhớ đo thật](#14-ma-trận-kề-và-bộ-nhớ-đo-thật)
5. [Đồ thị trong backend](#15-đồ-thị-trong-backend)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Đồ thị là gì

Đồ thị gồm các **đỉnh** và các **cạnh** nối hai đỉnh. Cây ở phần 07 là đồ thị đặc biệt: liên thông, không chu trình, mỗi node có đúng một cha.

```text
an ─── binh
│        │
chi ─── dung ─── em          giang ─── hoa
```

Ví dụ trên là đồ thị bạn bè, dùng xuyên suốt ghi chú 1 và 2. Ký hiệu thường dùng: `V` là số đỉnh, `E` là số cạnh.

---

## 1.2 Các loại đồ thị

| Loại | Ý nghĩa | Ví dụ |
|---|---|---|
| Vô hướng | Cạnh đi được cả hai chiều | Bạn bè |
| Có hướng | Cạnh có chiều | Người theo dõi, phụ thuộc giữa module, link giữa trang web |
| Có trọng số | Cạnh mang con số | Đường đi có khoảng cách, chi phí, độ trễ mạng |
| Có chu trình hay không | Đi theo cạnh có quay về chỗ cũ được không | Phụ thuộc vòng tròn là lỗi |
| Liên thông hay không | Mọi đỉnh có tới được nhau không | Hai nhóm bạn tách biệt |

---

## 1.3 Danh sách kề

Mỗi đỉnh giữ danh sách các đỉnh kề. Với đỉnh là chuỗi, dùng `Map<String, List<String>>`:

```java
for (String[] e : edges) {
    g.computeIfAbsent(e[0], k -> new ArrayList<>()).add(e[1]);
    g.computeIfAbsent(e[1], k -> new ArrayList<>()).add(e[0]);   // vô hướng: thêm cả hai chiều
}
```

Kết quả thật:

```text
adjacency: {an=[binh, chi], binh=[an, dung], chi=[an, dung], dung=[binh, chi, em], em=[dung], giang=[hoa], hoa=[giang]}
```

Đỉnh đánh số `0..n-1` thì dùng `List<List<Integer>>` hoặc mảng, nhanh và gọn hơn `Map`.

---

## 1.4 Ma trận kề và bộ nhớ đo thật

Ma trận `n x n`, ô `[u][v]` cho biết có cạnh hay không. Đo bộ nhớ với 10 000 đỉnh và 50 000 cạnh ngẫu nhiên. Kết quả thật:

```text
n=10000 m=50000: adjacency list about 2 MB, matrix about 102 MB
```

| | Danh sách kề | Ma trận kề |
|---|---|---|
| Bộ nhớ | `O(V + E)` | `O(V^2)` |
| Có cạnh `u v` không | `O(bậc của u)` | `O(1)` |
| Duyệt mọi đỉnh kề của `u` | `O(bậc của u)` | `O(V)` |
| Hợp với | Đồ thị **thưa**, gần như mọi đồ thị thực tế | Đồ thị nhỏ và dày |

Mạng xã hội hàng triệu người, mỗi người vài trăm bạn: ma trận cần hàng nghìn tỉ ô, danh sách kề thì vừa đủ. Mặc định chọn danh sách kề.

---

## 1.5 Đồ thị trong backend

| Bài toán | Đỉnh | Cạnh |
|---|---|---|
| Gợi ý kết bạn, bạn của bạn | Người dùng | Quan hệ bạn bè |
| Thứ tự build, thứ tự migrate | Module, bảng | Phụ thuộc |
| Phát hiện bean phụ thuộc vòng của Spring | Bean | Tiêm phụ thuộc |
| Định tuyến giao hàng | Điểm giao | Đường đi có khoảng cách |
| Quyền thừa kế giữa các vai trò | Vai trò | Kế thừa |
| Web crawler | Trang | Link |

Lưu đồ thị lớn trong cơ sở dữ liệu quan hệ thường là một bảng cạnh `(from_id, to_id)`. Tải danh sách kề vào bộ nhớ bằng một truy vấn rồi chạy thuật toán, đừng truy vấn từng đỉnh trong vòng lặp.

---

## 1.6 Câu hỏi ôn tập

1. Đỉnh, cạnh, `V`, `E` là gì? Cây khác đồ thị tổng quát ở đâu?
2. Phân biệt đồ thị vô hướng, có hướng, có trọng số. Cho ví dụ mỗi loại.
3. Vì sao đồ thị vô hướng phải thêm cạnh cả hai chiều vào danh sách kề?
4. Theo đo thật, danh sách kề và ma trận kề tốn bao nhiêu bộ nhớ với 10 000 đỉnh?
5. Khi nào dùng ma trận kề?
6. Kể ba bài toán backend là bài toán đồ thị.
