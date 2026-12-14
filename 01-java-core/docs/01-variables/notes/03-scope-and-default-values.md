# 3. Phạm vi và giá trị mặc định

## Mục lục

1. [Phạm vi là gì](#31-phạm-vi-là-gì)
2. [Các mức phạm vi](#32-các-mức-phạm-vi)
3. [Phạm vi lồng nhau](#33-phạm-vi-lồng-nhau)
4. [Không được trùng tên biến cục bộ](#34-không-được-trùng-tên-biến-cục-bộ)
5. [Shadowing và từ khóa this](#35-shadowing-và-từ-khóa-this)
6. [Giá trị mặc định](#36-giá-trị-mặc-định)
7. [Biến cục bộ phải được gán trước khi dùng](#37-biến-cục-bộ-phải-được-gán-trước-khi-dùng)
8. [Câu hỏi ôn tập](#38-câu-hỏi-ôn-tập)

---

## 3.1 Phạm vi là gì

**Phạm vi**, tiếng Anh là scope, là vùng code mà trong đó một biến có thể được nhìn thấy và sử dụng.

Quy tắc cốt lõi trong Java: **một biến chỉ tồn tại bên trong cặp ngoặc nhọn `{ }` gần nhất chứa nó**, tính từ dòng khai báo trở xuống.

```java
void demo() {
    int a = 1;
    if (a > 0) {
        int b = 2;
        System.out.println(a + b);   // hợp lệ: thấy cả a và b
    }
    System.out.println(b);           // lỗi: cannot find symbol
}
```

Biến `b` khai báo trong khối `if`, nên ra khỏi khối đó thì `b` không còn tồn tại.

Phạm vi là khái niệm của **trình biên dịch**, còn vòng đời là khái niệm lúc **chạy**. Với biến cục bộ, hai khái niệm này gần như trùng nhau: hết phạm vi thì vùng nhớ của biến không còn được dùng nữa.

---

## 3.2 Các mức phạm vi

```java
public class ScopeDemo {
    static int a = 1;                    // phạm vi: cả class
    int b = 2;                           // phạm vi: cả class, gắn với object

    void run(int c) {                    // phạm vi: cả method run
        int d = 4;                       // từ dòng này đến hết method
        for (int i = 0; i < 3; i++) {    // i chỉ trong vòng lặp
            int e = i * 2;               // e chỉ trong thân vòng lặp
        }
        // i và e không còn dùng được ở đây
    }
}
```

| Mức phạm vi | Biến | Nhìn thấy ở đâu |
|---|---|---|
| **Class** | Field static `a`, field instance `b` | Mọi method trong class, không phụ thuộc thứ tự khai báo |
| **Method** | Tham số `c` | Toàn bộ thân method |
| **Method, từ dòng khai báo** | Biến cục bộ `d` | Từ dòng khai báo đến hết method |
| **Khối lệnh** | `i`, `e` | Chỉ bên trong khối `for` |

Lưu ý:

- Field có thể được dùng trong method dù field được khai báo **phía dưới** method trong file.
- Biến cục bộ thì **chỉ dùng được sau dòng khai báo**.
- Biến khai báo trong phần khởi tạo của `for` như `int i` chỉ sống trong vòng lặp đó. Muốn dùng giá trị của `i` sau vòng lặp, phải khai báo `i` bên ngoài.

---

## 3.3 Phạm vi lồng nhau

Các phạm vi lồng vào nhau như những chiếc hộp:

```text
Phạm vi class: a, b
└── Phạm vi method run: c, d
    └── Phạm vi khối for: i, e
```

Quy tắc nhìn thấy:

- **Từ trong nhìn ra ngoài được:** code trong vòng lặp thấy `e`, `i`, `d`, `c`, `b`, `a`.
- **Từ ngoài nhìn vào trong thì không:** code trong method nhưng ngoài vòng lặp không thấy `i`, `e`.

Đây là lý do nên khai báo biến **ở phạm vi hẹp nhất có thể**. Biến càng ít chỗ nhìn thấy, càng ít chỗ có thể sửa sai nó.

---

## 3.4 Không được trùng tên biến cục bộ

Khác với C hoặc JavaScript, Java **không cho phép** một biến cục bộ ở khối trong trùng tên với biến cục bộ còn đang có hiệu lực ở khối ngoài.

```java
void demo() {
    int count = 0;
    for (int i = 0; i < 3; i++) {
        int count = i;      // lỗi: variable count is already defined
    }
}
```

Nhưng hai khối **ngang hàng** thì được dùng cùng tên, vì phạm vi của chúng không chồng lên nhau:

```java
for (int i = 0; i < 3; i++) { }
for (int i = 0; i < 5; i++) { }   // hợp lệ: i của vòng trước đã hết phạm vi
```

Quy định này giúp tránh một loại lỗi rất khó phát hiện: tưởng đang sửa biến bên ngoài nhưng thực ra đang sửa một biến khác cùng tên.

---

## 3.5 Shadowing và từ khóa this

**Shadowing**, hay che biến, xảy ra khi một biến cục bộ hoặc tham số **trùng tên với một field**. Trong phạm vi đó, tên biến sẽ chỉ biến cục bộ, field bị "che" đi. Java cho phép điều này.

```java
public class Account {
    String owner;

    Account(String owner) {
        owner = owner;          // sai: gán tham số cho chính nó, field vẫn null
    }
}
```

Đoạn code trên biên dịch được nhưng có lỗi logic: cả hai `owner` đều chỉ tham số, field `owner` không được gán và vẫn là `null`.

Cách sửa là dùng từ khóa **`this`**, tham chiếu tới object hiện tại:

```java
public class Account {
    String owner;

    Account(String owner) {
        this.owner = owner;     // this.owner là field, owner là tham số
    }
}
```

Đây là cách viết chuẩn và rất phổ biến trong constructor và setter. Đặt tên tham số trùng tên field kèm `this` giúp code rõ ràng hơn so với đặt tên khác như `o` hay `ownerName`.

Với field static bị che, dùng tên class: `Account.count`.

---

## 3.6 Giá trị mặc định

Field, tức biến instance và biến static, **tự động có giá trị mặc định** nếu không được gán:

| Kiểu | Giá trị mặc định |
|---|---|
| `byte`, `short`, `int` | `0` |
| `long` | `0L` |
| `float` | `0.0f` |
| `double` | `0.0` |
| `char` | `'\u0000'`, ký tự có mã 0 |
| `boolean` | `false` |
| Mọi kiểu tham chiếu: `String`, mảng, object | `null` |

Ví dụ:

```java
public class Config {
    int port;           // 0
    boolean debug;      // false
    String host;        // null
}
```

Lý do field có giá trị mặc định: khi JVM cấp phát vùng nhớ cho object trên Heap, toàn bộ vùng nhớ được đặt về 0 trước. Mọi bit bằng 0 tương ứng với `0`, `false` hoặc `null` tùy kiểu.

Cần cẩn thận với giá trị mặc định `null`: gọi method trên một field `String` chưa được gán, như `host.length()`, sẽ gây `NullPointerException` lúc chạy. Nên khởi tạo field rõ ràng thay vì dựa vào giá trị mặc định.

---

## 3.7 Biến cục bộ phải được gán trước khi dùng

Biến cục bộ **không có giá trị mặc định**. Trình biên dịch kiểm tra rằng biến chắc chắn đã được gán trước khi được đọc, quy tắc này gọi là **definite assignment**.

```java
int x;
System.out.println(x);   // lỗi: variable x might not have been initialized
```

Trình biên dịch phân tích mọi nhánh rẽ:

```java
int discount;
if (isMember) {
    discount = 10;
}
System.out.println(discount);   // lỗi: nhánh isMember sai thì discount chưa được gán
```

Sửa bằng cách đảm bảo mọi nhánh đều gán:

```java
int discount;
if (isMember) {
    discount = 10;
} else {
    discount = 0;
}
System.out.println(discount);   // hợp lệ
```

Vì sao biến cục bộ không có mặc định như field? Vì quên gán biến cục bộ gần như luôn là lỗi của lập trình viên. Bắt lỗi này ở compile time an toàn hơn nhiều so với để chương trình chạy với một giá trị 0 vô nghĩa.

---

## 3.8 Câu hỏi ôn tập

1. Phạm vi của một biến cục bộ bắt đầu và kết thúc ở đâu?
2. Biến `i` khai báo trong `for` có dùng được sau vòng lặp không?
3. Vì sao đoạn code khai báo `int count` trong vòng lặp ở mục 3.4 bị lỗi, còn hai vòng `for` cùng dùng `i` thì không?
4. Shadowing là gì? Vì sao `owner = owner;` trong constructor không gán được field?
5. Field `String name` chưa gán có giá trị gì? Biến cục bộ `String name` chưa gán thì sao?
6. Vì sao field có giá trị mặc định còn biến cục bộ thì không?
7. Viết một ví dụ trình biên dịch báo `might not have been initialized` dù biến đã được gán trong một nhánh `if`.
