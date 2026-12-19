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

Đặt code của phần này trong package `com.backend.dsa.recursion`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
├── hashing/
└── recursion/
    ├── theory/
    │   ├── RecursionDemo.java
    │   ├── BigStack.java
    │   └── Backtracking.java
    └── exercises/
        ├── Ex01SumDigits.java
        ├── Ex02ReverseString.java
        ├── Ex03FlattenNested.java
        ├── Ex04CategoryTreeIterative.java
        ├── Ex05LetterCombinations.java
        ├── Ex06SubsetsWithDuplicates.java
        ├── Ex07PalindromePartition.java
        ├── Ex08WordSearch.java
        ├── Ex09Sudoku.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `RecursionDemo.java` | Ghi chú 1, 2, 3 | Theo dõi `factorial`, độ sâu tối đa, đệ quy đuôi, lũy thừa nhanh, `fib` có và không ghi nhớ, tháp Hà Nội |
| `BigStack.java` | Ghi chú 2 | Luồng có stack lớn so với luồng thường |
| `Backtracking.java` | Ghi chú 4 | Tập con, hai lỗi kinh điển, hoán vị, tổ hợp, chuỗi ngoặc, tám quân hậu có và không cắt nhánh |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `StackOverflowError` ngay | Thiếu trường hợp cơ sở, hoặc bước đệ quy không làm bài nhỏ đi | Kiểm tra điều kiện dừng và tham số truyền xuống |
| `StackOverflowError` với dữ liệu lớn | Độ sâu tỉ lệ với `n` | Vòng lặp, hoặc stack tự quản lý |
| Chậm khủng khiếp với `n` khoảng 40 | Hai nhánh, bài con trùng nhau | Ghi nhớ kết quả |
| Lời giải chứa phần tử thừa | Quên hoàn tác | Mỗi lần chọn có một lần bỏ chọn |
| Mọi lời giải giống nhau hoặc rỗng | Lưu tham chiếu thay vì bản sao | `new ArrayList<>(cur)` |
| Tập con bị trùng như `[1, 2]` và `[2, 1]` | Duyệt lại từ 0 thay vì từ `start` | Truyền `i + 1` |
| Kết quả trùng khi mảng có phần tử lặp | Chọn hai số giống nhau ở cùng một tầng | Sắp xếp, bỏ qua `a[i] == a[i - 1]` khi `i > start` |
| `O(n^2)` không cần thiết | `substring`, cộng chuỗi ở mỗi tầng | Truyền chỉ số, dùng `StringBuilder` |
| Tràn số khi tính lũy thừa | `long` vượt giới hạn | Lấy modulo mỗi bước, hoặc `BigInteger` |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java RecursionDemo.java
java -Xss16m RecursionDemo.java
java BigStack.java
java Backtracking.java
```

---

## 5.5 Bài tập

1. **Tổng chữ số**: `sumDigits(1234)` trả 10, viết đệ quy rồi viết lại bằng vòng lặp.

2. **Đảo chuỗi**: đệ quy, không dùng `substring`. Thử với chuỗi 100 000 ký tự, chuyện gì xảy ra?

3. **Làm phẳng list lồng nhau**: `[1, [2, [3, 4]], 5]` thành `[1, 2, 3, 4, 5]`. Dữ liệu kiểu `List<Object>`.

4. **Cây danh mục không đệ quy**: danh mục có `id`, `parentId`. In cây thụt lề bằng `Deque` tự quản lý. Thử với chuỗi 100 000 danh mục lồng nhau.

5. **Tổ hợp chữ cái của số điện thoại**: `"23"` cho 9 chuỗi `ad`, `ae`, `af`, `bd`, ...

6. **Tập con khi có phần tử lặp**: `[1, 2, 2]` cho đúng 6 tập con, không trùng.

7. **Chia chuỗi thành các đoạn đối xứng**: `"aab"` cho `[[a, a, b], [aa, b]]`.

8. **Tìm từ trong lưới chữ**: đi ngang dọc, mỗi ô dùng một lần. Đánh dấu ô đã đi rồi hoàn tác.

9. **Giải sudoku**: quay lui, cắt nhánh bằng ba mảng đánh dấu hàng, cột, ô 3x3 như bài tám quân hậu. Đếm số nút đã thăm.

10. **Tìm bug**: đoạn code sau sinh mọi hoán vị và tính lũy thừa. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static List<List<Integer>> result = new ArrayList<>();

    static void permute(int[] a, boolean[] used, List<Integer> cur) {
        if (cur.size() == a.length) { result.add(cur); return; }
        for (int i = 0; i < a.length; i++) {
            if (used[i]) continue;
            used[i] = true;
            cur.add(a[i]);
            permute(a, used, cur);
            cur.remove(cur.size() - 1);
        }
    }

    static long power(long x, int n) {
        if (n == 1) return x;
        return power(x, n / 2) * power(x, n / 2) * (n % 2 == 1 ? x : 1);
    }

    public static void main(String[] args) {
        permute(new int[]{1, 2, 3}, new boolean[3], new ArrayList<>());
        System.out.println(result);
        System.out.println(power(2, 0));
        System.out.println(power(10, 30));
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Trường hợp cơ sở, bước đệ quy, đi xuống và đi lên, ba câu hỏi thiết kế.
- Khung stack, độ sâu tối đa không cố định, `-Xss`, đệ quy đuôi trong Java, đổi sang vòng lặp.
- Đếm lời gọi, lũy thừa nhanh, tháp Hà Nội, ghi nhớ, ba dạng cây lời gọi.
- Khuôn mẫu quay lui, tập con, hoán vị, tổ hợp, hai lỗi kinh điển, cắt nhánh.
