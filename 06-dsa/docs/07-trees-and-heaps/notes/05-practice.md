# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.dsa.trees`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
├── hashing/
├── recursion/
├── sorting/
└── trees/
    ├── theory/
    │   ├── TreeDemo.java
    │   ├── HeapDemo.java
    │   ├── TopK.java
    │   └── Trie.java
    └── exercises/
        ├── Ex01MaxDepth.java
        ├── Ex02SymmetricTree.java
        ├── Ex03PathSum.java
        ├── Ex04KthSmallestInBst.java
        ├── Ex05SerializeTree.java
        ├── Ex06CategoryTree.java
        ├── Ex07MergeKSortedLists.java
        ├── Ex08MedianOfStream.java
        ├── Ex09Autocomplete.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `TreeDemo.java` | Ghi chú 1 và 2 | Bốn cách duyệt, duyệt không đệ quy, tìm, xóa, kiểm tra hợp lệ, tổ tiên chung, cây suy biến |
| `HeapDemo.java` | Ghi chú 3 và 4 | Heap tự cài, heap lớn nhất, sắp xếp vun đống, chiều cao `TreeMap`, API điều hướng |
| `TopK.java` | Ghi chú 4 | Heap kích thước `k` so với sắp xếp toàn bộ |
| `Trie.java` | Ghi chú 4 | Thêm từ, tìm theo tiền tố, đếm node |

`HeapDemo.java` đọc trường riêng của `TreeMap` nên cần `--add-opens`, xem mục 5.4.

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `NullPointerException` khi duyệt | Quên trường hợp `node == null` | Kiểm tra `null` đầu hàm |
| `StackOverflowError` trên cây lớn | Cây suy biến, đệ quy sâu | Cây cân bằng, hoặc duyệt bằng stack, queue |
| BST tự cài chậm dần | Dữ liệu đưa vào tăng dần | `TreeMap` |
| Kiểm tra BST báo đúng với cây sai | Chỉ so với con trực tiếp | Truyền khoảng `lo`, `hi` |
| Sai khi node chứa `Integer.MIN_VALUE` | Biên khoảng dùng `int` | Biên kiểu `long` hoặc `null` |
| Xóa node hai con làm hỏng cây | Không xóa node kế tiếp sau khi chép giá trị | Gọi xóa tiếp ở cây con phải |
| `floorKey` gây `NullPointerException` khi tự mở hộp | Không có khóa phù hợp, trả `null` | Kiểm tra `null` |
| Heap `k` phần tử lớn nhất cho kết quả sai | Dùng heap lớn nhất | Heap nhỏ nhất kích thước `k` |
| In `PriorityQueue` không thấy thứ tự | `toString` in mảng heap | `poll` lần lượt |
| Sửa trường của object đã nằm trong `PriorityQueue`, `TreeSet` | Cấu trúc không biết để sắp lại | Lấy ra, sửa, thêm lại |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java TreeDemo.java
java --add-opens java.base/java.util=ALL-UNNAMED HeapDemo.java
java TopK.java
java Trie.java
```

---

## 5.5 Bài tập

1. **Độ sâu lớn nhất**: viết bản đệ quy và bản duyệt theo tầng. Thử với cây suy biến 100 000 node.

2. **Cây đối xứng**: cây có là ảnh gương của chính nó không?

3. **Tổng đường đi**: có đường từ gốc tới lá có tổng bằng `target` không? In mọi đường như vậy bằng quay lui của phần 05.

4. **Phần tử nhỏ thứ k trong BST**: dùng duyệt giữa không đệ quy, dừng sớm khi đếm đủ `k`.

5. **Tuần tự hóa cây**: chuyển cây thành chuỗi và dựng lại, dùng duyệt trước với ký hiệu cho `null`.

6. **Cây danh mục**: từ danh sách `Category(id, parentId, name)` dựng cây trong `O(n)` bằng `HashMap` của phần 04, in thụt lề và tính số sản phẩm của mỗi danh mục gồm cả danh mục con bằng duyệt sau.

7. **Trộn k danh sách đã sắp xếp**: dùng `PriorityQueue` chứa node đầu của mỗi danh sách.

8. **Trung vị của luồng số**: hai heap, một heap lớn nhất cho nửa nhỏ, một heap nhỏ nhất cho nửa lớn. `addNum` `O(log n)`, `findMedian` `O(1)`.

9. **Gợi ý tự động**: mở rộng `Trie` để mỗi node lưu số lần tìm, trả 3 gợi ý phổ biến nhất cho một tiền tố.

10. **Tìm bug**: đoạn code sau kiểm tra BST và lấy 3 đơn hàng giá trị lớn nhất. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static class Node { int val; Node left, right; Node(int v) { val = v; } }

    static boolean isBst(Node n) {
        if (n.left != null && n.left.val > n.val) return false;
        if (n.right != null && n.right.val < n.val) return false;
        return isBst(n.left) && isBst(n.right);
    }

    static List<Integer> top3(List<Integer> amounts) {
        PriorityQueue<Integer> pq = new PriorityQueue<>(Comparator.reverseOrder());
        for (int a : amounts) { pq.offer(a); if (pq.size() > 3) pq.poll(); }
        return new ArrayList<>(pq);
    }

    public static void main(String[] args) {
        Node root = new Node(10); root.left = new Node(5); root.right = new Node(15); root.right.left = new Node(6);
        System.out.println(isBst(root));
        System.out.println(top3(List.of(40, 10, 90, 70, 20)));
        TreeMap<Integer, String> tiers = new TreeMap<>(Map.of(100, "silver", 500, "gold"));
        System.out.println(tiers.floorKey(50).toString());
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Thuật ngữ, bốn cách duyệt và công dụng, duyệt không đệ quy, tư duy hỏi hai cây con.
- Tính chất BST, tìm, thêm, xóa ba trường hợp, kiểm tra hợp lệ, cây suy biến.
- Cây tự cân bằng, chiều cao `TreeMap`, `floorKey`, `ceilingKey`, `subMap`, B-tree.
- Heap trên mảng, vun lên, vun xuống, `k` phần tử lớn nhất, sắp xếp vun đống, trie.
