# 4. Đường đi ngắn nhất và hợp nhất tập

## Mục lục

1. [BFS sai khi có trọng số](#41-bfs-sai-khi-có-trọng-số)
2. [Thuật toán Dijkstra](#42-thuật-toán-dijkstra)
3. [Giới hạn của Dijkstra](#43-giới-hạn-của-dijkstra)
4. [Union-find](#44-union-find)
5. [Chọn thuật toán](#45-chọn-thuật-toán)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 BFS sai khi có trọng số

Bản đồ đường đi vô hướng, số trên cạnh là khoảng cách:

```text
        4
   A ─────── B
   │        /│
 1 │    2 /  │ 1
   │    /    │
   C ─────── D ─── E
        5       3
```

BFS tìm đường **ít cạnh** nhất, không phải đường **ngắn** nhất. Kết quả thật:

```text
BFS path ignoring weights: [A, B, D, E] cost 8
```

Đường `A, C, B, D, E` nhiều cạnh hơn nhưng tổng chỉ 7.

---

## 4.2 Thuật toán Dijkstra

Thay queue thường bằng hàng đợi ưu tiên theo khoảng cách. Luôn mở rộng đỉnh **gần nguồn nhất** chưa chốt:

```java
dist.put(src, 0); pq.offer(new Object[]{src, 0});
while (!pq.isEmpty()) {
    Object[] top = pq.poll(); String u = (String) top[0]; int d = (int) top[1];
    if (d > dist.get(u)) continue;                     // bản ghi cũ, đã có đường tốt hơn
    for (Edge e : g.getOrDefault(u, List.of())) {
        int nd = d + e.w();
        if (nd < dist.getOrDefault(e.to(), Integer.MAX_VALUE)) {
            dist.put(e.to(), nd); prev.put(e.to(), u);
            pq.offer(new Object[]{e.to(), nd});
        }
    }
}
```

Kết quả thật:

```text
  priority queue pops=7
Dijkstra from A: {A=0, B=3, C=1, D=4, E=7}
shortest A -> E: [A, C, B, D, E] (BFS by edge count would pick A-B-D-E or A-C-D-E, 3 edges)
```

- `B` lúc đầu được gán 4 qua cạnh trực tiếp, sau đó sửa thành 3 qua `C`. Bước sửa này gọi là **nới lỏng** cạnh.
- `PriorityQueue` của Java không có thao tác giảm khóa, nên thêm bản ghi mới và **bỏ qua bản ghi cũ** khi lấy ra. Có 5 đỉnh nhưng 7 lần lấy ra: 2 lần là bản ghi cũ.
- `O((V + E) log V)` với heap.

---

## 4.3 Giới hạn của Dijkstra

| Tình huống | Dùng |
|---|---|
| Không trọng số, hoặc mọi cạnh bằng nhau | BFS, `O(V + E)` |
| Trọng số không âm | Dijkstra |
| Có trọng số âm | Bellman-Ford, `O(V * E)` |
| Khoảng cách giữa mọi cặp đỉnh, đồ thị nhỏ | Floyd-Warshall, `O(V^3)` |

Dijkstra **sai** khi có cạnh âm: nó chốt một đỉnh khi lấy ra lần đầu, cạnh âm phía sau có thể làm đường tới đỉnh đó ngắn hơn mà không được xét lại. Trong backend trọng số thường là khoảng cách, thời gian, chi phí, đều không âm.

---

## 4.4 Union-find

Union-find quản lý các nhóm rời nhau với hai thao tác: `find` cho biết đại diện của nhóm, `union` gộp hai nhóm. Mỗi phần tử trỏ về cha, gốc là đại diện.

```java
int find(int x) {
    while (parent[x] != x) { parent[x] = parent[parent[x]]; x = parent[x]; }   // nén đường đi
    return x;
}
boolean union(int a, int b) {
    int ra = find(a), rb = find(b);
    if (ra == rb) return false;          // đã cùng nhóm
    parent[ra] = rb; return true;
}
```

Kết quả thật khi thêm lần lượt các cạnh:

```text
union-find: 0-1 merged; 1-2 merged; 3-4 merged; 2-0 already connected (cycle); 4-5 merged; groups=2
```

- `2-0` báo đã cùng nhóm: cạnh này tạo **chu trình** trong đồ thị vô hướng.
- Nén đường đi làm cây rất thấp, mỗi thao tác gần như `O(1)`.
- Hợp với dữ liệu **thêm cạnh dần dần**, hỏi "hai phần tử có liên thông không" nhiều lần. BFS, DFS phải chạy lại từ đầu mỗi lần.

Ứng dụng: gộp tài khoản trùng theo email hoặc số điện thoại, nhóm bản ghi trùng lặp, thuật toán Kruskal tìm cây khung nhỏ nhất.

---

## 4.5 Chọn thuật toán

| Câu hỏi | Thuật toán |
|---|---|
| Đường ít bước nhất, lưới, bạn của bạn | BFS |
| Có đường đi không, liệt kê thành phần | DFS hoặc BFS |
| Thứ tự phụ thuộc, có phụ thuộc vòng không | Kahn, DFS ba màu |
| Đường ngắn nhất có trọng số không âm | Dijkstra |
| Liên thông khi cạnh được thêm dần | Union-find |

---

## 4.6 Câu hỏi ôn tập

1. Vì sao BFS không cho đường ngắn nhất khi có trọng số? Cho ví dụ từ kết quả đo.
2. Dijkstra khác BFS ở cấu trúc dữ liệu nào?
3. Nới lỏng cạnh là gì?
4. Vì sao có 7 lần lấy ra khỏi hàng đợi dù chỉ có 5 đỉnh?
5. Vì sao Dijkstra sai khi có cạnh âm?
6. `find` và `union` làm gì? Nén đường đi giúp gì?
7. Khi nào dùng union-find thay vì BFS, DFS?
