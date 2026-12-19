# 5. Thực hành

## Mục lục

1. [Cấu trúc code gợi ý](#51-cấu-trúc-code-gợi-ý)
2. [Nội dung từng file](#52-nội-dung-từng-file)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc code gợi ý

Đặt code của phần này trong package `com.backend.dsa.stackqueue`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
└── stackqueue/
    ├── theory/
    │   ├── StackDemo.java
    │   ├── QueueDemo.java
    │   ├── Monotonic.java
    │   └── StackPerf.java
    └── exercises/
        ├── Ex01MinStack.java
        ├── Ex02SimplifyPath.java
        ├── Ex03DecodeString.java
        ├── Ex04StackWithQueues.java
        ├── Ex05RecentCounter.java
        ├── Ex06StockSpan.java
        ├── Ex07LargestRectangle.java
        ├── Ex08RateLimiter.java
        ├── Ex09TaskScheduler.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `StackDemo.java` | Ghi chú 1 | `push`, `pop`, `peek`, class `Stack` cũ, deque rỗng, cặp ngoặc, biểu thức hậu tố |
| `QueueDemo.java` | Ghi chú 2 | Queue, hàng đợi vòng, queue bằng hai stack, deque, `PriorityQueue` |
| `Monotonic.java` | Ghi chú 3 | Phần tử lớn hơn kế tiếp kèm số bước, số ngày chờ, lớn nhất cửa sổ trượt |
| `StackPerf.java` | Ghi chú 4 | `ArrayDeque`, `LinkedList`, `Stack` làm stack |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| `NoSuchElementException` | `pop`, `remove` trên cấu trúc rỗng | Kiểm tra `isEmpty`, hoặc dùng `poll` |
| `NullPointerException` khi `push` | `ArrayDeque` không nhận `null` | Không lưu `null` |
| In stack thấy thứ tự ngược mong đợi | `Stack` cũ in từ đáy, `ArrayDeque` in từ đỉnh | Dùng `ArrayDeque`, nhớ phần tử đầu là đỉnh |
| Kiểm tra ngoặc báo đúng với `((` | Quên kiểm tra stack rỗng ở cuối | `return stack.isEmpty()` |
| Kết quả `a - b` bị đảo dấu | Lấy sai thứ tự hai toán hạng | Pop ra trước là toán hạng bên phải |
| Queue bằng `ArrayList` rất chậm | `remove(0)` là `O(n)` | `ArrayDeque` |
| Hàng đợi vòng ghi đè dữ liệu | Không kiểm tra đầy | So sánh `size` với dung lượng |
| Stack đơn điệu cho kết quả sai vị trí | Lưu giá trị thay vì chỉ số | Lưu chỉ số |
| Deque cửa sổ trượt giữ phần tử ngoài cửa sổ | Quên bỏ chỉ số `<= i - k` ở đầu | Kiểm tra đầu deque mỗi bước |
| `PriorityQueue` in ra không theo thứ tự | `toString` in mảng heap, không sắp xếp | Lấy bằng `poll` để có thứ tự |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java StackDemo.java
java QueueDemo.java
java Monotonic.java
java StackPerf.java
```

---

## 5.5 Bài tập

1. **Min stack**: stack có thêm `getMin()` chạy `O(1)`. Gợi ý: stack thứ hai lưu giá trị nhỏ nhất tới thời điểm đó.

2. **Rút gọn đường dẫn**: `/a/./b/../../c/` thành `/c`, dùng stack các thư mục.

3. **Giải mã chuỗi**: `3[a2[c]]` thành `accaccacc`, dùng hai stack cho số lần lặp và chuỗi đang xây.

4. **Stack bằng queue**: cài stack chỉ dùng thao tác của `Queue`. So sánh độ phức tạp với queue bằng hai stack.

5. **Đếm request gần đây**: `ping(t)` trả số request trong 3000 mili giây gần nhất, `t` tăng dần, dùng queue.

6. **Chỉ số chuỗi giá**: với giá cổ phiếu mỗi ngày, đếm số ngày liên tiếp tính tới hôm nay có giá không lớn hơn giá hôm nay, dùng stack đơn điệu.

7. **Hình chữ nhật lớn nhất**: biểu đồ cột `[2, 1, 5, 6, 2, 3]`, tìm diện tích hình chữ nhật lớn nhất, `O(n)`. Đáp án là 10.

8. **Giới hạn tốc độ**: cài `boolean allow(long timestampMs)` cho phép tối đa 5 request trong 60 giây bất kỳ, như ghi chú 4. Viết test cho các mốc biên.

9. **Lập lịch công việc**: công việc có độ ưu tiên và thời điểm tạo. Lấy ra theo ưu tiên cao trước, cùng ưu tiên thì cũ trước, dùng `PriorityQueue` với `Comparator`.

10. **Tìm bug**: đoạn code sau kiểm tra cặp ngoặc và mô phỏng hàng đợi đơn hàng. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static boolean balanced(String s) {
        Stack<Character> stack = new Stack<>();
        for (char c : s.toCharArray()) {
            if (c == '(') stack.push(c);
            else if (c == ')') stack.pop();
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(balanced("(()"));
        List<String> orders = new ArrayList<>();
        for (int i = 0; i < 100_000; i++) orders.add("order-" + i);
        while (!orders.isEmpty()) process(orders.remove(0));
        Deque<String> pending = new ArrayDeque<>();
        pending.offer(null);
    }

    static void process(String order) { }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- LIFO, `ArrayDeque` làm stack, vì sao không dùng `Stack`, cặp ngoặc, biểu thức hậu tố.
- FIFO, hàng đợi vòng, queue bằng hai stack, deque, `PriorityQueue`.
- Stack đơn điệu, deque đơn điệu, vì sao `O(n)`, nhận diện bài toán.
- Hai nhóm method, kết quả đo, bảng chọn class, ứng dụng trong backend.
