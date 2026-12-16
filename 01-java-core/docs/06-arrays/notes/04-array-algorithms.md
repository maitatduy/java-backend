# 4. Thuật toán với mảng

## Mục lục

1. [Đảo ngược mảng](#41-đảo-ngược-mảng)
2. [Đếm tần suất](#42-đếm-tần-suất)
3. [Xoay mảng](#43-xoay-mảng)
4. [Kỹ thuật hai con trỏ](#44-kỹ-thuật-hai-con-trỏ)
5. [Sắp xếp nổi bọt](#45-sắp-xếp-nổi-bọt)
6. [Mảng làm tham số và giá trị trả về](#46-mảng-làm-tham-số-và-giá-trị-trả-về)
7. [Mảng và ArrayList](#47-mảng-và-arraylist)
8. [Câu hỏi ôn tập](#48-câu-hỏi-ôn-tập)

---

## 4.1 Đảo ngược mảng

Đổi chỗ phần tử đầu với cuối, rồi tiến dần vào giữa:

```java
static void reverse(int[] a) {
    for (int i = 0, j = a.length - 1; i < j; i++, j--) {
        int tmp = a[i];
        a[i] = a[j];
        a[j] = tmp;
    }
}
```

- Chỉ chạy `n / 2` lần. Nếu chạy tới hết mảng, các cặp bị đổi hai lần và mảng trở về như cũ.
- Hoán đổi luôn cần biến tạm `tmp`.
- Không tạo mảng mới, gọi là thuật toán **tại chỗ**, tiếng Anh là in-place.

---

## 4.2 Đếm tần suất

Khi giá trị nằm trong khoảng nhỏ đã biết, dùng **mảng đếm**: chỉ số là giá trị, phần tử là số lần xuất hiện.

```java
int[] scores = {7, 9, 7, 10, 9, 7};
int[] count = new int[11];          // điểm từ 0 tới 10
for (int s : scores) {
    count[s]++;
}
// count[7] = 3, count[9] = 2, count[10] = 1
```

Đếm chữ cái trong chuỗi chữ thường:

```java
int[] letters = new int[26];
for (char ch : "banana".toCharArray()) {
    letters[ch - 'a']++;            // 'a' -> 0, 'b' -> 1, ...
}
```

Khi giá trị không giới hạn, như số bất kỳ hoặc chuỗi, dùng `HashMap`, sẽ học ở phần Collection.

---

## 4.3 Xoay mảng

Xoay phải `k` bước: `[1, 2, 3, 4, 5]` với `k = 2` thành `[4, 5, 1, 2, 3]`.

### Dùng mảng phụ

```java
int n = a.length;
int[] res = new int[n];
for (int i = 0; i < n; i++) {
    res[(i + k) % n] = a[i];
}
```

Phép `% n` giúp chỉ số quay vòng về đầu mảng.

### Tại chỗ bằng ba lần đảo ngược

```text
[1, 2, 3, 4, 5], k = 2
đảo cả mảng        [5, 4, 3, 2, 1]
đảo k phần đầu     [4, 5, 3, 2, 1]
đảo phần còn lại   [4, 5, 1, 2, 3]
```

Nhớ chuẩn hóa `k = k % n` trước, vì xoay `n` bước là quay về như cũ.

---

## 4.4 Kỹ thuật hai con trỏ

Dùng hai chỉ số di chuyển theo quy tắc để tránh hai vòng lặp lồng nhau.

### Tìm cặp có tổng bằng target trong mảng đã sắp xếp

```java
int i = 0, j = a.length - 1;
while (i < j) {
    int sum = a[i] + a[j];
    if (sum == target) { System.out.println(i + ", " + j); break; }
    else if (sum < target) i++;     // cần tổng lớn hơn
    else j--;                       // cần tổng nhỏ hơn
}
```

Hai vòng lồng nhau mất `O(n²)`, cách này chỉ mất `O(n)`.

### Loại phần tử trùng trong mảng đã sắp xếp

```java
int w = 0;                          // vị trí ghi
for (int r = 0; r < a.length; r++) {
    if (r == 0 || a[r] != a[r - 1]) {
        a[w++] = a[r];
    }
}
// w phần tử đầu của a là các giá trị không trùng
```

---

## 4.5 Sắp xếp nổi bọt

Sắp xếp nổi bọt, tiếng Anh là bubble sort, so sánh từng cặp kề nhau và đổi chỗ nếu sai thứ tự. Sau mỗi lượt, phần tử lớn nhất "nổi" về cuối.

```java
static void bubbleSort(int[] a) {
    for (int pass = 0; pass < a.length - 1; pass++) {
        boolean swapped = false;
        for (int i = 0; i < a.length - 1 - pass; i++) {
            if (a[i] > a[i + 1]) {
                int tmp = a[i]; a[i] = a[i + 1]; a[i + 1] = tmp;
                swapped = true;
            }
        }
        if (!swapped) break;        // không đổi chỗ lần nào: đã sắp xếp xong
    }
}
```

| Thuật toán | Độ phức tạp | Dùng khi |
|---|---|---|
| Bubble sort | `O(n²)` | Học tập, mảng rất nhỏ |
| `Arrays.sort` | `O(n log n)` | Mọi trường hợp thực tế |

Trong code thật luôn dùng `Arrays.sort`. Tự viết bubble sort chỉ để hiểu cách sắp xếp hoạt động và luyện vòng lặp lồng nhau.

---

## 4.6 Mảng làm tham số và giá trị trả về

### Method sửa được nội dung mảng

Java truyền **bản sao tham chiếu**. Method nhận cùng tham chiếu nên sửa phần tử thì bên gọi thấy thay đổi:

```java
static void doubleAll(int[] a) {
    for (int i = 0; i < a.length; i++) a[i] *= 2;
}

int[] x = {1, 2};
doubleAll(x);           // x thành [2, 4]
```

Nhưng gán tham số sang mảng khác thì bên gọi **không** bị ảnh hưởng:

```java
static void reset(int[] a) {
    a = new int[]{0, 0};        // chỉ đổi biến a cục bộ
}
```

Chi tiết về truyền tham trị sẽ học ở phần Method.

### Trả về mảng

```java
static int[] minMax(int[] a) {
    int min = a[0], max = a[0];
    for (int v : a) {
        if (v < min) min = v;
        if (v > max) max = v;
    }
    return new int[]{min, max};
}
```

Khi không có kết quả, nên trả về **mảng rỗng** `new int[0]` thay vì `null`, để bên gọi duyệt được mà không cần kiểm tra `null`.

### Tham số main

`public static void main(String[] args)` nhận mảng các tham số dòng lệnh. Chạy `java App a b` thì `args` là `{"a", "b"}`, chạy không tham số thì `args.length` bằng `0`, không phải `null`.

---

## 4.7 Mảng và ArrayList

| | Mảng | `ArrayList` |
|---|---|---|
| Kích thước | Cố định | Tự tăng |
| Chứa primitive | Có, `int[]` | Không, phải dùng `Integer` |
| Cú pháp | `a[i]`, `a.length` | `list.get(i)`, `list.size()` |
| Thêm, xóa | Phải tạo mảng mới | `add`, `remove` |
| Hiệu năng | Nhanh nhất, ít bộ nhớ | Chậm hơn một chút do boxing |

```java
List<Integer> list = new ArrayList<>();
list.add(7);
list.add(9);
int first = list.get(0);
```

Quy tắc chọn:

- Biết trước số phần tử, cần hiệu năng, làm việc với primitive: dùng **mảng**.
- Số phần tử thay đổi: dùng **ArrayList**. Đây là lựa chọn phổ biến nhất trong code backend.

---

## 4.8 Câu hỏi ôn tập

1. Vì sao vòng lặp đảo ngược mảng chỉ chạy tới giữa mảng?
2. Mảng đếm là gì? Khi nào không dùng được?
3. `'c' - 'a'` bằng bao nhiêu? Vì sao dùng được làm chỉ số?
4. Xoay phải `k` bước, vì sao cần `k % n`?
5. Kỹ thuật hai con trỏ giảm độ phức tạp từ bao nhiêu xuống bao nhiêu?
6. Biến `swapped` trong bubble sort dùng để làm gì?
7. Method nhận `int[] a` và gán `a[0] = 5`, bên gọi có thấy không? Gán `a = new int[3]` thì sao?
8. Vì sao nên trả về mảng rỗng thay vì `null`?
9. Khi nào chọn mảng, khi nào chọn `ArrayList`?
