# 4. Chuỗi

## Mục lục

1. [Chuỗi là mảng ký tự bất biến](#41-chuỗi-là-mảng-ký-tự-bất-biến)
2. [Nối chuỗi trong vòng lặp](#42-nối-chuỗi-trong-vòng-lặp)
3. [Ký tự là số](#43-ký-tự-là-số)
4. [Đếm tần suất bằng mảng 26 phần tử](#44-đếm-tần-suất-bằng-mảng-26-phần-tử)
5. [Các thao tác hay dùng](#45-các-thao-tác-hay-dùng)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Chuỗi là mảng ký tự bất biến

`String` trong Java lưu một mảng ký tự bên trong và **không thể thay đổi**. Mọi method "sửa" chuỗi đều trả về chuỗi mới. Kết quả thật:

```text
s=hello t=HELLO same object? false
after s.concat without assign: hello
```

Gọi `s.concat(" world")` mà không gán lại thì `s` không đổi. Phải viết `s = s.concat(" world")`.

| Thao tác | Độ phức tạp |
|---|---|
| `charAt(i)`, `length()` | `O(1)` |
| `substring`, `concat`, `toUpperCase`, `replace` | `O(n)`, tạo chuỗi mới |
| `equals` | `O(n)` |
| `indexOf`, `contains` | `O(n * m)` trường hợp xấu |

---

## 4.2 Nối chuỗi trong vòng lặp

```java
String s = "";
for (int i = 0; i < n; i++) s += "x";          // mỗi lần tạo chuỗi mới, chép lại toàn bộ

StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) sb.append('x');    // thêm vào bộ đệm, khấu hao O(1)
```

Kết quả thật, đã khởi động JIT:

```text
n=  25000  += :   129 ms   StringBuilder:   1 ms
n=  50000  += :   433 ms   StringBuilder:   1 ms
n= 100000  += :  1227 ms   StringBuilder:   0 ms
```

`+=` trong vòng lặp tốn `1 + 2 + ... + n` lần chép ký tự, tức `O(n^2)`. Đo được tỉ lệ 3,4 rồi 2,8 mỗi khi `n` gấp đôi, nghiêng về bậc hai hơn là tuyến tính. Thời gian thực còn phụ thuộc bộ nhớ đệm và GC nên không đúng 4. `StringBuilder` tăng dung lượng theo tỉ lệ giống `ArrayList`, nên là `O(n)`.

Nối vài chuỗi trên một dòng như `"Hello " + name` thì cứ dùng `+`, trình biên dịch tự tối ưu. Chỉ trong **vòng lặp** mới phải dùng `StringBuilder`.

---

## 4.3 Ký tự là số

`char` là một số nguyên 16 bit. Kết quả thật:

```text
'a' + 1 = 98, (char)('a' + 1) = b, 'c' - 'a' = 2
```

- `c - 'a'` biến chữ thường thành chỉ số từ 0 tới 25.
- `c - '0'` biến ký tự số thành giá trị số, ví dụ `'7' - '0'` là 7.
- `Character.isLetterOrDigit`, `isDigit`, `toLowerCase` để kiểm tra và chuyển đổi.

---

## 4.4 Đếm tần suất bằng mảng 26 phần tử

Chỉ có chữ thường `a` tới `z` thì đếm bằng `int[26]`, nhanh và gọn hơn `HashMap`.

**Anagram**: hai chuỗi có cùng các ký tự với cùng số lần:

```java
int[] count = new int[26];
for (int i = 0; i < a.length(); i++) { count[a.charAt(i) - 'a']++; count[b.charAt(i) - 'a']--; }
for (int c : count) if (c != 0) return false;
return true;
```

**Ký tự đầu tiên không lặp**: đếm một lượt, rồi duyệt lại tìm ký tự có số đếm 1.

Kết quả thật:

```text
listen/silent anagram? true
rat/car anagram? false
first unique in leetcode -> l
```

Cả hai là `O(n)` thời gian, `O(1)` bộ nhớ vì mảng đếm luôn 26 phần tử. Cách khác cho anagram là sắp xếp ký tự rồi so sánh, `O(n log n)`. Kết quả thật của sắp xếp ký tự: `sorted chars -> abcd` từ `dcba`.

Chuỗi có ký tự bất kỳ, ví dụ tiếng Việt có dấu, thì dùng `HashMap<Character, Integer>`, phần 04.

---

## 4.5 Các thao tác hay dùng

Kết quả thật:

```text
reverse via StringBuilder -> desserts
split -> [a, b, , c] join -> x-y-z
```

| Cần | Cách |
|---|---|
| Đảo chuỗi | `new StringBuilder(s).reverse().toString()` |
| Tách theo dấu phân cách | `s.split(",")`, chú ý phần tử rỗng giữa hai dấu phẩy liền nhau |
| Ghép | `String.join("-", list)` |
| Duyệt từng ký tự | `for (char c : s.toCharArray())` hoặc `charAt(i)` |
| Sắp xếp ký tự | `toCharArray()`, `Arrays.sort`, `new String(chars)` |
| So sánh nội dung | `equals`, không dùng `==` |

---

## 4.6 Câu hỏi ôn tập

1. Vì sao `s.concat(" world")` không làm đổi `s`?
2. Vì sao `+=` trong vòng lặp là `O(n^2)`? `StringBuilder` khác gì?
3. Khi nào dùng `+` để nối chuỗi vẫn ổn?
4. `'c' - 'a'` bằng bao nhiêu? Dùng vào việc gì?
5. Kiểm tra anagram bằng mảng 26 phần tử thế nào? Độ phức tạp?
6. Khi nào phải dùng `HashMap` thay cho `int[26]`?
7. `"a,b,,c".split(",")` trả về gì?
