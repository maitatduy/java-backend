# 3. Overloading và phạm vi biến

## Mục lục

1. [Overloading là gì](#31-overloading-là-gì)
2. [Quy tắc overloading](#32-quy-tắc-overloading)
3. [Java chọn method nào](#33-java-chọn-method-nào)
4. [Overloading gây mơ hồ](#34-overloading-gây-mơ-hồ)
5. [Phạm vi của biến](#35-phạm-vi-của-biến)
6. [Biến cục bộ và field cùng tên](#36-biến-cục-bộ-và-field-cùng-tên)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 Overloading là gì

**Overloading**, tiếng Việt là nạp chồng method, là khai báo **nhiều method cùng tên** trong một class nhưng **khác danh sách tham số**.

```java
static int max(int a, int b)            { return a > b ? a : b; }
static double max(double a, double b)   { return a > b ? a : b; }
static int max(int a, int b, int c)     { return max(max(a, b), c); }

max(3, 7)           // gọi bản int, int
max(2.5, 1.0)       // gọi bản double, double
max(1, 9, 4)        // gọi bản ba tham số
```

Thư viện Java dùng overloading rất nhiều: `System.out.println` có bản cho `int`, `double`, `char`, `String`, `Object`... `Math.abs` có bản cho `int`, `long`, `float`, `double`.

Lợi ích: người dùng chỉ cần nhớ **một tên** cho một ý nghĩa.

---

## 3.2 Quy tắc overloading

Các method overload phải khác nhau ở **danh sách tham số**:

| Khác nhau ở | Hợp lệ? |
|---|---|
| Số lượng tham số | Có |
| Kiểu tham số | Có |
| Thứ tự kiểu tham số | Có, nhưng dễ gây nhầm |
| Chỉ khác kiểu trả về | **Không** |
| Chỉ khác tên tham số | **Không** |
| Chỉ khác access modifier hay `static` | **Không** |

```java
void print(int a, String b)
void print(String b, int a)     // hợp lệ: thứ tự kiểu khác
int print(int a, String b)      // lỗi: chỉ khác kiểu trả về
```

Lý do kiểu trả về không đủ phân biệt: lời gọi `print(1, "x");` bỏ qua kết quả thì Java không biết chọn bản nào.

Overloading xảy ra **lúc biên dịch**, khác với overriding là chọn method **lúc chạy**, sẽ học ở phần Polymorphism.

---

## 3.3 Java chọn method nào

Khi có nhiều bản phù hợp, trình biên dịch tìm theo thứ tự ưu tiên:

| Bước | Cách khớp | Ví dụ với đối số `int` |
|---|---|---|
| 1 | Khớp chính xác | `f(int)` |
| 2 | Nới rộng primitive | `f(long)`, `f(double)` |
| 3 | Boxing | `f(Integer)`, `f(Object)` |
| 4 | Varargs | `f(int...)` |

Trong cùng một bước, Java chọn bản **cụ thể nhất**.

```java
static void f(long x)    { System.out.println("long"); }
static void f(Integer x) { System.out.println("Integer"); }
static void f(int... x)  { System.out.println("varargs"); }

f(5);       // long: nới rộng được ưu tiên hơn boxing
```

```java
static void g(Object o) { System.out.println("Object"); }
static void g(String s) { System.out.println("String"); }

g("hi");    // String, cụ thể hơn Object
g(null);    // String: null hợp với cả hai, String cụ thể hơn
```

Lựa chọn dựa trên **kiểu khai báo** của biến, không phải kiểu thật lúc chạy:

```java
Object o = "hi";
g(o);       // Object
```

---

## 3.4 Overloading gây mơ hồ

Khi hai bản ngang nhau, trình biên dịch báo lỗi `reference to ... is ambiguous`:

```java
static void h(int a, double b) { }
static void h(double a, int b) { }

h(1, 2);    // lỗi: cả hai đều cần nới rộng một tham số
```

```java
static void k(String s) { }
static void k(Integer i) { }

k(null);    // lỗi: không bản nào cụ thể hơn
```

Lời khuyên:

- Không overload hai method có **cùng số tham số** mà kiểu dễ chuyển đổi qua lại.
- Khi ý nghĩa khác nhau, đặt tên khác: `findById`, `findByEmail` rõ hơn hai bản `find`.

---

## 3.5 Phạm vi của biến

**Phạm vi**, tiếng Anh là scope, là vùng code mà biến được dùng. Biến cục bộ sống từ chỗ khai báo tới cuối **khối** `{}` chứa nó.

```java
static void demo(int p) {           // p sống trong toàn method
    int a = 1;                      // a sống từ đây tới cuối method
    if (a > 0) {
        int b = 2;                  // b chỉ sống trong khối if
        System.out.println(a + b);
    }
    System.out.println(b);          // lỗi: cannot find symbol
    for (int i = 0; i < 3; i++) { } // i chỉ sống trong for
}
```

| Loại biến | Phạm vi | Giá trị mặc định |
|---|---|---|
| Biến cục bộ | Trong khối khai báo | **Không có**, phải gán trước khi dùng |
| Tham số | Toàn method | Giá trị đối số |
| Field | Toàn class | Có, như `0`, `null`, `false` |

Không được khai báo hai biến cục bộ trùng tên khi phạm vi chồng nhau:

```java
int x = 1;
if (true) {
    int x = 2;      // lỗi: variable x is already defined
}
```

Nguyên tắc: khai báo biến **gần chỗ dùng nhất** và trong phạm vi **nhỏ nhất** có thể.

---

## 3.6 Biến cục bộ và field cùng tên

Biến cục bộ hoặc tham số được phép trùng tên với **field**. Khi đó tên đó trỏ tới biến cục bộ, field bị **che**, tiếng Anh là shadowing:

```java
public class Counter {
    static int count = 10;

    static void show() {
        int count = 5;
        System.out.println(count);              // 5, biến cục bộ
        System.out.println(Counter.count);      // 10, field static
    }
}
```

Với field của object, dùng `this.` để chỉ field. Đây là mẫu quen thuộc trong constructor và setter:

```java
public void setName(String name) {
    this.name = name;       // field name = tham số name
}
```

Quên `this.` thì câu lệnh `name = name;` chỉ gán tham số cho chính nó, field không đổi. Sẽ học kỹ ở phần Class và Object.

---

## 3.7 Câu hỏi ôn tập

1. Overloading là gì? Cho ví dụ trong thư viện Java.
2. Hai method chỉ khác kiểu trả về có overload được không? Vì sao?
3. Thứ tự ưu tiên khi Java chọn method overload là gì?
4. Có `f(long)` và `f(Integer)`, gọi `f(5)` chạy bản nào?
5. Có `g(Object)` và `g(String)`, gọi `g(null)` chạy bản nào?
6. Khi nào lời gọi overload bị lỗi ambiguous?
7. Biến cục bộ có giá trị mặc định không? Field thì sao?
8. Shadowing là gì? Làm sao truy cập field bị che?
9. Vì sao nên khai báo biến trong phạm vi nhỏ nhất?
