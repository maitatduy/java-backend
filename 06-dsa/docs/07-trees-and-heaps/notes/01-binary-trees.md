# 1. Cây nhị phân

## Mục lục

1. [Thuật ngữ](#11-thuật-ngữ)
2. [Node trong Java](#12-node-trong-java)
3. [Ba cách duyệt theo chiều sâu](#13-ba-cách-duyệt-theo-chiều-sâu)
4. [Duyệt theo tầng](#14-duyệt-theo-tầng)
5. [Duyệt không đệ quy](#15-duyệt-không-đệ-quy)
6. [Chiều cao và tư duy đệ quy trên cây](#16-chiều-cao-và-tư-duy-đệ-quy-trên-cây)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Thuật ngữ

```text
            50          ◄─ gốc, tầng 1
          /    \
        30      70      ◄─ tầng 2
       /  \    /  \
     20   40  60   80   ◄─ lá, tầng 3
```

| Thuật ngữ | Nghĩa |
|---|---|
| Gốc | Node trên cùng, không có cha |
| Lá | Node không có con |
| Cây con | Một node cùng mọi node bên dưới nó |
| Chiều cao | Số node trên đường dài nhất từ gốc tới lá. Cây trên cao 3 |
| Cây nhị phân | Mỗi node có tối đa hai con: trái và phải |

Cây có mặt khắp nơi trong backend: cây thư mục, cây danh mục sản phẩm, DOM của HTML, JSON lồng nhau, index B-tree của cơ sở dữ liệu.

---

## 1.2 Node trong Java

```java
static class Node {
    int val;
    Node left, right;
    Node(int v) { val = v; }
}
```

Giống node của danh sách liên kết ở phần 02, nhưng có hai con trỏ. Danh sách liên kết chính là cây mà mọi node chỉ có con phải.

---

## 1.3 Ba cách duyệt theo chiều sâu

Khác nhau ở thời điểm xử lý node hiện tại so với hai cây con:

```java
void pre(Node n)  { if (n == null) return; visit(n); pre(n.left);  pre(n.right); }
void in(Node n)   { if (n == null) return; in(n.left);  visit(n); in(n.right); }
void post(Node n) { if (n == null) return; post(n.left); post(n.right); visit(n); }
```

Kết quả thật với cây ở mục 1.1:

```text
preorder  [50, 30, 20, 40, 70, 60, 80]
inorder   [20, 30, 40, 50, 60, 70, 80]
postorder [20, 40, 30, 60, 80, 70, 50]
```

| Cách duyệt | Thứ tự | Dùng khi |
|---|---|---|
| Trước | Node, trái, phải | Sao chép cây, in cây thư mục, tuần tự hóa |
| Giữa | Trái, node, phải | Cây tìm kiếm: ra dãy **tăng dần** |
| Sau | Trái, phải, node | Cần kết quả của con trước: tính dung lượng thư mục, xóa cây |

---

## 1.4 Duyệt theo tầng

Dùng queue của phần 03. Lấy kích thước queue đầu mỗi vòng để biết tầng hiện tại có bao nhiêu node:

```java
while (!q.isEmpty()) {
    int sz = q.size();
    List<Integer> level = new ArrayList<>();
    for (int i = 0; i < sz; i++) {
        Node n = q.poll(); level.add(n.val);
        if (n.left != null) q.offer(n.left);
        if (n.right != null) q.offer(n.right);
    }
    res.add(level);
}
```

Kết quả thật:

```text
levels    [[50], [30, 70], [20, 40, 60, 80]]
```

Đây là BFS trên cây, phần 08 mở rộng cho đồ thị. Dùng khi cần "gần gốc nhất", "theo từng tầng", ví dụ hiển thị cây danh mục theo cấp.

---

## 1.5 Duyệt không đệ quy

Đệ quy trên cây sâu sẽ tràn stack như phần 05. Duyệt giữa bằng stack tự quản lý:

```java
Deque<Node> st = new ArrayDeque<>();
Node c = root;
while (c != null || !st.isEmpty()) {
    while (c != null) { st.push(c); c = c.left; }   // đi hết về trái
    c = st.pop(); visit(c);
    c = c.right;
}
```

Kết quả thật:

```text
inorder iterative [20, 30, 40, 50, 60, 70, 80]
```

---

## 1.6 Chiều cao và tư duy đệ quy trên cây

Áp dụng ba câu hỏi ở phần 05: cây rỗng cao 0. Có chiều cao hai cây con thì chiều cao cây là `1 + max` của hai số đó.

```java
int height(Node n) { return n == null ? 0 : 1 + Math.max(height(n.left), height(n.right)); }
```

Hầu hết bài cây có dạng này: hỏi hai cây con, ghép kết quả ở node hiện tại. Đếm node, tổng giá trị, kiểm tra hai cây giống nhau, lật cây đều vậy. Độ phức tạp `O(n)` vì mỗi node thăm một lần, bộ nhớ stack `O(chiều cao)`.

---

## 1.7 Câu hỏi ôn tập

1. Định nghĩa gốc, lá, chiều cao. Cây ở mục 1.1 cao bao nhiêu?
2. Viết thứ tự duyệt trước, giữa, sau của cây ở mục 1.1 mà không nhìn kết quả.
3. Mỗi cách duyệt hợp với việc gì?
4. Duyệt theo tầng dùng cấu trúc nào? Làm sao biết một tầng kết thúc?
5. Vì sao cần biết duyệt không đệ quy?
6. Viết hàm đếm số lá của cây theo kiểu hỏi hai cây con.
