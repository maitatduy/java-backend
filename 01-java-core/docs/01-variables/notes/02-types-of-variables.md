# 2. Các loại biến

## Mục lục

1. [Tổng quan](#21-tổng-quan)
2. [Biến cục bộ](#22-biến-cục-bộ)
3. [Tham số](#23-tham-số)
4. [Biến instance](#24-biến-instance)
5. [Biến static](#25-biến-static)
6. [So sánh ba loại biến](#26-so-sánh-ba-loại-biến)
7. [Biến nằm ở đâu trong bộ nhớ](#27-biến-nằm-ở-đâu-trong-bộ-nhớ)
8. [Chọn loại biến nào](#28-chọn-loại-biến-nào)
9. [Câu hỏi ôn tập](#29-câu-hỏi-ôn-tập)

---

## 2.1 Tổng quan

Java phân loại biến theo **vị trí khai báo**. Vị trí này quyết định biến thuộc về ai, sống bao lâu và nằm ở đâu trong bộ nhớ.

```java
public class Student {
    static int count = 0;          // biến static
    String name;                   // biến instance

    void study(int hours) {        // hours là tham số
        int score = hours * 10;    // biến cục bộ
    }
}
```

| Loại | Khai báo ở đâu | Có từ khóa static |
|---|---|---|
| **Biến cục bộ** | Bên trong method, constructor hoặc khối lệnh | Không |
| **Tham số** | Trong phần khai báo method hoặc constructor | Không |
| **Biến instance** | Trong class, bên ngoài mọi method | Không |
| **Biến static** | Trong class, bên ngoài mọi method | Có |

Tham số về bản chất là một dạng biến cục bộ đặc biệt, nên thường chỉ chia làm **ba loại**: cục bộ, instance và static. Biến instance và biến static còn được gọi chung là **field**.

---

## 2.2 Biến cục bộ

**Biến cục bộ**, tiếng Anh là local variable, được khai báo bên trong một method, constructor hoặc một khối lệnh như `if`, `for`, `while`.

```java
void printTotal() {
    int total = 0;                    // cục bộ của method
    for (int i = 1; i <= 3; i++) {    // i cục bộ của vòng lặp
        total += i;
    }
    System.out.println(total);
}
```

Đặc điểm:

- **Phạm vi hẹp:** chỉ dùng được từ dòng khai báo đến hết khối chứa nó.
- **Vòng đời ngắn:** được tạo khi chương trình chạy tới dòng khai báo, biến mất khi khối kết thúc.
- **Không có giá trị mặc định:** phải gán giá trị trước khi đọc, nếu không sẽ lỗi biên dịch.
- **Không dùng được access modifier:** không thể viết `private int x;` bên trong method. Chỉ được dùng `final`.
- **An toàn với đa luồng:** mỗi thread có stack riêng, nên biến cục bộ không bao giờ bị thread khác đụng tới.

---

## 2.3 Tham số

**Tham số**, tiếng Anh là parameter, là biến nhận giá trị từ nơi gọi method.

```java
int add(int a, int b) {    // a và b là tham số
    return a + b;
}

int result = add(3, 5);    // 3 và 5 là đối số
```

- **Tham số** là biến khai báo trong định nghĩa method: `a`, `b`.
- **Đối số**, tiếng Anh là argument, là giá trị thực tế truyền vào khi gọi: `3`, `5`.

Tham số hoạt động như biến cục bộ: phạm vi là toàn bộ thân method, nằm trên stack và biến mất khi method kết thúc. Khác biệt duy nhất là tham số **luôn có giá trị** ngay khi method bắt đầu, vì giá trị được sao chép từ đối số.

Java luôn **truyền tham trị**: tham số nhận một bản sao giá trị của đối số. Gán lại tham số bên trong method không làm thay đổi biến bên ngoài. Chi tiết đã có trong ghi chú bộ nhớ của phần 00-introduction.

---

## 2.4 Biến instance

**Biến instance**, còn gọi là instance field, khai báo trong class, bên ngoài method và **không có** từ khóa `static`.

```java
public class Student {
    String name;
    int age;
}

Student a = new Student();
a.name = "An";

Student b = new Student();
b.name = "Binh";

System.out.println(a.name);   // An
System.out.println(b.name);   // Binh
```

Đặc điểm:

- **Mỗi object có một bản riêng.** Sửa `a.name` không ảnh hưởng `b.name`.
- **Vòng đời theo object:** được tạo khi gọi `new`, mất đi khi object bị Garbage Collector thu hồi.
- **Có giá trị mặc định** nếu không gán: số là 0, `boolean` là `false`, tham chiếu là `null`.
- **Dùng được access modifier:** `private`, `protected`, `public` hoặc mặc định. Trong thực tế field thường để `private` và truy cập qua getter, setter để đảm bảo đóng gói.
- **Truy cập qua object:** `a.name`, hoặc trong class dùng trực tiếp `name` hay `this.name`.
- **Không dùng được trong method static** nếu không có object cụ thể, vì method static không gắn với object nào.

---

## 2.5 Biến static

**Biến static**, còn gọi là class variable, khai báo trong class với từ khóa `static`.

```java
public class Student {
    static int count = 0;
    String name;

    Student(String name) {
        this.name = name;
        count++;              // mọi object cùng tăng một biến
    }
}

new Student("An");
new Student("Binh");
System.out.println(Student.count);   // 2
```

Đặc điểm:

- **Thuộc về class, không thuộc về object.** Dù tạo bao nhiêu object, chỉ có **một bản duy nhất**.
- **Vòng đời theo class:** được tạo và gán giá trị khi class được nạp và khởi tạo, tồn tại đến khi class bị gỡ khỏi JVM, thường là đến khi chương trình kết thúc.
- **Có giá trị mặc định** giống biến instance.
- **Truy cập qua tên class:** `Student.count`. Java cho phép viết `a.count` qua object nhưng cách này gây hiểu lầm, IDE sẽ cảnh báo.
- **Dùng được trong cả method static và method thường.**

Biến static dùng chung nên cần cẩn thận:

- Biến static có thể sửa được là **trạng thái toàn cục**, khiến code khó kiểm thử và dễ lỗi khi nhiều thread cùng sửa.
- Cách dùng phổ biến và an toàn nhất là **hằng số** `static final`, sẽ học ở ghi chú số 4.

---

## 2.6 So sánh ba loại biến

| Tiêu chí | Cục bộ | Instance | Static |
|---|---|---|---|
| **Vị trí khai báo** | Trong method, khối lệnh | Trong class, ngoài method | Trong class, ngoài method, có `static` |
| **Thuộc về** | Một lần gọi method | Từng object | Class |
| **Số bản sao** | Mỗi lần gọi một bản | Mỗi object một bản | Một bản duy nhất |
| **Vòng đời** | Đến hết khối | Đến khi object bị thu hồi | Đến khi class bị gỡ |
| **Giá trị mặc định** | Không có | Có | Có |
| **Access modifier** | Không | Có | Có |
| **Cách truy cập** | Trực tiếp theo tên | `object.field` | `ClassName.field` |
| **Nơi lưu** | Stack | Heap, bên trong object | Cùng dữ liệu của class |

---

## 2.7 Biến nằm ở đâu trong bộ nhớ

Liên hệ với kiến thức JVM ở phần 00-introduction:

- **Biến cục bộ và tham số** nằm trong **stack frame** của method trên JVM Stack. Nếu là kiểu primitive, giá trị nằm luôn trong frame. Nếu là kiểu tham chiếu, frame chỉ giữ địa chỉ, object thật nằm trên Heap.
- **Biến instance** nằm **bên trong object trên Heap**, kể cả khi kiểu của nó là primitive như `int`.
- **Biến static** gắn với class. Theo đặc tả JVM, chúng thuộc Method Area. Trong HotSpot từ Java 8, giá trị biến static được lưu trong object `Class` đại diện cho class đó, và object này nằm trên Heap.

```java
public class Demo {
    static int total = 0;          // gắn với class Demo
    int value = 5;                 // trong mỗi object Demo trên Heap

    void run() {
        int x = 10;                // trong stack frame của run
        Demo other = new Demo();   // other trên stack, object trên Heap
    }
}
```

---

## 2.8 Chọn loại biến nào

Nguyên tắc chung: **chọn phạm vi hẹp nhất có thể**.

| Tình huống | Chọn |
|---|---|
| Giá trị tạm chỉ dùng trong một method | Biến cục bộ |
| Dữ liệu mô tả trạng thái riêng của từng object | Biến instance |
| Giá trị không đổi, dùng chung cho cả class | Hằng số `static final` |
| Dữ liệu dùng chung có thể thay đổi | Hạn chế dùng biến static, cân nhắc thiết kế lại |

Lỗi hay gặp ở người mới: biến mọi thứ thành biến static để "gọi được từ `main`". Cách đúng là tạo object và dùng biến instance, hoặc truyền dữ liệu qua tham số.

---

## 2.9 Câu hỏi ôn tập

1. Java có mấy loại biến? Dựa vào đâu để phân loại?
2. Phân biệt tham số và đối số.
3. Tạo ba object `Student`, biến `name` có mấy bản? Biến `static count` có mấy bản?
4. Vì sao không dùng được biến instance trực tiếp trong method `main`?
5. Biến instance kiểu `int` nằm trên Stack hay Heap?
6. Vì sao nên truy cập biến static qua tên class thay vì qua object?
7. Vì sao biến static có thể sửa được bị coi là rủi ro?
