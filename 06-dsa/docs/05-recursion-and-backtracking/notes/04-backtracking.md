# 4. Quay lui

## Mục lục

1. [Khuôn mẫu quay lui](#41-khuôn-mẫu-quay-lui)
2. [Tập con](#42-tập-con)
3. [Hai lỗi kinh điển](#43-hai-lỗi-kinh-điển)
4. [Hoán vị](#44-hoán-vị)
5. [Tổ hợp có tổng bằng đích](#45-tổ-hợp-có-tổng-bằng-đích)
6. [Sinh chuỗi ngoặc hợp lệ](#46-sinh-chuỗi-ngoặc-hợp-lệ)
7. [Cắt nhánh: bài tám quân hậu](#47-cắt-nhánh-bài-tám-quân-hậu)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Khuôn mẫu quay lui

Quay lui thử từng lựa chọn, đi sâu tiếp, rồi **hoàn tác** để thử lựa chọn khác:

```java
void backtrack(trạng thái hiện tại) {
    if (đã đủ một lời giải) { lưu BẢN SAO; return; }
    for (mỗi lựa chọn còn hợp lệ) {
        chọn;                  // sửa trạng thái
        backtrack(...);        // đi sâu
        bỏ chọn;               // hoàn tác, trả trạng thái như cũ
    }
}
```

Ba câu hỏi khi thiết kế:

| Câu hỏi | Ví dụ với tập con |
|---|---|
| Trạng thái là gì? | Danh sách đang chọn, vị trí bắt đầu |
| Lựa chọn ở mỗi bước? | Thêm một phần tử từ vị trí bắt đầu trở đi |
| Khi nào là một lời giải? | Mọi nút đều là một tập con |

---

## 4.2 Tập con

```java
void subsets(int[] a, int start, List<Integer> cur, List<List<Integer>> out) {
    out.add(new ArrayList<>(cur));
    for (int i = start; i < a.length; i++) {
        cur.add(a[i]);
        subsets(a, i + 1, cur, out);
        cur.remove(cur.size() - 1);
    }
}
```

Kết quả thật với `[1, 2, 3]`:

```text
subsets: [[], [1], [1, 2], [1, 2, 3], [1, 3], [2], [2, 3], [3]]
```

`i + 1` bảo đảm chỉ chọn phần tử phía sau, nên không có `[2, 1]` trùng với `[1, 2]`. Có `2^n` tập con, mỗi tập sao chép tốn tới `O(n)`, tổng `O(n * 2^n)`.

---

## 4.3 Hai lỗi kinh điển

Kết quả thật khi bỏ dòng hoàn tác `cur.remove(...)`:

```text
forgot undo: [[], [1], [1, 2], [1, 2, 3], [1, 2, 3, 3], [1, 2, 3, 3, 2], [1, 2, 3, 3, 2, 3], [1, 2, 3, 3, 2, 3, 3]]
```

Kết quả thật khi lưu `out.add(cur)` thay vì `out.add(new ArrayList<>(cur))`:

```text
forgot copy: [[], [], [], [], [], [], [], []]
```

| Lỗi | Vì sao |
|---|---|
| Quên hoàn tác | Phần tử của nhánh trước còn sót lại khi thử nhánh sau |
| Quên sao chép | Cả 8 phần tử của `out` cùng trỏ tới **một** list `cur`, cuối cùng `cur` rỗng |

Mỗi lần "chọn" phải có đúng một lần "bỏ chọn" đối xứng. Mỗi lần lưu lời giải phải lưu bản sao.

---

## 4.4 Hoán vị

Hoán vị dùng mọi phần tử, thứ tự khác nhau là khác nhau, nên mỗi bước được chọn **bất kỳ** phần tử chưa dùng. Mảng `used` đánh dấu:

```java
if (cur.size() == a.length) { out.add(new ArrayList<>(cur)); return; }
for (int i = 0; i < a.length; i++) {
    if (used[i]) continue;
    used[i] = true; cur.add(a[i]);
    permute(a, used, cur, out);
    cur.remove(cur.size() - 1); used[i] = false;
}
```

Kết quả thật:

```text
permutations: [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

Có `n!` hoán vị. Hai thứ phải hoàn tác: `cur` và `used`.

---

## 4.5 Tổ hợp có tổng bằng đích

Chọn các số, mỗi số dùng được nhiều lần, có tổng bằng `7`:

```java
if (remain == 0) { out.add(new ArrayList<>(cur)); return; }
for (int i = start; i < c.length; i++) {
    if (c[i] > remain) break;                    // cắt nhánh, cần mảng đã sắp xếp
    cur.add(c[i]);
    combSum(c, i, remain - c[i], cur, out);      // i chứ không phải i + 1: được dùng lại
    cur.remove(cur.size() - 1);
}
```

Kết quả thật với `[2, 3, 6, 7]`:

```text
combination sum 7 from [2,3,6,7]: [[2, 2, 3], [7]]
```

| Biến thể | Gọi đệ quy với |
|---|---|
| Mỗi số dùng nhiều lần | `i` |
| Mỗi số dùng một lần | `i + 1` |
| Hoán vị, thứ tự quan trọng | `0` kèm mảng `used` |

---

## 4.6 Sinh chuỗi ngoặc hợp lệ

Chỉ thêm `(` khi còn chưa đủ `n`, chỉ thêm `)` khi số đóng còn ít hơn số mở. Mọi nhánh đều hợp lệ, không cần kiểm tra cuối như phần 03:

```java
if (open < n)     { sb.append('('); parens(open + 1, close, n, sb, out); sb.deleteCharAt(sb.length() - 1); }
if (close < open) { sb.append(')'); parens(open, close + 1, n, sb, out); sb.deleteCharAt(sb.length() - 1); }
```

Kết quả thật:

```text
parentheses n=3: [((())), (()()), (())(), ()(()), ()()()]
```

Dùng một `StringBuilder` và hoàn tác bằng `deleteCharAt` thay vì tạo chuỗi mới ở mỗi bước.

---

## 4.7 Cắt nhánh: bài tám quân hậu

Đặt `n` quân hậu lên bàn `n x n` sao cho không quân nào ăn được nhau. Mỗi hàng một quân. Hai cách:

- **Không cắt nhánh**: thử mọi cách đặt, đủ `n` hàng mới kiểm tra.
- **Cắt nhánh**: trước khi đặt, kiểm tra cột và hai đường chéo bằng ba mảng `boolean`. Ô bị ăn thì bỏ qua cả nhánh.

```java
for (int c = 0; c < n; c++) {
    if (cols[c] || d1[row + c] || d2[row - c + n - 1]) continue;   // cắt nhánh
    cols[c] = d1[row + c] = d2[row - c + n - 1] = true;
    count += queens(row + 1, n, cols, d1, d2);
    cols[c] = d1[row + c] = d2[row - c + n - 1] = false;
}
```

Kết quả thật, đếm số nút trên cây lời gọi:

```text
n-queens n=4: solutions 2, nodes with pruning 17, without pruning 341 (2)
n-queens n=5: solutions 10, nodes with pruning 54, without pruning 3906 (10)
n-queens n=6: solutions 4, nodes with pruning 153, without pruning 55987 (4)
n-queens n=7: solutions 40, nodes with pruning 552, without pruning 960800 (40)
n-queens n=8: solutions 92, nodes with pruning 2057, without pruning 19173961 (92)
n=12: solutions 14200, nodes 856189, 91 ms
```

Với `n = 8`, cắt nhánh duyệt 2 057 nút thay vì hơn 19 triệu, cùng 92 lời giải. Độ phức tạp lý thuyết vẫn là hàm mũ, nhưng cắt nhánh sớm quyết định bài có chạy nổi hay không.

Quy tắc: kiểm tra ràng buộc **càng sớm càng tốt**, ngay khi chọn, đừng đợi tới khi có lời giải đầy đủ.

---

## 4.8 Câu hỏi ôn tập

1. Viết khuôn mẫu quay lui. Ba câu hỏi khi thiết kế là gì?
2. Vì sao bài tập con gọi đệ quy với `i + 1`?
3. Giải thích kết quả sai khi quên hoàn tác và khi quên sao chép.
4. Hoán vị khác tập con ở điểm nào? Phải hoàn tác những gì?
5. Trong tổ hợp có tổng, khi nào gọi với `i`, khi nào với `i + 1`? Vì sao `break` cần mảng đã sắp xếp?
6. Vì sao sinh chuỗi ngoặc không cần kiểm tra hợp lệ ở cuối?
7. Với `n = 8`, cắt nhánh giảm số nút từ bao nhiêu xuống bao nhiêu?
