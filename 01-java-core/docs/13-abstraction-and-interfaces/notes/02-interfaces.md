# 2. Interface

## Mục lục

1. [Interface là gì](#21-interface-là-gì)
2. [Khai báo và implements](#22-khai-báo-và-implements)
3. [Quy tắc ngầm định](#23-quy-tắc-ngầm-định)
4. [Cài đặt nhiều interface](#24-cài-đặt-nhiều-interface)
5. [Interface kế thừa interface](#25-interface-kế-thừa-interface)
6. [Interface là một kiểu](#26-interface-là-một-kiểu)
7. [Câu hỏi ôn tập](#27-câu-hỏi-ôn-tập)

---

## 2.1 Interface là gì

**Interface** là một **bản hợp đồng**: liệt kê những method mà class phải có, không quan tâm class đó là gì.

- Abstract class trả lời câu hỏi "**là** gì": `Dog` là một `Animal`.
- Interface trả lời câu hỏi "**làm được** gì": `Dog` có thể `Comparable`, có thể `Serializable`.

Tên interface thường là tính từ kết thúc bằng `-able` như `Runnable`, `Comparable`, `Closeable`, hoặc danh từ chỉ vai trò như `List`, `Repository`, `PaymentGateway`.

---

## 2.2 Khai báo và implements

```java
public interface Payable {
    double getAmount();
    void pay();
}

public class Invoice implements Payable {
    private final double amount;
    public Invoice(double amount) { this.amount = amount; }

    @Override public double getAmount() { return amount; }
    @Override public void pay() { System.out.println("Thanh toán hóa đơn " + amount); }
}

public class Salary implements Payable {
    @Override public double getAmount() { return 15_000_000; }
    @Override public void pay() { System.out.println("Trả lương"); }
}
```

Class dùng `implements` để cài đặt interface, và phải cài đặt **mọi** abstract method của interface, nếu không thì class phải là `abstract`.

```java
List<Payable> bills = List.of(new Invoice(500_000), new Salary());
double total = 0;
for (Payable p : bills) {
    total += p.getAmount();
    p.pay();
}
```

`Invoice` và `Salary` không có class cha chung, nhưng cùng được xử lý nhờ chung interface.

---

## 2.3 Quy tắc ngầm định

Trình biên dịch tự thêm các modifier sau:

| Thành phần | Ngầm định là |
|---|---|
| Method không có thân | `public abstract` |
| Field | `public static final`, tức hằng số |
| Interface lồng, class lồng | `public static` |

```java
public interface Config {
    int MAX_RETRY = 3;              // thật ra là public static final int MAX_RETRY = 3;
    void load();                    // thật ra là public abstract void load();
}
```

Hệ quả quan trọng: khi cài đặt, method phải để **`public`**. Bỏ `public` sẽ là thu hẹp mức truy cập:

```java
class FileConfig implements Config {
    void load() { }     // lỗi: attempting to assign weaker access privileges; was public
}
```

Interface **không có**:

- Constructor.
- Field instance, tức không giữ trạng thái của object.
- Không tạo object trực tiếp được bằng `new Config()`.

Không nên tạo interface chỉ để chứa hằng số. Hằng số nên đặt trong class `final` có constructor `private`, hoặc dùng `enum`, học ở phần 17.

---

## 2.4 Cài đặt nhiều interface

Một class chỉ `extends` **một** class, nhưng `implements` được **nhiều** interface:

```java
public class Duck extends Animal implements Flyable, Swimmable, Comparable<Duck> {
    @Override public void fly() { ... }
    @Override public void swim() { ... }
    @Override public int compareTo(Duck other) { ... }
}
```

Thứ tự bắt buộc: `extends` trước, `implements` sau.

Vì interface không có trạng thái và, trước Java 8, không có cài đặt, nên không có vấn đề kim cương như đa kế thừa class. Đây là cách Java cho một class đóng **nhiều vai trò**.

```java
Flyable f = new Duck();
Swimmable s = new Duck();
Animal a = new Duck();
```

---

## 2.5 Interface kế thừa interface

Interface dùng `extends` để kế thừa interface khác, và **được kế thừa nhiều** interface:

```java
public interface Readable { String read(); }
public interface Writable { void write(String s); }
public interface ReadWritable extends Readable, Writable { }

class FileStore implements ReadWritable {
    @Override public String read() { ... }
    @Override public void write(String s) { ... }
}
```

Ví dụ thật trong Java:

```text
Iterable
   |
Collection
   |        \
  List      Set
             |
          SortedSet
```

Tóm tắt từ khóa:

| Quan hệ | Từ khóa | Số lượng |
|---|---|---|
| Class với class | `extends` | Một |
| Class với interface | `implements` | Nhiều |
| Interface với interface | `extends` | Nhiều |

---

## 2.6 Interface là một kiểu

Interface dùng được ở mọi chỗ dùng kiểu: biến, tham số, kiểu trả về, phần tử collection.

```java
static double sum(List<? extends Payable> items) { ... }

Comparable<String> c = "abc";
Runnable r = new MyTask();
```

`instanceof` cũng dùng được với interface:

```java
if (obj instanceof Closeable c) {
    c.close();
}
```

Lưu ý: ép kiểu sang interface **luôn biên dịch được** với class không `final`, vì có thể có class con nào đó cài đặt interface. Nếu object thật không cài đặt thì lỗi `ClassCastException` lúc chạy.

---

## 2.7 Câu hỏi ôn tập

1. Interface khác abstract class về câu hỏi chúng trả lời thế nào?
2. Method không có thân trong interface ngầm định có modifier gì? Field thì sao?
3. Vì sao method cài đặt interface phải là `public`?
4. Interface có constructor không? Có field instance không?
5. Một class được `implements` bao nhiêu interface? `extends` bao nhiêu class?
6. Interface kế thừa interface dùng từ khóa gì? Được kế thừa nhiều không?
7. Viết khai báo class `Duck` vừa kế thừa `Animal` vừa cài đặt hai interface.
8. Vì sao không nên tạo interface chỉ để chứa hằng số?
