# 2. Tham số và truyền tham trị

## Mục lục

1. [Tham số và đối số](#21-tham-số-và-đối-số)
2. [Java luôn truyền tham trị](#22-java-luôn-truyền-tham-trị)
3. [Truyền primitive](#23-truyền-primitive)
4. [Truyền tham chiếu tới object](#24-truyền-tham-chiếu-tới-object)
5. [Tham số final](#25-tham-số-final)
6. [Varargs](#26-varargs)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Tham số và đối số

```java
static int add(int a, int b) {     // a, b là tham số
    return a + b;
}

add(3, x + 1);                     // 3 và x + 1 là đối số
```

| Thuật ngữ | Tiếng Anh | Ở đâu |
|---|---|---|
| Tham số | Parameter | Trong khai báo method, là biến cục bộ của method |
| Đối số | Argument | Giá trị thật truyền vào khi gọi |

Tham số là biến cục bộ: chỉ tồn tại trong method, được tạo khi gọi và mất khi method kết thúc.

---

## 2.2 Java luôn truyền tham trị

Java chỉ có **một** cách truyền: **truyền tham trị**, tiếng Anh là pass by value. Khi gọi method, giá trị của đối số được **sao chép** vào tham số.

Điều gây nhầm lẫn là "giá trị" của biến tham chiếu chính là **địa chỉ** của object. Vì vậy:

| Loại biến | Giá trị được sao chép | Hệ quả |
|---|---|---|
| Primitive | Con số, ký tự, boolean | Method không đổi được biến của bên gọi |
| Tham chiếu | Địa chỉ tới object | Method sửa được **nội dung** object, nhưng không đổi được biến của bên gọi trỏ sang object khác |

Java **không có** truyền tham chiếu, tiếng Anh là pass by reference, như `ref` trong C# hay `&` trong C++.

---

## 2.3 Truyền primitive

```java
static void addTen(int x) {
    x = x + 10;
    System.out.println("trong method: " + x);   // 15
}

int n = 5;
addTen(n);
System.out.println("bên ngoài: " + n);          // 5
```

```text
main frame       addTen frame
n = 5     -----> x = 5  (bản sao)
                 x = 15 (chỉ đổi bản sao)
```

Muốn bên gọi nhận giá trị mới, **trả về** kết quả và gán lại:

```java
static int addTen(int x) { return x + 10; }
n = addTen(n);
```

---

## 2.4 Truyền tham chiếu tới object

### Sửa nội dung object: bên gọi thấy

```java
static void rename(StringBuilder sb) {
    sb.append(" Nguyễn");
}

StringBuilder name = new StringBuilder("An");
rename(name);
System.out.println(name);       // An Nguyễn
```

```text
main frame          heap
name  ----------+
                +--->  StringBuilder "An Nguyễn"
rename frame    |
sb    ----------+      (cùng một object)
```

Mảng cũng vậy: method sửa `a[0]` thì bên gọi thấy thay đổi.

### Gán tham số sang object khác: bên gọi không thấy

```java
static void replace(StringBuilder sb) {
    sb = new StringBuilder("Bình");     // sb trỏ sang object mới
    sb.append("!");
}

replace(name);
System.out.println(name);       // vẫn là An Nguyễn
```

Đây chính là bằng chứng Java truyền tham trị: nếu là truyền tham chiếu thật, `name` đã đổi thành `Bình!`.

### Với String và wrapper

`String`, `Integer` là bất biến nên không có method nào sửa được nội dung. Method nhận `String` **không bao giờ** làm thay đổi chuỗi của bên gọi:

```java
static void upper(String s) {
    s = s.toUpperCase();        // chỉ đổi biến cục bộ s
}
```

### Câu hỏi phỏng vấn kinh điển: hoán đổi

```java
static void swap(int a, int b) {
    int t = a; a = b; b = t;    // chỉ đổi bản sao
}
```

Method `swap` kiểu này **không thể** viết được trong Java với biến primitive hay biến tham chiếu. Chỉ hoán đổi được **phần tử bên trong** mảng hoặc object:

```java
static void swap(int[] arr, int i, int j) {
    int t = arr[i]; arr[i] = arr[j]; arr[j] = t;
}
```

---

## 2.5 Tham số final

```java
static double area(final double r) {
    r = 2;                      // lỗi: cannot assign a value to final variable r
    return Math.PI * r * r;
}
```

- `final` ngăn **gán lại** tham số trong method.
- Với tham số tham chiếu, `final` không ngăn sửa nội dung object: `final List<String> list` vẫn gọi được `list.add`.
- Nhiều team coi gán lại tham số là thói quen xấu, vì làm khó đọc code. Có thể bật cảnh báo trong IDE thay vì viết `final` khắp nơi.

---

## 2.6 Varargs

**Varargs**, viết tắt của variable arguments, có từ Java 5, cho phép method nhận **số lượng đối số thay đổi**:

```java
static int sum(int... nums) {       // nums là int[]
    int total = 0;
    for (int n : nums) total += n;
    return total;
}

sum()                   // 0, nums là mảng rỗng
sum(5)                  // 5
sum(1, 2, 3)            // 6
sum(new int[]{1, 2})    // 3, truyền mảng cũng được
```

Quy tắc:

- Bên trong method, tham số varargs là **mảng**.
- Mỗi method chỉ có **một** varargs và phải là tham số **cuối cùng**:

```java
static void log(String level, Object... args)     // đúng
static void bad(int... a, String s)               // lỗi
```

- Không truyền đối số nào thì được mảng rỗng, không phải `null`.

Các method quen thuộc dùng varargs: `String.format(String, Object...)`, `List.of(E...)`, `Arrays.asList(T...)`, `printf`.

---

## 2.7 Câu hỏi ôn tập

1. Tham số và đối số khác nhau thế nào?
2. Java truyền tham trị hay tham chiếu? Giải thích với biến tham chiếu.
3. Method nhận `int x` và gán `x = 10`, bên gọi có thấy không?
4. Method nhận `int[] a` và gán `a[0] = 10`, bên gọi có thấy không? Gán `a = new int[2]` thì sao?
5. Vì sao không viết được method `swap(int a, int b)` hoán đổi hai biến của bên gọi?
6. Method nhận `String s` có làm đổi chuỗi của bên gọi được không?
7. `final List<String> list` có gọi được `list.add` không?
8. Varargs bên trong method có kiểu gì? Gọi không có đối số thì được gì?
9. Vì sao varargs phải là tham số cuối cùng?
