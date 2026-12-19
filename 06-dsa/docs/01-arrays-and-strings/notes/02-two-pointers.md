# 2. Hai con trỏ

## Mục lục

1. [Ý tưởng](#21-ý-tưởng)
2. [Đảo ngược mảng](#22-đảo-ngược-mảng)
3. [Tìm cặp có tổng cho trước](#23-tìm-cặp-có-tổng-cho-trước)
4. [Con trỏ đọc và con trỏ ghi](#24-con-trỏ-đọc-và-con-trỏ-ghi)
5. [Kiểm tra palindrome](#25-kiểm-tra-palindrome)
6. [Câu hỏi ôn tập](#26-câu-hỏi-ôn-tập)

---

## 2.1 Ý tưởng

Dùng hai chỉ số di chuyển trên cùng một mảng hoặc chuỗi, thay cho hai vòng lặp lồng nhau. Mỗi bước loại bỏ được một phần tử khỏi việc xét, nên thường đưa `O(n^2)` về `O(n)`.

| Kiểu | Di chuyển | Dùng cho |
|---|---|---|
| Hai đầu | `left` từ đầu, `right` từ cuối, đi vào giữa | Đảo ngược, tìm cặp trên mảng đã sắp xếp, palindrome |
| Cùng chiều | Con trỏ đọc chạy trước, con trỏ ghi theo sau | Xóa trùng, lọc phần tử tại chỗ |

---

## 2.2 Đảo ngược mảng

```java
int left = 0, right = a.length - 1;
while (left < right) {
    int tmp = a[left]; a[left] = a[right]; a[right] = tmp;
    left++; right--;
}
```

Kết quả thật:

```text
reverse: [5, 4, 3, 2, 1]
```

`O(n)` thời gian, `O(1)` bộ nhớ vì đảo tại chỗ.

---

## 2.3 Tìm cặp có tổng cho trước

Mảng **đã sắp xếp**, tìm hai phần tử có tổng bằng `target`.

Vét cạn thử mọi cặp:

```java
for (int i = 0; i < a.length; i++)
    for (int j = i + 1; j < a.length; j++)
        if (a[i] + a[j] == target) return new int[]{i, j};
```

Hai con trỏ:

```java
int left = 0, right = a.length - 1;
while (left < right) {
    int sum = a[left] + a[right];
    if (sum == target) return new int[]{left, right};
    if (sum < target) left++; else right--;
}
```

Vì sao đúng: tổng nhỏ quá thì `a[left]` không thể ghép với ai ở bên trái `right` để đủ, nên bỏ `left`. Tổng lớn quá thì bỏ `right` theo lý lẽ ngược lại.

Kết quả thật với `{1, 3, 4, 6, 8, 11, 15}` và `target = 19`, rồi với 20 000 phần tử:

```text
brute  pair for 19: [2, 6] steps=15
2-ptr  pair for 19: [2, 6] steps=3
n=20000 brute steps=199990000
n=20000 2-ptr steps=19999
```

Gần 200 triệu bước so với 20 nghìn bước. Mảng chưa sắp xếp thì dùng `HashMap` ở phần 04, hoặc sắp xếp trước với `O(n log n)`.

---

## 2.4 Con trỏ đọc và con trỏ ghi

Xóa phần tử trùng trong mảng đã sắp xếp, **tại chỗ**, trả về số phần tử còn lại:

```java
int write = 1;
for (int read = 1; read < a.length; read++)
    if (a[read] != a[write - 1]) a[write++] = a[read];
return write;
```

Kết quả thật:

```text
unique count=4 -> [1, 2, 3, 5]
```

`read` xem từng phần tử. `write` chỉ tiến khi gặp giá trị mới. Mẫu này dùng cho mọi bài "lọc tại chỗ": xóa số 0, dồn phần tử thỏa điều kiện lên đầu.

---

## 2.5 Kiểm tra palindrome

Palindrome đọc xuôi ngược như nhau. Bỏ qua ký tự không phải chữ hoặc số, không phân biệt hoa thường:

```java
while (left < right) {
    char l = s.charAt(left), r = s.charAt(right);
    if (!Character.isLetterOrDigit(l)) { left++; continue; }
    if (!Character.isLetterOrDigit(r)) { right--; continue; }
    if (Character.toLowerCase(l) != Character.toLowerCase(r)) return false;
    left++; right--;
}
return true;
```

Kết quả thật:

```text
palindrome "A man, a plan, a canal: Panama" -> true
palindrome "race a car" -> false
```

Không cần tạo chuỗi mới đã làm sạch, nên bộ nhớ thêm là `O(1)`.

---

## 2.6 Câu hỏi ôn tập

1. Hai con trỏ thường đưa độ phức tạp từ đâu về đâu?
2. Kể hai kiểu di chuyển của hai con trỏ và bài toán phù hợp.
3. Vì sao tìm cặp bằng hai con trỏ cần mảng đã sắp xếp? Giải thích vì sao bỏ `left` khi tổng nhỏ.
4. Với 20 000 phần tử, vét cạn và hai con trỏ chênh nhau bao nhiêu bước?
5. Con trỏ đọc và con trỏ ghi làm việc thế nào khi xóa trùng?
6. Kiểm tra palindrome mà không tạo chuỗi mới thế nào?
