# 3. Đồ thị có hướng

## Mục lục

1. [Phụ thuộc là đồ thị có hướng](#31-phụ-thuộc-là-đồ-thị-có-hướng)
2. [Sắp xếp tô pô bằng thuật toán Kahn](#32-sắp-xếp-tô-pô-bằng-thuật-toán-kahn)
3. [Phát hiện chu trình bằng Kahn](#33-phát-hiện-chu-trình-bằng-kahn)
4. [Phát hiện chu trình bằng DFS ba màu](#34-phát-hiện-chu-trình-bằng-dfs-ba-màu)
5. [Ứng dụng](#35-ứng-dụng)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Phụ thuộc là đồ thị có hướng

Cạnh `a -> b` nghĩa là "phải học `a` trước `b`". Thứ tự học các module của repo này:

```text
java-core ──► maven ──► spring ──► spring-data
     │                    ▲            ▲
     ├──────► junit ──────┘            │
     └──────► jdbc ───► jpa ───────────┘
```

Câu hỏi: xếp các module thành một hàng sao cho mọi cạnh đều đi từ trái sang phải. Đó là **sắp xếp tô pô**. Chỉ làm được khi đồ thị **không có chu trình**.

---

## 3.2 Sắp xếp tô pô bằng thuật toán Kahn

**Bậc vào** của một đỉnh là số cạnh đi vào nó. Đỉnh bậc vào 0 không phụ thuộc ai, làm được ngay.

1. Đưa mọi đỉnh bậc vào 0 vào queue.
2. Lấy một đỉnh ra, thêm vào kết quả, giảm bậc vào các đỉnh nó trỏ tới.
3. Đỉnh nào bậc vào về 0 thì vào queue.

```java
while (!q.isEmpty()) {
    String u = q.poll(); order.add(u);
    for (String v : g.getOrDefault(u, List.of()))
        if (indeg.merge(v, -1, Integer::sum) == 0) q.offer(v);
}
```

Kết quả thật:

```text
learning order (Kahn): [java-core, maven, junit, jdbc, spring, jpa, spring-data]
```

`spring` chỉ xuất hiện sau khi cả `maven` và `junit` xong. `O(V + E)`. Một đồ thị có thể có nhiều thứ tự tô pô đúng.

---

## 3.3 Phát hiện chu trình bằng Kahn

Thêm cạnh `spring-data -> maven`, tạo vòng `maven -> spring -> spring-data -> maven`. Kết quả thật:

```text
with spring-data -> maven: cycle among [maven, spring, spring-data]
```

Các đỉnh trong chu trình chờ nhau mãi, bậc vào không bao giờ về 0. Nếu kết quả có ít đỉnh hơn đồ thị thì có chu trình, các đỉnh còn bậc vào dương là các đỉnh liên quan.

---

## 3.4 Phát hiện chu trình bằng DFS ba màu

DFS gán mỗi đỉnh một trong ba màu:

| Màu | Nghĩa |
|---|---|
| Trắng, 0 | Chưa thăm |
| Xám, 1 | Đang thăm, còn nằm trên đường đi hiện tại |
| Đen, 2 | Đã thăm xong mọi đỉnh sau nó |

Gặp cạnh trỏ tới đỉnh **xám** nghĩa là quay về một đỉnh trên đường đang đi: có chu trình. Giữ thêm một stack đường đi để in ra chu trình. Kết quả thật:

```text
DFS three colors hasCycle=true path [maven, spring, spring-data, maven], original hasCycle=false
```

Vì sao không dùng một tập `seen` như đồ thị vô hướng? Gặp đỉnh **đen** chỉ là hai đường cùng tới một đỉnh, như `java-core -> maven -> spring` và `java-core -> junit -> spring`, không phải chu trình.

---

## 3.5 Ứng dụng

| Ở đâu | Đỉnh | Kết quả cần |
|---|---|---|
| Maven, Gradle | Module, thư viện | Thứ tự build, báo lỗi phụ thuộc vòng |
| Spring | Bean | Thứ tự khởi tạo, báo lỗi phụ thuộc vòng |
| Migration cơ sở dữ liệu | Bảng có khóa ngoại | Thứ tự tạo bảng, thứ tự xóa ngược lại |
| Hệ thống chạy job | Job | Job nào chạy được khi job trước xong |
| Bảng tính | Ô có công thức | Thứ tự tính lại, phát hiện tham chiếu vòng |

Báo lỗi phụ thuộc vòng kèm **đường đi cụ thể** như DFS ba màu giúp người dùng sửa nhanh hơn nhiều so với chỉ báo "có vòng".

---

## 3.6 Câu hỏi ôn tập

1. Sắp xếp tô pô là gì? Khi nào làm được?
2. Bậc vào là gì? Mô tả ba bước của thuật toán Kahn.
3. Kahn phát hiện chu trình thế nào?
4. Ba màu trong DFS nghĩa là gì? Gặp đỉnh màu nào thì có chu trình?
5. Vì sao gặp đỉnh đen không phải chu trình?
6. Kể ba nơi trong backend cần sắp xếp tô pô.
