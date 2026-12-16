# 2. Lớp Arrays và sao chép mảng

## Mục lục

1. [Lớp java.util.Arrays](#21-lớp-javautilarrays)
2. [In và so sánh](#22-in-và-so-sánh)
3. [Sắp xếp](#23-sắp-xếp)
4. [Tìm kiếm nhị phân](#24-tìm-kiếm-nhị-phân)
5. [Sao chép mảng](#25-sao-chép-mảng)
6. [fill, asList và stream](#26-fill-aslist-và-stream)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Lớp java.util.Arrays

`Arrays` là lớp tiện ích chứa các method `static` để làm việc với mảng. Cần import:

```java
import java.util.Arrays;
```

| Method | Công dụng |
|---|---|
| `Arrays.toString(a)` | Chuỗi nội dung mảng một chiều |
| `Arrays.deepToString(a)` | Chuỗi nội dung mảng nhiều chiều |
| `Arrays.equals(a, b)` | So nội dung hai mảng |
| `Arrays.sort(a)` | Sắp xếp tăng dần |
| `Arrays.binarySearch(a, key)` | Tìm nhị phân trên mảng đã sắp xếp |
| `Arrays.fill(a, v)` | Gán cùng một giá trị cho mọi ô |
| `Arrays.copyOf(a, n)` | Mảng mới gồm `n` phần tử đầu |
| `Arrays.copyOfRange(a, from, to)` | Mảng mới từ `from` tới trước `to` |
| `Arrays.asList(...)` | Bọc mảng object thành `List` |
| `Arrays.stream(a)` | Tạo stream từ mảng |

---

## 2.2 In và so sánh

```java
int[] a = {3, 1, 2};
System.out.println(Arrays.toString(a));         // [3, 1, 2]

int[][] m = {{1, 2}, {3, 4}};
System.out.println(Arrays.toString(m));         // [[I@..., [I@...]
System.out.println(Arrays.deepToString(m));     // [[1, 2], [3, 4]]
```

```java
int[] x = {1, 2, 3};
int[] y = {1, 2, 3};
x == y                  // false
x.equals(y)             // false
Arrays.equals(x, y)     // true
Arrays.equals(m, m2)    // so tham chiếu từng hàng, dùng deepEquals cho mảng nhiều chiều
```

Hai mảng `equals` khi cùng độ dài và từng cặp phần tử cùng vị trí bằng nhau.

`Arrays.compare(x, y)` từ Java 9 so sánh theo thứ tự từ điển, trả về số âm, `0` hoặc số dương.

---

## 2.3 Sắp xếp

```java
int[] a = {5, 2, 9, 1};
Arrays.sort(a);                        // a thành [1, 2, 5, 9], sửa trực tiếp, trả về void

String[] names = {"chi", "An", "bình"};
Arrays.sort(names);                    // [An, bình, chi]: chữ hoa trước chữ thường theo mã Unicode

Arrays.sort(a, 1, 3);                  // chỉ sắp xếp đoạn chỉ số 1 tới 2
```

Sắp xếp giảm dần chỉ làm được với **mảng object**, cần một `Comparator`:

```java
Integer[] b = {5, 2, 9, 1};
Arrays.sort(b, Collections.reverseOrder());     // [9, 5, 2, 1]
Arrays.sort(names, String.CASE_INSENSITIVE_ORDER);
```

Với `int[]`, không có cách truyền `Comparator`. Có thể sắp xếp tăng dần rồi đảo ngược mảng.

Một số điểm đáng biết:

- Mảng primitive được sắp xếp bằng Dual-Pivot Quicksort, độ phức tạp trung bình `O(n log n)`.
- Mảng object được sắp xếp bằng TimSort, là thuật toán **ổn định**: hai phần tử bằng nhau giữ nguyên thứ tự ban đầu.
- Sắp xếp mảng object có phần tử `null` ném `NullPointerException`.
- Phần tử phải so sánh được với nhau, nếu không sẽ ném `ClassCastException`. `Comparable` và `Comparator` sẽ học ở phần Collection.

---

## 2.4 Tìm kiếm nhị phân

```java
int[] a = {1, 3, 5, 7, 9};
Arrays.binarySearch(a, 7);      // 3, chỉ số của 7
Arrays.binarySearch(a, 4);      // -3
```

Quy tắc:

- Mảng **phải được sắp xếp** trước. Mảng chưa sắp xếp cho kết quả không xác định.
- Tìm thấy: trả về chỉ số.
- Không thấy: trả về `-(vị trí chèn) - 1`. Ở ví dụ trên, `4` sẽ chèn vào chỉ số `2`, nên kết quả là `-2 - 1 = -3`. Vì thế kết quả âm luôn nghĩa là không tìm thấy.
- Có nhiều phần tử bằng `key` thì không đảm bảo trả về phần tử nào.

Tìm nhị phân mất `O(log n)` bước, so với tìm tuần tự mất `O(n)`. Mảng một triệu phần tử chỉ cần khoảng 20 lần so sánh.

---

## 2.5 Sao chép mảng

Gán `b = a` **không** sao chép, xem [ghi chú 1](01-array-basics.md#16-mảng-trong-bộ-nhớ). Có bốn cách tạo bản sao:

```java
int[] a = {1, 2, 3, 4, 5};

int[] b1 = a.clone();                       // sao chép toàn bộ
int[] b2 = Arrays.copyOf(a, a.length);      // sao chép toàn bộ
int[] b3 = Arrays.copyOf(a, 7);             // [1, 2, 3, 4, 5, 0, 0], dài hơn thì điền mặc định
int[] b4 = Arrays.copyOfRange(a, 1, 3);     // [2, 3], from tính, to không tính

int[] b5 = new int[5];
System.arraycopy(a, 0, b5, 0, a.length);    // nguồn, vị trí nguồn, đích, vị trí đích, số phần tử
```

| Cách | Tạo mảng mới | Ghi chú |
|---|---|---|
| `clone()` | Có | Ngắn nhất |
| `Arrays.copyOf` | Có | Đổi được độ dài, dùng để "mở rộng" mảng |
| `Arrays.copyOfRange` | Có | Lấy một đoạn |
| `System.arraycopy` | Không | Chép vào mảng có sẵn, nhanh, xử lý đúng khi nguồn và đích chồng nhau |

### Sao chép nông

Mọi cách trên đều là **sao chép nông**, tiếng Anh là shallow copy. Với mảng object, chỉ **tham chiếu** được chép, các object bên trong vẫn dùng chung:

```java
StringBuilder[] src = {new StringBuilder("a")};
StringBuilder[] dst = src.clone();
dst[0].append("b");
System.out.println(src[0]);     // ab, vì cùng một object
```

Mảng hai chiều cũng vậy: `m.clone()` tạo mảng ngoài mới nhưng các hàng vẫn dùng chung. Muốn sao chép sâu, phải clone từng hàng:

```java
int[][] copy = new int[m.length][];
for (int i = 0; i < m.length; i++) {
    copy[i] = m[i].clone();
}
```

---

## 2.6 fill, asList và stream

### fill

```java
int[] a = new int[5];
Arrays.fill(a, -1);             // [-1, -1, -1, -1, -1]
Arrays.fill(a, 1, 3, 0);        // [-1, 0, 0, -1, -1]
```

### asList

```java
String[] arr = {"a", "b", "c"};
List<String> list = Arrays.asList(arr);
list.set(0, "z");               // được, và arr[0] cũng thành "z"
list.add("d");                  // UnsupportedOperationException
```

`Arrays.asList` trả về một `List` **kích thước cố định**, dùng chung dữ liệu với mảng gốc. Muốn một `ArrayList` thêm bớt được:

```java
List<String> list2 = new ArrayList<>(Arrays.asList(arr));
```

Bẫy với mảng primitive: `Arrays.asList(new int[]{1, 2})` tạo `List<int[]>` có **một** phần tử là cả mảng, không phải `List<Integer>`.

### stream

```java
int[] a = {3, 1, 2};
int sum = Arrays.stream(a).sum();               // 6
int max = Arrays.stream(a).max().getAsInt();    // 3
double avg = Arrays.stream(a).average().orElse(0);
```

Stream sẽ học kỹ ở phần riêng. Ở đây chỉ cần biết đây là cách viết ngắn cho tổng, max, trung bình.

---

## 2.7 Câu hỏi ôn tập

1. Vì sao `Arrays.toString` không in đúng mảng hai chiều? Dùng method nào thay thế?
2. `x.equals(y)` với hai mảng cùng nội dung trả về gì? Vì sao?
3. `Arrays.sort` có trả về mảng mới không?
4. Làm sao sắp xếp giảm dần một mảng `int[]`?
5. `Arrays.binarySearch` trả về gì khi không tìm thấy? Điều kiện bắt buộc trước khi gọi là gì?
6. Kể bốn cách sao chép mảng. Cách nào không tạo mảng mới?
7. Sao chép nông là gì? Cho ví dụ nó gây lỗi.
8. Vì sao `Arrays.asList(arr).add(x)` ném exception?
9. `Arrays.asList(new int[]{1, 2}).size()` bằng bao nhiêu?
