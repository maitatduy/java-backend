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

Đặt code của phần này trong package `com.backend.dsa.arrays`:

```text
src/main/java/com/backend/dsa/
├── introduction/
└── arrays/
    ├── theory/
    │   ├── ArrayDemo.java
    │   ├── TwoPointers.java
    │   ├── WindowPrefix.java
    │   └── StringDemo.java
    └── exercises/
        ├── Ex01RotateArray.java
        ├── Ex02MoveZeroes.java
        ├── Ex03MergeSorted.java
        ├── Ex04ThreeSum.java
        ├── Ex05MaxAverage.java
        ├── Ex06LongestOnes.java
        ├── Ex07RangeSumQuery.java
        ├── Ex08GroupAnagrams.java
        ├── Ex09CompressString.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ArrayDemo.java` | Ghi chú 1 | Truy cập ngoài phạm vi, số lần dời khi chèn, mảng hai chiều, class `Arrays` |
| `TwoPointers.java` | Ghi chú 2 | Đảo mảng, tìm cặp vét cạn và hai con trỏ kèm số bước, xóa trùng, palindrome |
| `WindowPrefix.java` | Ghi chú 3 | Cửa sổ cố định và co giãn kèm số bước, chuỗi con không lặp, tổng tiền tố |
| `StringDemo.java` | Ghi chú 4 | Bất biến, `+=` và `StringBuilder`, anagram, ký tự không lặp đầu tiên |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `ArrayIndexOutOfBoundsException` | Lệch một đơn vị, `<=` thay cho `<` | Chỉ số hợp lệ là `0` tới `length - 1` |
| So sánh mảng bằng `==` luôn sai | So sánh tham chiếu | `Arrays.equals` |
| `binarySearch` trả kết quả sai | Mảng chưa sắp xếp | Sắp xếp trước |
| Hai con trỏ tìm cặp sai | Mảng chưa sắp xếp | Sắp xếp, hoặc dùng `HashMap` |
| Cửa sổ co giãn sai khi có số âm | Co cửa sổ không còn làm tổng giảm | Dùng tổng tiền tố kết hợp `HashMap` |
| Tổng tiền tố lệch một ô | Quên `p[0] = 0` | Mảng `p` dài `n + 1` |
| Chuỗi không đổi sau `replace`, `toUpperCase` | Chuỗi bất biến | Gán lại kết quả |
| Ghép chuỗi trong vòng lặp rất chậm | `+=` là `O(n^2)` | `StringBuilder` |
| `count[c - 'a']` báo ngoài phạm vi | Có chữ hoa, số, dấu cách | Kiểm tra ký tự hoặc dùng `HashMap` |
| Tổng tràn số | `int` quá nhỏ | Dùng `long` cho tổng |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java ArrayDemo.java
java TwoPointers.java
java WindowPrefix.java
java StringDemo.java
```

---

## 5.5 Bài tập

1. **Xoay mảng**: xoay mảng sang phải `k` vị trí, tại chỗ, `O(n)` thời gian và `O(1)` bộ nhớ. Gợi ý: đảo ba lần.

2. **Dồn số 0**: dồn mọi số 0 về cuối mảng, giữ thứ tự các số khác, dùng con trỏ đọc và ghi.

3. **Trộn hai mảng đã sắp xếp**: trộn thành một mảng sắp xếp trong `O(n + m)`.

4. **Ba số có tổng 0**: tìm mọi bộ ba khác nhau có tổng 0. Sắp xếp rồi dùng hai con trỏ cho mỗi phần tử, `O(n^2)`.

5. **Trung bình lớn nhất**: tìm trung bình lớn nhất của `k` phần tử liên tiếp bằng cửa sổ cố định.

6. **Dãy 1 dài nhất**: mảng 0 và 1, được đổi tối đa `k` số 0 thành 1. Tìm đoạn toàn số 1 dài nhất bằng cửa sổ co giãn.

7. **Truy vấn tổng**: báo cáo doanh thu 365 ngày, trả lời 10 000 câu hỏi tổng từ ngày `a` tới ngày `b`. So sánh số bước giữa vòng lặp và tổng tiền tố.

8. **Gom anagram**: gom các từ là anagram của nhau thành nhóm, ví dụ `eat`, `tea`, `ate`.

9. **Nén chuỗi**: `aabcccccaaa` thành `a2b1c5a3`, dùng `StringBuilder`. Trả về chuỗi gốc nếu chuỗi nén không ngắn hơn.

10. **Tìm bug**: đoạn code sau tìm tổng lớn nhất của `k` phần tử liên tiếp và ghép kết quả. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static int maxWindow(int[] a, int k) {
        int sum = 0, best = 0;
        for (int i = 0; i < k; i++) sum += a[i];
        for (int i = k; i <= a.length; i++) {
            sum += a[i] - a[i - k];
            best = Math.max(best, sum);
        }
        return best;
    }

    public static void main(String[] args) {
        int[] a = {-5, -2, -8, -1};
        String report = "";
        for (int k = 1; k <= 4; k++) report += k + ":" + maxWindow(a, k) + " ";
        report.trim();
        if (report == "1:-1 2:-3 3:-11 4:-16") System.out.println("OK");
        System.out.println(report);
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Vì sao `a[i]` là `O(1)` còn chèn đầu là `O(n)`, class `Arrays`, mảng hay `ArrayList`.
- Hai con trỏ hai đầu và cùng chiều, tìm cặp, xóa trùng, palindrome.
- Cửa sổ cố định và co giãn, chuỗi con không lặp, tổng tiền tố.
- Chuỗi bất biến, `StringBuilder`, `c - 'a'`, đếm bằng `int[26]`, anagram.
