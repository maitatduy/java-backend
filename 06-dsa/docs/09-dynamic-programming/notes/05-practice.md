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

Đặt code của phần này trong package `com.backend.dsa.dp`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
├── hashing/
├── recursion/
├── sorting/
├── trees/
├── graphs/
└── dp/
    ├── theory/
    │   ├── DpBasics.java
    │   ├── GreedyCheck.java
    │   ├── Dp2D.java
    │   └── KnapDir.java
    └── exercises/
        ├── Ex01HouseRobber.java
        ├── Ex02MinPathSum.java
        ├── Ex03MaxSubarray.java
        ├── Ex04PartitionEqualSubset.java
        ├── Ex05WordBreak.java
        ├── Ex06DecodeWays.java
        ├── Ex07LongestPalindromicSubstring.java
        ├── Ex08PromoBundle.java
        ├── Ex09LineDiff.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `DpBasics.java` | Ghi chú 1 và 2 | Fibonacci ba cách, tràn số, cầu thang, đổi tiền và khôi phục, tham lam sai, tổ hợp và hoán vị, lưới |
| `GreedyCheck.java` | Ghi chú 2 | So sánh tham lam với quy hoạch động cho mọi số tiền |
| `Dp2D.java` | Ghi chú 2 và 3 | Cái túi và khôi phục, vét cạn so với bảng, dãy con chung, khoảng cách chỉnh sửa, dãy con tăng hai cách |
| `KnapDir.java` | Ghi chú 3 | Chiều duyệt đúng và sai khi giảm bảng |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Đáp án sai ở trường hợp nhỏ | Giá trị ban đầu sai, ví dụ `dp[0]` | Viết rõ trạng thái nhỏ nhất bằng lời |
| `ArrayIndexOutOfBoundsException` | Bảng kích thước `n` thay vì `n + 1` | Bảng theo tiền tố thường cần `n + 1` |
| Kết quả âm hoặc rất nhỏ khi tìm nhỏ nhất | `Integer.MAX_VALUE + 1` tràn số | Kiểm tra "không thể" trước khi cộng |
| Số đếm âm | Tràn `long` | Lấy modulo mỗi bước hoặc `BigInteger` |
| Đếm ra số lớn hơn mong đợi | Đếm hoán vị thay vì tổ hợp | Đặt vòng mệnh giá bên ngoài |
| Một món đồ bị lấy nhiều lần | Bảng một chiều duyệt từ nhỏ lên | Duyệt sức chứa từ lớn về nhỏ |
| Dùng giá trị chưa tính | Thứ tự điền bảng sai | Kiểm tra mỗi ô phụ thuộc ô nào |
| `StackOverflowError` | Ghi nhớ từ trên xuống với `n` lớn | Lập bảng từ dưới lên |
| Hết bộ nhớ | Bảng `n * W` quá lớn | Giữ hai hàng, hoặc xem lại trạng thái |
| Không in được lời giải | Đã giảm bộ nhớ, mất bảng | Giữ bảng đầy đủ hoặc mảng truy vết |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java DpBasics.java
java GreedyCheck.java
java Dp2D.java
java KnapDir.java
```

---

## 5.5 Bài tập

1. **Cướp nhà**: các nhà có số tiền, không được lấy hai nhà liền kề. Tổng lớn nhất? Viết bản bảng rồi bản `O(1)` bộ nhớ.

2. **Đường đi tổng nhỏ nhất trên lưới**: chỉ sang phải hoặc xuống. In cả đường đi.

3. **Mảng con tổng lớn nhất**: `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` cho 6. Trạng thái "kết thúc tại `i`".

4. **Chia mảng thành hai phần tổng bằng nhau**: quy về cái túi với sức chứa là nửa tổng.

5. **Tách từ**: `"applepenapple"` tách được thành các từ trong `["apple", "pen"]` không?

6. **Số cách giải mã**: `"226"` với `A=1 ... Z=26` có 3 cách. Cẩn thận với chữ số 0.

7. **Chuỗi con đối xứng dài nhất**: dạng đoạn `dp[l][r]`, so sánh với cách mở rộng từ tâm.

8. **Combo khuyến mãi**: danh sách sản phẩm có giá và điểm hài lòng, ngân sách `B`. Chọn tập sản phẩm tổng điểm lớn nhất, in danh sách. Thử với ngân sách tính bằng đồng và tính bằng nghìn đồng, so sánh kích thước bảng.

9. **So sánh hai file theo dòng**: dùng dãy con chung trên danh sách dòng, in các dòng với tiền tố `+`, `-`, khoảng trắng như `diff`.

10. **Tìm bug**: đoạn code sau tính số xu ít nhất và số cách leo cầu thang. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static int minCoins(int[] coins, int amount) {
        int[] dp = new int[amount];
        Arrays.fill(dp, Integer.MAX_VALUE);
        for (int a = 1; a < amount; a++)
            for (int c : coins)
                if (c <= a) dp[a] = Math.min(dp[a], dp[a - c] + 1);
        return dp[amount - 1];
    }

    static int stairs(int n) {
        int[] dp = new int[n + 1];
        dp[0] = 1;
        for (int i = 1; i <= n; i++) dp[i] = dp[i - 1] + dp[i - 2];
        return dp[n];
    }

    public static void main(String[] args) {
        System.out.println(minCoins(new int[]{1, 3, 4}, 6));
        System.out.println(stairs(50));
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Hai điều kiện, ghi nhớ từ trên xuống, lập bảng từ dưới lên, giảm bộ nhớ, tràn số.
- Cầu thang, đổi tiền, tham lam sai, khôi phục lời giải, tổ hợp và hoán vị, dãy con tăng.
- Cái túi, chiều duyệt khi giảm bảng, dãy con chung, khoảng cách chỉnh sửa.
- Năm bước thiết kế, dấu hiệu nhận diện, công thức độ phức tạp, ứng dụng trong backend.
