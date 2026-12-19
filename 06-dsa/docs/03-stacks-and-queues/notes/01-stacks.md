# 1. Stack

## Mục lục

1. [Vào sau ra trước](#11-vào-sau-ra-trước)
2. [Stack trong Java](#12-stack-trong-java)
3. [Vì sao không dùng class Stack](#13-vì-sao-không-dùng-class-stack)
4. [Kiểm tra cặp ngoặc](#14-kiểm-tra-cặp-ngoặc)
5. [Tính biểu thức hậu tố](#15-tính-biểu-thức-hậu-tố)
6. [Stack có ở khắp nơi](#16-stack-có-ở-khắp-nơi)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vào sau ra trước

Stack giống chồng đĩa: chỉ đặt lên đỉnh và lấy từ đỉnh. Phần tử vào **sau** ra **trước**, gọi là LIFO, Last In First Out.

```text
push A   push B   push C   pop
                  │ C │
         │ B │    │ B │    │ B │
│ A │    │ A │    │ A │    │ A │     trả về C
└───┘    └───┘    └───┘    └───┘
```

| Thao tác | Ý nghĩa | Độ phức tạp |
|---|---|---|
| `push(x)` | Đặt lên đỉnh | `O(1)` khấu hao |
| `pop()` | Lấy và bỏ phần tử đỉnh | `O(1)` |
| `peek()` | Xem đỉnh, không bỏ | `O(1)` |
| `isEmpty()` | Rỗng chưa | `O(1)` |

---

## 1.2 Stack trong Java

Dùng `ArrayDeque` qua interface `Deque`:

```java
Deque<String> stack = new ArrayDeque<>();
stack.push("A"); stack.push("B"); stack.push("C");
```

Kết quả thật:

```text
stack=[C, B, A] peek=C pop=C now=[B, A]
```

Khi in, phần tử đầu tiên là **đỉnh**. `ArrayDeque` dùng mảng vòng bên trong nên `push` và `pop` rất nhanh.

Stack rỗng, kết quả thật:

```text
pop on empty: NoSuchElementException
poll on empty: null, peek on empty: null
ArrayDeque.push(null): NullPointerException
```

- `pop` ném ngoại lệ, `poll` và `peek` trả `null`. Ghi chú 4 tổng hợp hai nhóm method này.
- `ArrayDeque` không chứa `null`, vì `null` dành để báo "rỗng".

---

## 1.3 Vì sao không dùng class Stack

`java.util.Stack` có từ Java 1.0, kế thừa `Vector`. Kết quả thật khi push `A`, `B`, `C`:

```text
legacy Stack prints [A, B, C], ArrayDeque prints [C, B, A]
legacy Stack get(0)=A (random access allowed)
```

| Vấn đề của `Stack` | Hệ quả |
|---|---|
| Kế thừa `Vector` | Cho phép `get(i)`, `add(i, x)`, phá vỡ quy tắc chỉ dùng đỉnh |
| Mọi method `synchronized` | Chậm hơn khi chỉ dùng một luồng, ghi chú 4 đo thật |
| Thứ tự in và duyệt từ đáy lên | Ngược với thứ tự `pop` |

Tài liệu Java khuyên dùng `Deque` thay cho `Stack`.

---

## 1.4 Kiểm tra cặp ngoặc

Gặp ngoặc mở thì `push`. Gặp ngoặc đóng thì `pop` và kiểm tra có khớp không. Cuối cùng stack phải rỗng.

```java
for (char c : s.toCharArray()) {
    if (c == '(' || c == '[' || c == '{') stack.push(c);
    else if (c == ')' || c == ']' || c == '}') {
        if (stack.isEmpty()) return false;
        char open = stack.pop();
        if ((c == ')' && open != '(') || (c == ']' && open != '[') || (c == '}' && open != '{')) return false;
    }
}
return stack.isEmpty();
```

Kết quả thật:

```text
balanced {[()]} -> true
balanced ([)] -> false
balanced (( -> false
balanced ()) -> false
```

| Chuỗi | Sai vì |
|---|---|
| `([)]` | `)` gặp đỉnh là `[` |
| `((` | Hết chuỗi mà stack còn phần tử |
| `())` | Gặp `)` khi stack đã rỗng |

Trình biên dịch, trình kiểm tra JSON, XML đều dùng ý tưởng này.

---

## 1.5 Tính biểu thức hậu tố

Biểu thức hậu tố đặt toán tử **sau** hai toán hạng: `3 4 + 2 *` nghĩa là `(3 + 4) * 2`. Không cần ngoặc, không cần thứ tự ưu tiên.

```java
for (String tok : expr.split(" ")) {
    switch (tok) {
        case "+" -> st.push(st.pop() + st.pop());
        case "*" -> st.push(st.pop() * st.pop());
        case "-" -> { int b = st.pop(), a = st.pop(); st.push(a - b); }
        case "/" -> { int b = st.pop(), a = st.pop(); st.push(a / b); }
        default -> st.push(Integer.parseInt(tok));
    }
}
return st.pop();
```

Kết quả thật:

```text
postfix 3 4 + 2 * = 14, 10 2 8 * + 3 - = 23
```

Với `-` và `/`, thứ tự quan trọng: phần tử pop ra **trước** là toán hạng **bên phải**.

---

## 1.6 Stack có ở khắp nơi

| Nơi | Stack lưu gì |
|---|---|
| JVM | Mỗi luồng một call stack, mỗi lần gọi method thêm một khung. Đệ quy quá sâu gây `StackOverflowError` |
| Nút Undo của editor | Các thao tác đã làm |
| Nút Back của trình duyệt | Các trang đã đi qua |
| Duyệt cây, đồ thị theo chiều sâu | Các node đang chờ, phần 07 và 08 |
| Stack trace khi có ngoại lệ | Chuỗi method đang gọi nhau lúc lỗi |

---

## 1.7 Câu hỏi ôn tập

1. LIFO nghĩa là gì? Kể bốn thao tác của stack và độ phức tạp.
2. Tạo stack trong Java bằng class nào? In ra thì phần tử đầu là đỉnh hay đáy?
3. `pop` và `poll` khác nhau thế nào khi stack rỗng?
4. Kể ba lý do không nên dùng `java.util.Stack`.
5. Giải thích vì sao `([)]`, `((`, `())` không hợp lệ.
6. Khi tính `a - b` trong biểu thức hậu tố, phần tử pop ra trước là `a` hay `b`?
7. Kể ba nơi stack xuất hiện trong thực tế.
