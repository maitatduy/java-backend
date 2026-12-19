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

Đặt code của module trong package `com.backend.dsa`, mỗi phần một package con, chia thành `theory` và `exercises`:

```text
src/main/java/com/backend/dsa/
└── introduction/
    ├── theory/
    │   ├── LookupDemo.java
    │   ├── CountOps.java
    │   ├── Cases.java
    │   ├── Amortized.java
    │   ├── Warmup.java
    │   └── Doubling.java
    └── exercises/
        ├── Ex01ClassifyLoops.java
        ├── Ex02Simplify.java
        ├── Ex03CountSteps.java
        ├── Ex04HiddenQuadratic.java
        ├── Ex05BestWorst.java
        ├── Ex06RecursionCalls.java
        ├── Ex07SpaceComplexity.java
        ├── Ex08DynamicArray.java
        ├── Ex09DoublingExperiment.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `LookupDemo.java` | Ghi chú 1 | `ArrayList.contains` và `HashSet.contains` trên cùng dữ liệu |
| `CountOps.java` | Ghi chú 2 | Bảng số bước của năm bậc độ phức tạp |
| `Cases.java` | Ghi chú 3 | Tốt nhất, trung bình, xấu nhất của tìm tuần tự, số lần gọi Fibonacci |
| `Amortized.java` | Ghi chú 3 | Tổng số lần chép khi nhân đôi và khi cộng thêm hằng số |
| `Warmup.java` | Ghi chú 4 | Thời gian năm lượt của cùng một hàm |
| `Doubling.java` | Ghi chú 4 | Tỉ lệ thời gian khi `n` gấp đôi, có và không khởi động |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Code nhanh khi thử, treo với dữ liệu thật | Thuật toán `O(n^2)` trở lên | Phân tích Big-O trước, thử với `n` lớn |
| Nghĩ một vòng lặp là `O(n)` nhưng thực tế chậm | Method bên trong vòng lặp tự nó là `O(n)`: `contains`, `indexOf`, `remove(0)` | Đọc độ phức tạp của method được gọi |
| Nói `O(2n)`, `O(n + 5)` | Chưa rút gọn | Bỏ hằng số và số hạng nhỏ |
| Gộp hai đầu vào khác nhau thành một `n` | Nhầm `O(a * b)` thành `O(n^2)` | Đặt tên riêng cho mỗi kích thước |
| Thời gian đo gần 0 | JIT bỏ phép tính vì kết quả không được dùng | In ra hoặc cộng dồn kết quả |
| Tỉ lệ nhân đôi nhảy lung tung | Chưa khởi động, `n` quá nhỏ | Khởi động, tăng `n`, đo nhiều lần |
| `StackOverflowError` | Đệ quy quá sâu | Giảm độ sâu hoặc chuyển sang vòng lặp, phần 05 |
| `ArrayList` thêm chậm dù biết trước số phần tử | Phải chép nhiều lần khi tăng dung lượng | `new ArrayList<>(n)` |

---

## 5.4 Thử nhanh với dòng lệnh

Từ Java 11, chạy thẳng một file nguồn không cần `javac`:

```text
java LookupDemo.java
java CountOps.java
java Doubling.java
java --add-opens java.base/java.util=ALL-UNNAMED Growth.java
```

---

## 5.5 Bài tập

1. **Phân loại vòng lặp**: cho sáu đoạn code: một vòng, hai vòng nối tiếp, hai vòng lồng, vòng chia đôi, vòng trong chạy từ `i`, vòng 26 lần. Ghi Big-O của từng đoạn rồi kiểm chứng bằng cách đếm bước.

2. **Rút gọn**: rút gọn `O(3n^2 + 2n)`, `O(n + log n)`, `O(n^2 + m)`, `O(100)`, `O(n/2)`, `O(log n^2)`.

3. **Đếm bước**: mở rộng `CountOps` thêm cột `O(n^3)` và `O(2^n)`. Với `O(2^n)` dừng ở `n = 30`.

4. **Bậc hai ẩn**: viết hàm xóa phần tử trùng trong `List<Integer>` bằng `contains` trên một `ArrayList` kết quả. Đo với 10 000, 20 000, 40 000 phần tử. Sửa bằng `HashSet` và đo lại.

5. **Tốt nhất và xấu nhất**: với tìm kiếm tuần tự, chứng minh bằng code rằng số so sánh trung bình khi tìm mọi phần tử của mảng cỡ `n` là khoảng `n/2`.

6. **Số lần gọi đệ quy**: đếm số lần gọi của hàm tính `2^n` theo hai cách: `pow(n) = 2 * pow(n-1)` và `pow(n) = pow(n/2) * pow(n/2)` có điều chỉnh khi lẻ. Nhận xét độ phức tạp.

7. **Bộ nhớ**: viết hai hàm đảo ngược mảng, một hàm tạo mảng mới, một hàm đảo tại chỗ. Ghi độ phức tạp bộ nhớ của từng hàm.

8. **Mảng động**: tự cài đặt `IntArrayList` với `add`, `get`, `size`, tăng dung lượng gấp đôi. Đếm tổng số lần chép khi thêm một triệu phần tử.

9. **Thí nghiệm nhân đôi**: chạy thí nghiệm nhân đôi cho `Arrays.sort` trên mảng `int`. Tỉ lệ khoảng bao nhiêu? Kết luận độ phức tạp.

10. **Tìm bug**: đoạn code sau nhằm đo và kết luận độ phức tạp. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static boolean hasDuplicate(List<Integer> list) {
        for (int i = 0; i < list.size(); i++)
            if (list.subList(i + 1, list.size()).contains(list.get(i))) return true;
        return false;
    }

    public static void main(String[] args) {
        List<Integer> data = new ArrayList<>();
        for (int i = 0; i < 1_000; i++) data.add(i);
        long start = System.currentTimeMillis();
        hasDuplicate(data);
        long end = System.currentTimeMillis();
        System.out.println("Took " + (end - start) + " ms, so hasDuplicate is O(1)");
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cấu trúc dữ liệu và giải thuật là gì, vì sao `HashSet.contains` nhanh hơn `ArrayList.contains`.
- Bảy bậc Big-O, quy tắc rút gọn, ước lượng `n` tối đa.
- Phân tích vòng lặp, chia đôi, đệ quy, bộ nhớ, tốt nhất và xấu nhất, khấu hao.
- Đo bằng `nanoTime`, khởi động JIT, thí nghiệm nhân đôi, JMH.
