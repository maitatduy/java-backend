# 2. BFS và DFS

## Mục lục

1. [BFS: duyệt theo chiều rộng](#21-bfs-duyệt-theo-chiều-rộng)
2. [Khôi phục đường đi](#22-khôi-phục-đường-đi)
3. [DFS: duyệt theo chiều sâu](#23-dfs-duyệt-theo-chiều-sâu)
4. [DFS không đệ quy](#24-dfs-không-đệ-quy)
5. [Thành phần liên thông](#25-thành-phần-liên-thông)
6. [BFS trên lưới](#26-bfs-trên-lưới)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 BFS: duyệt theo chiều rộng

Giống duyệt cây theo tầng ở phần 07, thêm một điều: đồ thị có chu trình nên phải **đánh dấu** đỉnh đã thăm, nếu không sẽ lặp mãi.

```java
dist.put(start, 0); q.offer(start);
while (!q.isEmpty()) {
    String u = q.poll();
    for (String v : g.getOrDefault(u, List.of()))
        if (!dist.containsKey(v)) {               // chưa thăm
            dist.put(v, dist.get(u) + 1);
            parent.put(v, u);
            q.offer(v);
        }
}
```

Kết quả thật từ `an`:

```text
BFS from an, distance: {an=0, binh=1, chi=1, dung=2, em=3}
```

BFS thăm đỉnh theo thứ tự khoảng cách tăng dần, nên lần đầu gặp một đỉnh chính là đường **ít cạnh nhất** tới nó. `giang`, `hoa` không có trong kết quả vì không đi tới được. `O(V + E)`.

Đánh dấu ngay lúc **thêm vào queue**, không phải lúc lấy ra. Đánh dấu muộn thì một đỉnh có thể vào queue nhiều lần.

---

## 2.2 Khôi phục đường đi

Lưu `parent` của mỗi đỉnh, rồi đi ngược từ đích về nguồn:

```java
LinkedList<String> p = new LinkedList<>();
for (String c = end; c != null; c = parent.get(c)) p.addFirst(c);
```

Kết quả thật:

```text
shortest path an -> em: [an, binh, dung, em]
```

Ứng dụng: "bạn cách người này mấy bậc", gợi ý bạn của bạn là các đỉnh có khoảng cách 2.

---

## 2.3 DFS: duyệt theo chiều sâu

Đi sâu hết mức theo một nhánh, rồi quay lui, như quay lui ở phần 05 nhưng không hoàn tác đánh dấu:

```java
void dfs(Map<String, List<String>> g, String u, Set<String> seen, List<String> order) {
    seen.add(u); order.add(u);
    for (String v : g.getOrDefault(u, List.of()))
        if (!seen.contains(v)) dfs(g, v, seen, order);
}
```

Kết quả thật:

```text
DFS recursive from an: [an, binh, dung, chi, em], iterative: [an, binh, dung, chi, em]
```

DFS không cho đường ngắn nhất. Nó hợp với: kiểm tra có đường đi không, liệt kê thành phần liên thông, phát hiện chu trình, sắp xếp tô pô ở ghi chú 3.

---

## 2.4 DFS không đệ quy

Đồ thị dạng chuỗi dài làm đệ quy tràn stack, như phần 05. Kết quả thật:

```text
chain of 200000 nodes, recursive DFS: StackOverflowError
iterative DFS visited 200000 in 49 ms
```

Bản không đệ quy dùng `Deque` làm stack. Đẩy các đỉnh kề theo thứ tự ngược để thứ tự thăm giống bản đệ quy:

```java
st.push(s);
while (!st.isEmpty()) {
    String u = st.pop();
    if (!seen.add(u)) continue;            // đã thăm thì bỏ qua
    order.add(u);
    List<String> nb = g.getOrDefault(u, List.of());
    for (int i = nb.size() - 1; i >= 0; i--)
        if (!seen.contains(nb.get(i))) st.push(nb.get(i));
}
```

BFS và DFS không đệ quy gần như cùng code, chỉ khác queue với stack.

---

## 2.5 Thành phần liên thông

Duyệt mọi đỉnh. Gặp đỉnh chưa thăm thì chạy DFS từ nó: mọi đỉnh thăm được là một thành phần.

```java
for (String u : g.keySet())
    if (!seen.contains(u)) { List<String> c = new ArrayList<>(); dfs(g, u, seen, c); comps.add(c); }
```

Kết quả thật:

```text
connected components: [[an, binh, dung, chi, em], [giang, hoa]]
```

Ứng dụng: phát hiện các nhóm tài khoản liên quan, cụm máy chủ mất kết nối, đếm số đảo trên bản đồ. Ghi chú 4 có cách khác là union-find.

---

## 2.6 BFS trên lưới

Lưới là đồ thị ngầm: mỗi ô là đỉnh, nối với tối đa bốn ô kề. Không cần dựng danh sách kề, dùng mảng hướng đi:

```text
S . # . . . . .
. # # . # # # .
. . . . # . . .
# . # . . . # E
```

```java
int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
for (int[] dd : dirs) {
    int r = c[0] + dd[0], cc = c[1] + dd[1];
    if (r >= 0 && r < R && cc >= 0 && cc < C && grid[r][cc] != '#' && d[r][cc] < 0) { ... }
}
```

Kết quả thật:

```text
grid BFS S -> E steps: 12
```

Mảng `d` khởi tạo `-1` vừa là khoảng cách vừa là dấu đã thăm.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao duyệt đồ thị phải đánh dấu đỉnh đã thăm còn duyệt cây thì không?
2. Vì sao BFS cho đường ít cạnh nhất? Nên đánh dấu lúc thêm vào queue hay lúc lấy ra?
3. Khôi phục đường đi từ BFS thế nào?
4. DFS hợp với bài nào? Có cho đường ngắn nhất không?
5. Vì sao cần DFS không đệ quy? Nó khác BFS ở điểm nào?
6. Đếm thành phần liên thông thế nào?
7. Lưới được coi là đồ thị thế nào?
