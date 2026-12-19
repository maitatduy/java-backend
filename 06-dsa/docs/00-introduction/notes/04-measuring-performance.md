# 4. Đo hiệu năng

## Mục lục

1. [Đo bằng System.nanoTime](#41-đo-bằng-systemnanotime)
2. [Khởi động JIT](#42-khởi-động-jit)
3. [Thí nghiệm nhân đôi](#43-thí-nghiệm-nhân-đôi)
4. [Những bẫy khi đo](#44-những-bẫy-khi-đo)
5. [JMH](#45-jmh)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Đo bằng System.nanoTime

```java
long t0 = System.nanoTime();
int c = countPairsWithSumZero(a);
long ms = (System.nanoTime() - t0) / 1_000_000;
```

- Dùng `System.nanoTime` để đo khoảng thời gian. `System.currentTimeMillis` là giờ đồng hồ, có thể bị chỉnh giờ làm sai.
- Luôn **dùng kết quả** của hàm, ví dụ in ra. Không dùng thì JIT có thể bỏ luôn phép tính.

---

## 4.2 Khởi động JIT

JVM ban đầu thông dịch bytecode, sau khi một method chạy đủ nhiều lần thì JIT biên dịch nó ra mã máy. Đo cùng một hàm năm lượt, kết quả thật:

```text
round 1: 33123 us (result 9999999)
round 2: 21558 us (result 9999999)
round 3: 12346 us (result 9999999)
round 4: 9764 us (result 9999999)
round 5: 8546 us (result 9999999)
```

Lượt đầu chậm gần bốn lần lượt cuối dù làm cùng một việc. Chạy lại lần nữa, kết quả thật:

```text
round 1: 31134 us (result 9999999)
round 2: 16126 us (result 9999999)
round 3: 6869 us (result 9999999)
round 4: 8972 us (result 9999999)
round 5: 8934 us (result 9999999)
```

Số dao động giữa hai lần chạy. Bài học: **chạy khởi động vài lượt rồi mới đo**, và đo nhiều lần.

---

## 4.3 Thí nghiệm nhân đôi

Không cần biết số giây tuyệt đối. Tăng `n` gấp đôi rồi nhìn **tỉ lệ** thời gian để đoán độ phức tạp:

| Tỉ lệ khi `n` gấp đôi | Độ phức tạp có thể là |
|---|---|
| Khoảng 1 | `O(1)` hoặc `O(log n)` |
| Khoảng 2 | `O(n)` hoặc `O(n log n)` |
| Khoảng 4 | `O(n^2)` |
| Khoảng 8 | `O(n^3)` |

Đo `countPairsWithSumZero` ở ghi chú 3 **không khởi động**, kết quả thật:

```text
n=  2000 pairs=   0 time=    9 ms ratio=-
n=  4000 pairs=   2 time=   20 ms ratio=2.2
n=  8000 pairs=   8 time=   15 ms ratio=0.8
n= 16000 pairs=  57 time=  234 ms ratio=15.6
n= 32000 pairs= 248 time=  840 ms ratio=3.6
```

Tỉ lệ lộn xộn: 0.8 rồi 15.6, vì JIT biên dịch giữa chừng. Thêm năm lượt khởi động và bắt đầu từ `n` lớn hơn, kết quả thật:

```text
n=  4000 pairs=   3 time=   13 ms ratio=-
n=  8000 pairs=  11 time=   39 ms ratio=3.0
n= 16000 pairs=  61 time=  160 ms ratio=4.1
n= 32000 pairs= 257 time=  659 ms ratio=4.1
n= 64000 pairs= 958 time= 2529 ms ratio=3.8
```

Tỉ lệ ổn định quanh 4, khớp với phân tích `O(n^2)`. Từ đó dự đoán: `n = 128 000` sẽ mất khoảng 10 giây. Chạy thử, kết quả thật:

```text
n= 64000 pairs= 988 time= 2892 ms ratio=-
n=128000 pairs=4065 time=10166 ms ratio=3.5
```

Dự đoán đúng. Đây là cách ước lượng thời gian chạy trên dữ liệu thật trước khi đưa code lên production.

---

## 4.4 Những bẫy khi đo

| Bẫy | Hậu quả | Cách tránh |
|---|---|---|
| Không khởi động | Lượt đầu chậm bất thường | Chạy vài lượt trước khi đo |
| Đo một lần | Bị nhiễu bởi GC, chương trình khác | Đo nhiều lần, lấy trung vị |
| Không dùng kết quả | JIT bỏ phép tính, thời gian gần 0 | In ra hoặc cộng dồn kết quả |
| `n` quá nhỏ | Thời gian quá ngắn, sai số lớn | Tăng `n` tới hàng chục mili giây trở lên |
| Đo cả phần chuẩn bị dữ liệu | Lẫn thời gian không liên quan | Chỉ bọc đúng đoạn cần đo |
| So sánh trên hai máy khác nhau | Không công bằng | Cùng máy, cùng JVM |

---

## 4.5 JMH

Đo chính xác trên JVM khó vì JIT, GC, tối ưu bỏ code chết. **JMH**, Java Microbenchmark Harness, là công cụ của OpenJDK lo hết các việc đó: khởi động, lặp nhiều lần, thống kê sai số.

```java
@Benchmark
public int countPairs() {
    return countPairsWithSumZero(data);
}
```

Dùng JMH khi cần con số đáng tin để so sánh hai cách cài đặt. Với mục đích học, thí nghiệm nhân đôi với `nanoTime` có khởi động là đủ để kiểm chứng Big-O.

---

## 4.6 Câu hỏi ôn tập

1. Vì sao dùng `System.nanoTime` thay vì `currentTimeMillis` để đo?
2. Vì sao lượt chạy đầu thường chậm hơn?
3. Thí nghiệm nhân đôi hoạt động thế nào? Tỉ lệ 4 gợi ý độ phức tạp gì?
4. Vì sao tỉ lệ đo được bị lộn xộn khi không khởi động?
5. Kể bốn bẫy khi đo hiệu năng và cách tránh.
6. JMH giải quyết vấn đề gì?
