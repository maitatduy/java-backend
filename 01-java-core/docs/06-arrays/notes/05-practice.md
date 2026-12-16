# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với jshell](#54-thử-nhanh-với-jshell)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.javacore.arrays`, chia thành hai package con:

- `theory` chứa code gõ lại lý thuyết, mỗi file ứng với một ghi chú.
- `exercises` chứa lời giải bài tập ở mục 5.5, mỗi bài một file.

```text
src/main/java/com/backend/javacore/
├── ...
├── loops/
└── arrays/
    ├── theory/
    │   ├── ArrayBasics.java
    │   ├── ArraysUtility.java
    │   ├── MultiDimensionalArrays.java
    │   └── ArrayAlgorithms.java
    └── exercises/
        ├── Ex01ArrayStats.java
        ├── Ex02ReverseArray.java
        ├── Ex03CountFrequency.java
        ├── Ex04MergeSortedArrays.java
        ├── Ex05RotateArray.java
        ├── Ex06RemoveDuplicates.java
        ├── Ex07MatrixOperations.java
        ├── Ex08PascalTriangle.java
        ├── Ex09GrowableArray.java
        └── Ex10FindBug.java
```

Mỗi file có method `main` riêng để chạy độc lập. Dòng đầu file khai báo package đầy đủ, ví dụ `package com.backend.javacore.arrays.exercises;`.

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `ArrayBasics.java` | Ghi chú 1 | Ba cách tạo mảng, giá trị mặc định của mỗi kiểu, `length`, gán tham chiếu làm hai biến cùng thấy thay đổi, `==` với hai mảng cùng nội dung |
| `ArraysUtility.java` | Ghi chú 2 | `toString`, `sort`, sắp xếp giảm dần với `Integer[]`, `binarySearch` có và không có kết quả, bốn cách sao chép, sao chép nông, `asList` |
| `MultiDimensionalArrays.java` | Ghi chú 3 | Ma trận 3 x 4, mảng răng cưa, duyệt theo hàng và theo cột, `deepToString`, đường chéo |
| `ArrayAlgorithms.java` | Ghi chú 4 | Đảo ngược, mảng đếm, xoay, hai con trỏ, bubble sort, method nhận và trả về mảng |

Gợi ý: in mảng bằng `Arrays.toString` sau mỗi bước để thấy mảng thay đổi thế nào.

---

## 5.3 Lỗi thường gặp

| Lỗi | Nguyên nhân | Cách sửa |
|---|---|---|
| `ArrayIndexOutOfBoundsException` | Dùng `i <= a.length` hoặc chỉ số âm | Dùng `i < a.length`, kiểm tra biên |
| `NullPointerException` khi dùng phần tử | Mảng object mới tạo, các ô còn `null` | Gán object cho từng ô trước khi dùng |
| `NullPointerException` với `a.length` | Biến mảng là `null` | Khởi tạo mảng, trả về mảng rỗng thay vì `null` |
| In ra `[I@1b6d3586` | In trực tiếp biến mảng | Dùng `Arrays.toString` hoặc `deepToString` |
| `illegal start of expression` | Gán `a = {1, 2}` sau khi khai báo | Dùng `a = new int[]{1, 2}` |
| Sửa bản sao làm đổi mảng gốc | Gán `b = a` hoặc sao chép nông | Dùng `clone`, `copyOf`, sao chép từng hàng |
| `binarySearch` trả về số lạ | Mảng chưa sắp xếp | Gọi `Arrays.sort` trước |
| `UnsupportedOperationException` | `add` vào list từ `Arrays.asList` | Bọc bằng `new ArrayList<>(...)` |
| `NegativeArraySizeException` | Kích thước mảng âm | Kiểm tra `n` trước khi tạo |
| Kết quả sai với mảng răng cưa | Dùng `m[0].length` cho mọi hàng | Dùng `m[i].length` |

---

## 5.4 Thử nhanh với jshell

Mở `jshell` rồi đoán kết quả trước khi chạy:

```text
jshell> int[] a = new int[3]
jshell> String[] s = new String[2]
jshell> int[] b = a
jshell> b[0] = 9
jshell> a
jshell> int[] c = {9, 0, 0}
jshell> a == c
jshell> Arrays.equals(a, c)
jshell> int[] d = {5, 2, 8, 1}
jshell> Arrays.sort(d)
jshell> d
jshell> Arrays.binarySearch(d, 6)
jshell> Arrays.copyOf(d, 6)
jshell> int[][] m = {{1, 2}, {3, 4, 5}}
jshell> m[1].length
jshell> Arrays.deepToString(m)
jshell> Arrays.asList(new int[]{1, 2}).size()
```

`Arrays.binarySearch(d, 6)` trả về `-4`, vì `6` sẽ được chèn vào chỉ số `3`.

---

## 5.5 Bài tập

1. **Thống kê mảng**: cho mảng điểm `double[]`, tính tổng, trung bình, điểm cao nhất, thấp nhất và số điểm trên trung bình.

2. **Đảo ngược**: viết method `reverse(int[] a)` đảo tại chỗ, và method `reversed(int[] a)` trả về mảng mới mà không đổi mảng gốc.

3. **Đếm tần suất**: cho mảng điểm từ 0 tới 10, in mỗi điểm xuất hiện bao nhiêu lần và điểm xuất hiện nhiều nhất. Mở rộng: đếm số lần xuất hiện của từng chữ cái trong một chuỗi chữ thường.

4. **Trộn hai mảng đã sắp xếp**: cho `{1, 4, 7}` và `{2, 3, 8, 9}`, tạo mảng `{1, 2, 3, 4, 7, 8, 9}` trong `O(n + m)`, không gọi `Arrays.sort`.

5. **Xoay mảng**: xoay phải `k` bước bằng mảng phụ, sau đó làm lại tại chỗ bằng ba lần đảo ngược. Thử với `k` lớn hơn độ dài mảng.

6. **Loại trùng**: cho mảng đã sắp xếp, trả về mảng mới không có phần tử trùng, dùng kỹ thuật hai con trỏ.

7. **Ma trận**: nhập ma trận `r x c`, in ra tổng từng hàng, tổng từng cột, ma trận chuyển vị. Với ma trận vuông, in tổng hai đường chéo.

8. **Tam giác Pascal**: dùng mảng răng cưa tạo `n` hàng đầu của tam giác Pascal, biết mỗi số bằng tổng hai số phía trên.

9. **Mảng tự tăng**: viết class `IntList` bên trong có mảng `int[]` với sức chứa ban đầu 4. Method `add` khi đầy thì tạo mảng gấp đôi bằng `Arrays.copyOf`. Có thêm `get(i)` và `size()`. Đây chính là ý tưởng bên trong `ArrayList`.

10. **Tìm bug**: đoạn code sau có năm chỗ sai, hãy tìm và sửa:

```java
int[] a = {3, 1, 2};
int[] b = a;
Arrays.sort(b);
System.out.println(a);
int pos = Arrays.binarySearch(new int[]{5, 1, 3}, 3);
String[] names = new String[2];
System.out.println(names[0].toUpperCase());
for (int i = 0; i <= a.length; i++) System.out.println(a[i]);
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Cách khai báo, ba cách khởi tạo và giá trị mặc định của mảng.
- Vì sao mảng là object, gán mảng là chia sẻ tham chiếu.
- So sánh nội dung bằng `Arrays.equals`, in bằng `Arrays.toString`.
- Các method chính của `Arrays` và điều kiện của `binarySearch`.
- Bốn cách sao chép và thế nào là sao chép nông.
- Mảng hai chiều là mảng của mảng, mảng răng cưa.
- Các thuật toán đảo ngược, đếm tần suất, xoay, hai con trỏ.
- Khi nào dùng mảng, khi nào dùng `ArrayList`.
