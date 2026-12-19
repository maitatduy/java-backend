# 1. Cơ bản về đệ quy

## Mục lục

1. [Đệ quy là gì](#11-đệ-quy-là-gì)
2. [Theo dõi lời gọi](#12-theo-dõi-lời-gọi)
3. [Cách suy nghĩ đệ quy](#13-cách-suy-nghĩ-đệ-quy)
4. [Đệ quy trên chuỗi và mảng](#14-đệ-quy-trên-chuỗi-và-mảng)
5. [Khi nào dùng đệ quy](#15-khi-nào-dùng-đệ-quy)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Đệ quy là gì

Method đệ quy là method **gọi chính nó** với bài toán nhỏ hơn. Luôn có hai phần:

| Phần | Vai trò | Thiếu thì |
|---|---|---|
| Trường hợp cơ sở | Bài toán đủ nhỏ, trả lời ngay | Gọi mãi tới `StackOverflowError` |
| Bước đệ quy | Gọi lại với bài nhỏ hơn, ghép kết quả | Không giải được bài lớn |

```java
long factorial(int n) {
    if (n <= 1) return 1;            // trường hợp cơ sở
    return n * factorial(n - 1);     // bước đệ quy
}
```

Bước đệ quy phải tiến **gần** tới trường hợp cơ sở. `factorial(n + 1)` sẽ không bao giờ dừng.

---

## 1.2 Theo dõi lời gọi

In ra mỗi lần vào và ra, thụt lề theo độ sâu. Kết quả thật với `factorial(4)`:

```text
factorial(4)
  factorial(3)
    factorial(2)
      factorial(1)
        -> 1
      -> 2
    -> 6
  -> 24
result=24
```

- **Đi xuống**: mỗi lời gọi chờ lời gọi con, chưa nhân gì cả.
- **Đi lên**: khi chạm trường hợp cơ sở, kết quả được trả ngược lên và nhân dần.

Lời gọi sau cùng trả về trước: đó là thứ tự LIFO của stack ở phần 03. Ghi chú 2 xem kỹ call stack.

---

## 1.3 Cách suy nghĩ đệ quy

Đừng cố theo dõi mọi tầng trong đầu. Hãy **tin** lời gọi đệ quy làm đúng với bài nhỏ hơn, rồi chỉ trả lời ba câu:

1. Bài nhỏ nhất là gì, đáp án là gì?
2. Giả sử đã có đáp án cho bài nhỏ hơn một bậc, làm sao dựng đáp án cho bài hiện tại?
3. Mỗi lời gọi có làm bài nhỏ đi không?

Ví dụ đảo danh sách liên kết ở phần 02: tin rằng `reverse(head.next)` đã đảo xong phần sau, chỉ cần nối `head` vào cuối.

---

## 1.4 Đệ quy trên chuỗi và mảng

Kiểm tra chuỗi đối xứng: hai đầu giống nhau và phần giữa đối xứng.

```java
boolean isPal(String s, int i, int j) {
    return i >= j || (s.charAt(i) == s.charAt(j) && isPal(s, i + 1, j - 1));
}
```

Kết quả thật:

```text
isPal racecar=true java=false
```

Truyền **chỉ số** `i`, `j` thay vì `s.substring(1, n - 1)`. Mỗi lần `substring` tạo chuỗi mới, tốn `O(n)`, cả bài thành `O(n^2)`.

---

## 1.5 Khi nào dùng đệ quy

| Hợp với đệ quy | Lý do |
|---|---|
| Cấu trúc tự lặp lại: cây, JSON lồng nhau, thư mục | Mỗi nhánh con cùng dạng với cả cây |
| Chia để trị: sắp xếp trộn, tìm kiếm nhị phân | Chia đôi bài toán, ghi chú 3 |
| Thử mọi khả năng: tập con, hoán vị | Quay lui, ghi chú 4 |

| Không hợp | Lý do |
|---|---|
| Duyệt tuyến tính rất dài: tổng một triệu phần tử | Tràn stack, ghi chú 2 |
| Các bài con trùng nhau mà không ghi nhớ | Bùng nổ số lời gọi, ghi chú 3 |

---

## 1.6 Câu hỏi ôn tập

1. Hai phần bắt buộc của method đệ quy là gì? Thiếu mỗi phần thì sao?
2. Trong theo dõi `factorial(4)`, phép nhân xảy ra lúc đi xuống hay đi lên?
3. Nêu ba câu hỏi khi thiết kế một hàm đệ quy.
4. Vì sao nên truyền chỉ số thay vì gọi `substring` trong đệ quy?
5. Kể ba loại bài hợp với đệ quy và hai loại không hợp.
