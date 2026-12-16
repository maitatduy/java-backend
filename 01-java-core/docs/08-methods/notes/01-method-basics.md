# 1. Cơ bản về method

## Mục lục

1. [Method là gì](#11-method-là-gì)
2. [Cú pháp khai báo](#12-cú-pháp-khai-báo)
3. [Giá trị trả về và return](#13-giá-trị-trả-về-và-return)
4. [Gọi method](#14-gọi-method)
5. [Method static và method của object](#15-method-static-và-method-của-object)
6. [Quy tắc đặt tên](#16-quy-tắc-đặt-tên)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Method là gì

**Method** là một khối code có tên, nhận dữ liệu vào, xử lý và có thể trả kết quả ra. Các ngôn ngữ khác gọi là hàm, tiếng Anh là function. Trong Java mọi method đều nằm trong một class.

```java
public class Calculator {
    static int add(int a, int b) {
        return a + b;
    }

    public static void main(String[] args) {
        int sum = add(3, 4);        // 7
        System.out.println(sum);
    }
}
```

Lợi ích của method:

| Lợi ích | Giải thích |
|---|---|
| Tái sử dụng | Viết một lần, gọi nhiều nơi |
| Dễ đọc | Tên method mô tả việc nó làm, `main` ngắn gọn như mục lục |
| Dễ sửa | Sửa logic ở một chỗ thay vì nhiều chỗ |
| Dễ kiểm thử | Test riêng từng method với JUnit |
| Chia nhỏ bài toán | Bài toán lớn thành nhiều bước nhỏ |

Nguyên tắc DRY, viết tắt của Don't Repeat Yourself: khi thấy cùng một đoạn code xuất hiện lần thứ hai, hãy tách thành method.

---

## 1.2 Cú pháp khai báo

```java
public static double average(int[] scores) {
    // thân method
}
```

| Thành phần | Ví dụ | Ý nghĩa |
|---|---|---|
| Access modifier | `public` | Ai được gọi, học ở phần Encapsulation |
| Từ khóa khác | `static` | Thuộc class, không cần object |
| Kiểu trả về | `double` | Kiểu của kết quả, `void` nếu không trả gì |
| Tên | `average` | Động từ, camelCase |
| Danh sách tham số | `int[] scores` | Dữ liệu đầu vào, có thể rỗng |
| Thân | `{ ... }` | Code thực thi |

**Chữ ký method**, tiếng Anh là method signature, gồm **tên và danh sách kiểu tham số**. Kiểu trả về và tên tham số **không** thuộc chữ ký. Trong một class không được có hai method cùng chữ ký.

```java
int area(int w, int h)
int area(int width, int height)     // lỗi: trùng chữ ký, chỉ khác tên tham số
long area(int w, int h)             // lỗi: chỉ khác kiểu trả về
```

---

## 1.3 Giá trị trả về và return

### Method có kiểu trả về

Mọi nhánh đều phải `return` một giá trị đúng kiểu:

```java
static String grade(int score) {
    if (score >= 8) return "Giỏi";
    if (score >= 5) return "Đạt";
    return "Chưa đạt";              // thiếu dòng này: lỗi missing return statement
}
```

Giá trị trả về được tự nới rộng kiểu nếu cần: method trả về `double` có thể `return 5;`. Chiều ngược lại cần ép kiểu.

### Method void

Không trả về gì. Có thể dùng `return;` không kèm giá trị để **thoát sớm**:

```java
static void printPositive(int x) {
    if (x <= 0) return;             // thoát sớm, gọi là guard clause
    System.out.println(x);
}
```

### return kết thúc method ngay

Code sau `return` trong cùng khối không bao giờ chạy và gây lỗi biên dịch `unreachable statement`:

```java
return x;
System.out.println("không tới");    // lỗi biên dịch
```

### Trả về nhiều giá trị

Java chỉ trả về **một** giá trị. Muốn trả nhiều giá trị, gom vào mảng, object hoặc `record`:

```java
record MinMax(int min, int max) { }

static MinMax minMax(int[] a) { ... }
```

---

## 1.4 Gọi method

```java
int s = add(3, 4);              // dùng kết quả
add(3, 4);                      // gọi mà bỏ kết quả, hợp lệ
System.out.println(add(1, add(2, 3)));      // lồng nhau: 6
```

Khi gọi method, Java:

1. Tính giá trị các đối số **từ trái sang phải**.
2. Tạo một **stack frame** mới chứa tham số và biến cục bộ của method.
3. Chạy thân method.
4. Khi gặp `return` hoặc hết thân method, xóa stack frame và trả kết quả về chỗ gọi.

```text
stack
+------------------+
| add: a=3, b=4    |   <- frame đang chạy, xóa khi return
+------------------+
| main: args, sum  |
+------------------+
```

Đối số phải khớp số lượng, thứ tự và kiểu với tham số. Kiểu nhỏ được tự nới rộng: gọi `add(int, int)` bằng `byte` được, gọi bằng `long` thì lỗi.

---

## 1.5 Method static và method của object

| | Method `static` | Method của object |
|---|---|---|
| Thuộc về | Class | Từng object |
| Gọi | `Math.max(1, 2)`, `ClassName.method()` | `name.length()`, `obj.method()` |
| Dùng field của object | Không | Có |
| Ví dụ | `Integer.parseInt`, `Arrays.sort` | `String.toUpperCase`, `list.add` |

```java
public class Demo {
    static int square(int x) { return x * x; }
    int counter = 0;
    void increase() { counter++; }

    public static void main(String[] args) {
        square(5);                  // gọi trực tiếp trong cùng class
        increase();                 // lỗi: non-static method cannot be referenced from a static context
        new Demo().increase();      // đúng: tạo object trước
    }
}
```

Ở các phần đầu, mọi method viết trong cùng class với `main` nên khai báo `static`. Method của object sẽ học kỹ ở phần Class và Object.

---

## 1.6 Quy tắc đặt tên

- Dùng **động từ** hoặc cụm động từ: `calculateTotal`, `sendEmail`, `isValid`.
- camelCase, bắt đầu bằng chữ thường.
- Method trả về `boolean` bắt đầu bằng `is`, `has`, `can`: `isEmpty`, `hasPermission`.
- Getter và setter: `getName`, `setName`.
- Tên nói rõ **làm gì**, không nói **làm thế nào**: `findUserByEmail` tốt hơn `loopUsersAndCompare`.

---

## 1.7 Câu hỏi ôn tập

1. Nêu bốn lợi ích của việc tách code thành method.
2. Chữ ký method gồm những gì? Kiểu trả về có thuộc chữ ký không?
3. Vì sao method sau lỗi biên dịch: `int f(int x) { if (x > 0) return 1; }`?
4. `return;` trong method `void` dùng để làm gì?
5. Làm sao để một method trả về hai giá trị?
6. Khi gọi method, stack frame được tạo và xóa lúc nào?
7. Vì sao gọi method không `static` từ `main` bị lỗi?
8. Đặt tên cho method kiểm tra một số có phải số nguyên tố.
