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

Đặt code của phần này trong package `com.backend.dsa.sorting`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
├── hashing/
├── recursion/
└── sorting/
    ├── theory/
    │   ├── Sorts.java
    │   ├── JavaSortPerf.java
    │   ├── SortConsts.java
    │   └── Searching.java
    └── exercises/
        ├── Ex01SortColors.java
        ├── Ex02MergeIntervals.java
        ├── Ex03KthLargest.java
        ├── Ex04CountInversions.java
        ├── Ex05SearchRange.java
        ├── Ex06SearchRotated.java
        ├── Ex07MinEatingSpeed.java
        ├── Ex08SortProducts.java
        ├── Ex09MergeKSortedFiles.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `Sorts.java` | Ghi chú 1 và 2 | Năm thuật toán, đếm phép so sánh, dữ liệu gần sắp xếp, pivot tệ, sắp xếp đếm, so với `Arrays.sort` |
| `JavaSortPerf.java` | Ghi chú 3 | `int[]`, `Integer[]`, `parallelSort`, mảng đã sắp xếp |
| `SortConsts.java` | Ghi chú 3 | Đọc hằng số sắp xếp chèn trong JDK bằng reflection |
| `Searching.java` | Ghi chú 3 và 4 | Tìm kiếm nhị phân, tràn số, `Arrays.binarySearch`, cận dưới, tìm trên đáp án, tính ổn định, `Comparator` |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Sắp xếp tự viết chậm bất thường với dữ liệu đã sắp xếp | Sắp xếp nhanh chọn pivot đầu hoặc cuối | Pivot ngẫu nhiên, hoặc dùng `Arrays.sort` |
| `StackOverflowError` khi sắp xếp | Như trên, độ sâu đệ quy thành `n` | Như trên |
| Thứ tự sắp xếp sai với số âm lớn | Comparator `x - y` tràn số | `Integer.compare` |
| Các phần tử bằng nhau đổi thứ tự | Thuật toán không ổn định | `List.sort`, sắp xếp trộn |
| Sắp xếp `List<Integer>` lớn chậm | Đóng hộp | `int[]` |
| `Arrays.binarySearch` báo không thấy dù có | Mảng chưa sắp xếp | Sắp xếp trước, hoặc tìm tuyến tính |
| Tìm kiếm nhị phân lặp vô hạn | `lo = mid` với `mid` làm tròn xuống | `lo = mid + 1`, hoặc làm tròn lên khi gán `lo = mid` |
| `mid` âm | `(lo + hi) / 2` tràn số | `lo + (hi - lo) / 2` |
| Trả về vị trí bất kỳ thay vì đầu tiên | Có phần tử lặp | Cận dưới |
| `ClassCastException` khi sắp xếp | Object không cài `Comparable` | Truyền `Comparator` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java Sorts.java
java JavaSortPerf.java
java --add-opens java.base/java.util=ALL-UNNAMED SortConsts.java
java Searching.java
```

---

## 5.5 Bài tập

1. **Sắp xếp ba màu**: mảng chỉ gồm 0, 1, 2. Sắp xếp một lần duyệt, không dùng mảng phụ, bằng ba con trỏ.

2. **Gộp khoảng**: `[[1,3],[2,6],[8,10],[15,18]]` thành `[[1,6],[8,10],[15,18]]`. Sắp xếp theo điểm đầu trước. Ứng dụng: gộp lịch họp, khoảng thời gian bảo trì.

3. **Phần tử lớn thứ k**: ba cách: sắp xếp, `PriorityQueue` kích thước `k`, quickselect. So sánh độ phức tạp và đo thật.

4. **Đếm cặp nghịch thế**: số cặp `i < j` mà `a[i] > a[j]`, `O(n log n)` bằng cách đếm trong bước trộn.

5. **Khoảng của một giá trị**: trả về vị trí đầu và cuối của `target` trong mảng đã sắp xếp có lặp, `O(log n)`.

6. **Tìm trong mảng đã xoay**: `[4,5,6,7,0,1,2]` tìm 0 trả 4, `O(log n)`.

7. **Tốc độ ăn chuối nhỏ nhất**: tìm kiếm trên đáp án như bài chở hàng.

8. **Sắp xếp sản phẩm**: theo danh mục tăng dần, giá giảm dần, tên tăng dần, sản phẩm không có giá xếp cuối. Chỉ dùng một `Comparator`.

9. **Trộn k file đã sắp xếp**: mỗi file là một danh sách đã sắp xếp. Trộn tất cả bằng `PriorityQueue`, `O(N log k)`. Đây là cách sắp xếp dữ liệu lớn hơn bộ nhớ.

10. **Tìm bug**: đoạn code sau sắp xếp đơn hàng và tìm theo mã. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    record Order(long id, int amount) {}

    public static void main(String[] args) {
        List<Order> orders = new ArrayList<>(List.of(new Order(30, -2_000_000_000), new Order(10, 2_000_000_000), new Order(20, 5)));
        orders.sort((a, b) -> a.amount() - b.amount());

        long[] ids = orders.stream().mapToLong(Order::id).toArray();
        System.out.println(Arrays.binarySearch(ids, 20));

        int[] big = new int[100_000];
        for (int i = 0; i < big.length; i++) big[i] = i;
        quickSort(big, 0, big.length - 1);
    }

    static int find(int[] a, int target) {
        int lo = 0, hi = a.length;
        while (lo < hi) {
            int mid = (lo + hi) / 2;
            if (a[mid] < target) lo = mid; else hi = mid;
        }
        return lo;
    }

    static void quickSort(int[] a, int lo, int hi) {
        if (lo >= hi) return;
        int pivot = a[hi], i = lo;
        for (int j = lo; j < hi; j++) if (a[j] < pivot) { int t = a[i]; a[i] = a[j]; a[j] = t; i++; }
        int t = a[i]; a[i] = a[hi]; a[hi] = t;
        quickSort(a, lo, i - 1); quickSort(a, i + 1, hi);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Nổi bọt, chọn, chèn, số phép so sánh, dữ liệu gần sắp xếp, tính ổn định.
- Sắp xếp trộn, sắp xếp nhanh, pivot tệ, giới hạn `n log n`, sắp xếp đếm.
- Hai họ thuật toán của Java, `int[]` và `Integer[]`, `Comparator` nhiều tiêu chí, lỗi `x - y`.
- Tìm kiếm nhị phân, tràn số, `Arrays.binarySearch`, cận dưới, tìm kiếm trên đáp án.
