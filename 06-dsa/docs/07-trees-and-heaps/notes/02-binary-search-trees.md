# 2. Cây nhị phân tìm kiếm

## Mục lục

1. [Tính chất](#21-tính-chất)
2. [Tìm và thêm](#22-tìm-và-thêm)
3. [Xóa: ba trường hợp](#23-xóa-ba-trường-hợp)
4. [Kiểm tra cây hợp lệ](#24-kiểm-tra-cây-hợp-lệ)
5. [Tổ tiên chung gần nhất](#25-tổ-tiên-chung-gần-nhất)
6. [Cây suy biến](#26-cây-suy-biến)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Tính chất

Với **mọi** node: mọi giá trị ở cây con trái nhỏ hơn node, mọi giá trị ở cây con phải lớn hơn node. Cây ở ghi chú 1 là một cây nhị phân tìm kiếm, viết tắt BST.

Hệ quả: duyệt giữa cho dãy tăng dần, và mỗi bước tìm bỏ được một cây con, giống tìm kiếm nhị phân ở phần 06.

---

## 2.2 Tìm và thêm

```java
boolean contains(Node root, int v) {
    Node c = root;
    while (c != null) {
        if (v == c.val) return true;
        c = v < c.val ? c.left : c.right;
    }
    return false;
}
Node insert(Node root, int v) {
    if (root == null) return new Node(v);
    if (v < root.val) root.left = insert(root.left, v);
    else if (v > root.val) root.right = insert(root.right, v);
    return root;                              // giá trị trùng: bỏ qua
}
```

Kết quả thật với cây cao 3:

```text
contains 60 -> true steps=3, 65 -> false steps=3, height=3
```

Mỗi thao tác tốn `O(h)`, `h` là chiều cao. Cây cân đối thì `h` khoảng `log n`.

---

## 2.3 Xóa: ba trường hợp

| Node cần xóa | Cách làm |
|---|---|
| Lá | Bỏ đi |
| Một con | Cho con thế chỗ |
| Hai con | Lấy node **kế tiếp**: nhỏ nhất của cây con phải. Chép giá trị lên, rồi xóa node kế tiếp |

```java
if (root.left == null) return root.right;
if (root.right == null) return root.left;
Node s = root.right;
while (s.left != null) s = s.left;           // nhỏ nhất bên phải
root.val = s.val;
root.right = delete(root.right, s.val);
```

Kết quả thật khi xóa 20, rồi 30, rồi 50 khỏi cây ở ghi chú 1:

```text
after delete 20 (leaf), 30 (one child), 50 (two children): inorder [40, 60, 70, 80] levels [[60], [40, 70], [80]]
```

Xóa 50 ở gốc: node kế tiếp là 60, lên thay gốc. Duyệt giữa vẫn tăng dần, cây vẫn hợp lệ.

---

## 2.4 Kiểm tra cây hợp lệ

Lỗi kinh điển: chỉ so node với **hai con trực tiếp**.

```text
       10
      /  \
     5    15
         /  \
        6    20
```

Kết quả thật:

```text
tree 10,(5),(15:(6),(20)): badValid=true valid=false
```

Node 6 nhỏ hơn 15 nên hợp lệ với cha. Nhưng 6 nằm bên phải của 10 mà lại nhỏ hơn 10. Cách đúng: truyền **khoảng cho phép** xuống:

```java
boolean valid(Node n, long lo, long hi) {
    return n == null || (n.val > lo && n.val < hi
            && valid(n.left, lo, n.val) && valid(n.right, n.val, hi));
}
```

Dùng `long` cho hai biên để không lỗi khi node chứa `Integer.MIN_VALUE` hoặc `MAX_VALUE`. Cách khác: duyệt giữa và kiểm tra dãy tăng nghiêm ngặt.

---

## 2.5 Tổ tiên chung gần nhất

Trong BST, đi từ gốc xuống: cả hai giá trị nhỏ hơn node thì sang trái, cả hai lớn hơn thì sang phải, còn lại thì node hiện tại là điểm rẽ nhánh.

```java
while (c != null) {
    if (p < c.val && q < c.val) c = c.left;
    else if (p > c.val && q > c.val) c = c.right;
    else return c;
}
```

Kết quả thật:

```text
lca(20,40)=30 lca(20,60)=50 lca(60,80)=70
```

Ứng dụng: danh mục chung gần nhất của hai sản phẩm, thư mục chung của hai file.

---

## 2.6 Cây suy biến

Thêm 100 000 số theo thứ tự ngẫu nhiên và theo thứ tự tăng dần. Kết quả thật:

```text
n=100000 random inserts: height 40, log2(n)=17
n=100000 sorted inserts: height 100000
search missing: random tree steps 14, sorted tree steps 100000
recursive height on degenerate tree: StackOverflowError
```

- Thứ tự ngẫu nhiên: cây cao 40, gấp khoảng hai lần `log2 n` nhưng vẫn nhỏ.
- Thứ tự tăng dần: mọi node chỉ có con phải, cây thành **danh sách liên kết**, mọi thao tác `O(n)`. Hàm đệ quy trên cây này còn tràn stack.

Dữ liệu tăng dần rất hay gặp: `id` tự tăng, thời gian. Vì vậy BST tự cài không dùng được trong thực tế. Cần cây **tự cân bằng**, ghi chú 3.

---

## 2.7 Câu hỏi ôn tập

1. Phát biểu tính chất của cây nhị phân tìm kiếm.
2. Tìm và thêm tốn bao nhiêu? Phụ thuộc vào đại lượng nào?
3. Nêu ba trường hợp khi xóa. Với node hai con, lấy node nào thế chỗ?
4. Vì sao chỉ so với con trực tiếp là sai? Cho ví dụ.
5. Vì sao dùng `long` cho biên khi kiểm tra cây hợp lệ?
6. Tìm tổ tiên chung gần nhất trong BST thế nào?
7. Vì sao thêm dữ liệu tăng dần làm BST thành danh sách liên kết?
