# 2. Field và method của object

## Mục lục

1. [Khai báo class](#21-khai-báo-class)
2. [Tạo object bằng new](#22-tạo-object-bằng-new)
3. [Field và giá trị mặc định](#23-field-và-giá-trị-mặc-định)
4. [Method của object](#24-method-của-object)
5. [Từ khóa this](#25-từ-khóa-this)
6. [Object trong bộ nhớ](#26-object-trong-bộ-nhớ)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Khai báo class

```java
package com.backend.javacore.classes.theory;

public class Student {
    // field
    String name;
    int age;
    double gpa;

    // method
    void study(int hours) {
        gpa += hours * 0.01;
    }

    String describe() {
        return name + ", " + age + " tuổi, GPA " + gpa;
    }
}
```

Quy tắc:

- Tên class là danh từ, viết **PascalCase**: `Student`, `BankAccount`, `OrderItem`.
- Mỗi file `.java` chứa **tối đa một** class `public`, và tên file phải trùng tên class đó: `Student.java`.
- Một file có thể chứa thêm class không `public`, nhưng nên mỗi class một file.
- Thứ tự thường gặp trong class: hằng số, field, constructor, method.

---

## 2.2 Tạo object bằng new

```java
Student an = new Student();
```

Câu lệnh này làm ba việc:

| Phần | Việc |
|---|---|
| `Student an` | Khai báo biến tham chiếu `an` kiểu `Student` trên stack |
| `new Student()` | Cấp phát object trên heap, gán field về mặc định, chạy constructor |
| `=` | Gán địa chỉ object cho biến `an` |

Truy cập field và gọi method bằng dấu chấm:

```java
an.name = "An";
an.age = 20;
an.study(5);
System.out.println(an.describe());      // An, 20 tuổi, GPA 0.05
```

Có thể dùng `var` khi kiểu đã rõ ở vế phải:

```java
var binh = new Student();
```

---

## 2.3 Field và giá trị mặc định

**Field**, còn gọi là biến instance, là biến khai báo trong class nhưng ngoài mọi method. Mỗi object có **bản riêng** của mỗi field.

Khác biến cục bộ, field **luôn có giá trị mặc định**:

| Kiểu | Mặc định |
|---|---|
| Số nguyên, số thực | `0`, `0.0` |
| `boolean` | `false` |
| `char` | `'\u0000'` |
| Kiểu tham chiếu | `null` |

```java
Student s = new Student();
System.out.println(s.name);         // null
System.out.println(s.age);          // 0
System.out.println(s.name.length());    // NullPointerException
```

Có thể gán giá trị ban đầu ngay tại khai báo:

```java
class Student {
    String name = "Chưa đặt tên";
    int age = 18;
    List<String> courses = new ArrayList<>();
}
```

So sánh các loại biến:

| | Biến cục bộ | Field | Field `static` |
|---|---|---|---|
| Khai báo ở | Trong method | Trong class | Trong class, có `static` |
| Thuộc về | Một lần gọi method | Từng object | Class, dùng chung |
| Mặc định | Không có | Có | Có |
| Nằm ở | Stack | Heap, trong object | Vùng nhớ của class |

Field `static` sẽ học ở phần 14-static-and-final.

---

## 2.4 Method của object

Method không `static` gọi là **instance method**. Nó chạy **trên một object cụ thể** và đọc ghi được field của object đó:

```java
class Counter {
    int value;

    void increase() { value++; }
    int get() { return value; }
}

Counter a = new Counter();
Counter b = new Counter();
a.increase();
a.increase();
b.increase();
System.out.println(a.get() + " " + b.get());    // 2 1
```

Cùng method `increase`, nhưng mỗi object thay đổi `value` của riêng mình.

Instance method gọi được method khác cùng class trực tiếp mà không cần ghi object:

```java
void reset() {
    value = 0;
    increase();         // tương đương this.increase()
}
```

---

## 2.5 Từ khóa this

`this` là tham chiếu tới **object hiện tại**, tức object đang chạy method.

### Phân biệt field và tham số trùng tên

```java
class Student {
    String name;

    void setName(String name) {
        this.name = name;       // field name = tham số name
    }
}
```

Không có `this.`, câu lệnh `name = name;` chỉ gán tham số cho chính nó.

### Các cách dùng khác

| Cách dùng | Ví dụ |
|---|---|
| Truy cập field | `this.name` |
| Gọi method khác | `this.validate()` |
| Truyền object hiện tại đi nơi khác | `registry.add(this)` |
| Trả về chính object để gọi nối tiếp | `return this;` |
| Gọi constructor khác | `this(name, 0)`, xem [ghi chú 3](03-constructors.md#35-gọi-constructor-khác-bằng-this) |

Gọi nối tiếp, tiếng Anh là method chaining:

```java
class Builder {
    String text = "";
    Builder add(String s) { text += s; return this; }
}
new Builder().add("a").add("b");
```

`this` **không** dùng được trong method `static`, vì method `static` không chạy trên object nào.

---

## 2.6 Object trong bộ nhớ

```java
Student an = new Student();
an.name = "An";
an.age = 20;
```

```text
stack                   heap
+-------+              +---------------------+
| an  --+------------> | Student             |
+-------+              |  name --+           |
                       |  age = 20           |
                       +---------|-----------+
                                 v
                          String "An"
```

- Biến `an` trên stack chỉ chứa **địa chỉ**.
- Object nằm trên **heap**, chứa giá trị của các field.
- Field kiểu tham chiếu như `name` lại chứa địa chỉ tới object khác.
- Code của method **không** nằm trong từng object. Mọi object dùng chung code method của class, chỉ có dữ liệu field là riêng.

---

## 2.7 Câu hỏi ôn tập

1. Quy tắc đặt tên class và tên file trong Java là gì?
2. Câu lệnh `Student s = new Student();` làm những việc gì?
3. Field `String` và `int` chưa gán có giá trị gì? Biến cục bộ thì sao?
4. Hai object cùng class có dùng chung giá trị field không?
5. `this` là gì? Nêu ba cách dùng.
6. Vì sao `name = name;` trong setter không làm đổi field?
7. Vì sao không dùng `this` được trong method `static`?
8. Code của method có được sao chép vào từng object không?
