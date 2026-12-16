# 2. List

## Mục lục

1. [Thao tác cơ bản của List](#21-thao-tác-cơ-bản-của-list)
2. [ArrayList bên trong](#22-arraylist-bên-trong)
3. [LinkedList](#23-linkedlist)
4. [Arrays.asList và List.of](#24-arraysaslist-và-listof)
5. [Duyệt list và ConcurrentModificationException](#25-duyệt-list-và-concurrentmodificationexception)
6. [Sắp xếp list](#26-sắp-xếp-list)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Thao tác cơ bản của List

```java
List<String> list = new ArrayList<>();
list.add("An");                 // [An]
list.add("Chi");                // [An, Chi]
list.add(1, "Bình");            // chèn tại vị trí 1: [An, Bình, Chi]
list.get(0);                    // "An"
list.set(0, "Anh");             // thay: [Anh, Bình, Chi]
list.indexOf("Chi");            // 2
list.contains("Bình");          // true
list.remove("Bình");            // xóa theo giá trị
list.remove(0);                 // xóa theo vị trí
list.size();                    // 1
list.subList(0, 1);             // view một đoạn, sửa nó là sửa list gốc
```

Nhắc lại bẫy ở phần 16: với `List<Integer>`, `remove(1)` xóa **vị trí** 1, `remove(Integer.valueOf(1))` xóa **giá trị** 1.

---

## 2.2 ArrayList bên trong

`ArrayList` dùng một **mảng** bên trong, gọi là `elementData`:

```text
size = 3, capacity = 10
[ "An" | "Bình" | "Chi" | null | null | null | null | null | null | null ]
```

| Thao tác | Cách làm | Độ phức tạp |
|---|---|---|
| `get(i)`, `set(i, x)` | Truy cập thẳng mảng | **`O(1)`** |
| `add(x)` ở cuối | Gán vào ô trống | `O(1)` trung bình |
| `add(i, x)` ở giữa | Dời các phần tử phía sau sang phải | **`O(n)`** |
| `remove(i)` | Dời các phần tử phía sau sang trái | `O(n)` |
| `contains(x)`, `indexOf(x)` | Duyệt từng phần tử | `O(n)` |

Khi mảng đầy, `ArrayList` **tạo mảng mới lớn hơn khoảng 1,5 lần** và chép toàn bộ sang:

```text
capacity 10 đầy -> tạo mảng 15 -> chép 10 phần tử -> thêm phần tử mới
```

`new ArrayList<>()` mặc định bắt đầu với mảng rỗng, lần `add` đầu tiên mới cấp dung lượng 10.

Biết trước số lượng thì khai báo dung lượng để tránh chép nhiều lần:

```java
List<Order> orders = new ArrayList<>(10_000);
```

`ArrayList` là lựa chọn **mặc định** cho list: truy cập nhanh, tiết kiệm bộ nhớ, tận dụng tốt bộ nhớ đệm CPU vì dữ liệu nằm liền nhau.

---

## 2.3 LinkedList

`LinkedList` là **danh sách liên kết đôi**: mỗi phần tử là một node trỏ tới node trước và sau.

```text
null <- [An] <-> [Bình] <-> [Chi] -> null
         ^ first                ^ last
```

| Thao tác | `ArrayList` | `LinkedList` |
|---|---|---|
| `get(i)` | `O(1)` | **`O(n)`**, phải đi từng node |
| Thêm, xóa ở đầu | `O(n)` | `O(1)` |
| Thêm, xóa ở cuối | `O(1)` | `O(1)` |
| Thêm, xóa ở giữa khi đã có vị trí qua iterator | `O(n)` | `O(1)` |
| Bộ nhớ mỗi phần tử | Một tham chiếu | Node có ba tham chiếu |

Lý thuyết `LinkedList` nhanh khi chèn giữa, nhưng thực tế phải **tìm tới vị trí** đó mất `O(n)`, và node rải rác trong bộ nhớ làm CPU chậm. Hầu như mọi trường hợp `ArrayList` nhanh hơn.

Cần thêm và lấy ở hai đầu thì dùng **`ArrayDeque`**, xem ghi chú 4. Gần như không có lý do dùng `LinkedList` trong code mới.

---

## 2.4 Arrays.asList và List.of

Ba cách tạo list từ giá trị có sẵn, hành vi khác nhau:

| | `new ArrayList<>(...)` | `Arrays.asList(...)` | `List.of(...)` |
|---|---|---|---|
| `add`, `remove` | Được | **Không** | Không |
| `set` | Được | **Được** | Không |
| Chứa `null` | Được | Được | **Không** |
| Liên kết với mảng gốc | Không | **Có**: sửa mảng thì list đổi | Không |

```java
List<String> fixed = Arrays.asList("a", "b");
fixed.set(0, "z");          // được: [z, b]
fixed.add("c");             // UnsupportedOperationException

String[] arr = {"x", "y"};
List<String> view = Arrays.asList(arr);
arr[0] = "CHANGED";
view.get(0);                // "CHANGED"
```

Cần list sửa được thì bọc lại:

```java
List<String> list = new ArrayList<>(List.of("a", "b"));
```

---

## 2.5 Duyệt list và ConcurrentModificationException

Các cách duyệt:

```java
for (int i = 0; i < list.size(); i++) { list.get(i); }     // theo chỉ số
for (String s : list) { }                                   // for-each, dùng iterator
list.forEach(s -> System.out.println(s));                   // lambda

Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
}
```

**Sửa list trong khi duyệt bằng for-each** gây `ConcurrentModificationException`:

```java
List<Integer> nums = new ArrayList<>(List.of(1, 2, 3, 4));
for (Integer x : nums) {
    if (x == 2) nums.remove(x);         // ConcurrentModificationException
}
```

Iterator ghi nhớ số lần list bị sửa, gọi là `modCount`. Mỗi lần `next()` nó kiểm tra lại, thấy khác là ném lỗi. Cơ chế này gọi là **fail-fast**.

Một bẫy khó hiểu: xóa phần tử **áp chót** lại không ném lỗi, vì vòng lặp kết thúc trước khi kiểm tra. Code chạy "đúng" một cách tình cờ, đừng dựa vào đó.

Cách xóa đúng:

```java
nums.removeIf(x -> x % 2 == 0);             // cách tốt nhất, Java 8

Iterator<Integer> it = nums.iterator();     // dùng remove của iterator
while (it.hasNext()) {
    if (it.next() % 2 == 0) it.remove();
}

for (int i = nums.size() - 1; i >= 0; i--) {    // duyệt ngược theo chỉ số
    if (nums.get(i) % 2 == 0) nums.remove(i);
}
```

Tên gây hiểu nhầm: `ConcurrentModificationException` xảy ra **cả khi chỉ có một thread**.

---

## 2.6 Sắp xếp list

```java
List<String> names = new ArrayList<>(List.of("Chi", "An", "Bình"));
Collections.sort(names);                    // thứ tự tự nhiên, cần Comparable
names.sort(null);                           // tương đương
names.sort(Comparator.reverseOrder());      // giảm dần
```

Sắp xếp object theo tiêu chí bằng `Comparator`:

```java
users.sort(Comparator.comparing(User::getName));
users.sort(Comparator.comparingInt(User::getAge).reversed());
users.sort(Comparator.comparing(User::getCity)
                     .thenComparing(User::getName));
users.sort(Comparator.comparing(User::getEmail, Comparator.nullsLast(Comparator.naturalOrder())));
```

`List.sort` dùng thuật toán **TimSort**: **ổn định**, tức các phần tử bằng nhau giữ nguyên thứ tự ban đầu. Nhờ vậy sắp xếp nhiều lần theo các tiêu chí khác nhau cho kết quả dễ đoán.

Các method khác:

```java
Collections.reverse(list);
Collections.shuffle(list);
Collections.swap(list, 0, 1);
Collections.max(list);
Collections.frequency(list, "An");
int idx = Collections.binarySearch(sortedList, "Bình");    // list phải đã sắp xếp
```

---

## 2.7 Câu hỏi ôn tập

1. `ArrayList` lưu dữ liệu bên trong thế nào? Khi đầy thì sao?
2. Độ phức tạp của `get(i)`, `add` ở cuối, `add(0, x)` với `ArrayList`?
3. Khi nào `LinkedList` tốt hơn `ArrayList`? Thực tế có nên dùng không?
4. `Arrays.asList` và `List.of` khác nhau ở những điểm nào?
5. Vì sao xóa phần tử trong vòng for-each gây `ConcurrentModificationException`?
6. Nêu ba cách xóa phần tử đúng khi duyệt.
7. Sắp xếp `List<User>` theo thành phố rồi theo tên thế nào?
8. Sắp xếp ổn định là gì?
