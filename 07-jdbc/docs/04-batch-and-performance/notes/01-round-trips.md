# 1. Round-trip và chi phí commit

## Mục lục

1. [Một câu lệnh tốn những gì](#11-một-câu-lệnh-tốn-những-gì)
2. [Cách đo trong phần này](#12-cách-đo-trong-phần-này)
3. [Cơ sở dữ liệu nhúng](#13-cơ-sở-dữ-liệu-nhúng)
4. [Cơ sở dữ liệu qua mạng](#14-cơ-sở-dữ-liệu-qua-mạng)
5. [Rút ra điều gì](#15-rút-ra-điều-gì)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Một câu lệnh tốn những gì

```text
ứng dụng ── gửi câu lệnh ──────────►  cơ sở dữ liệu
                                      phân tích, thực thi
                                      commit: ghi xuống đĩa
ứng dụng ◄─────────────── kết quả ──
         └─────── một round-trip ───┘
```

| Chi phí | Phụ thuộc vào |
|---|---|
| Round-trip mạng | Khoảng cách tới máy chủ cơ sở dữ liệu |
| Phân tích câu SQL | Câu SQL mới hay đã chuẩn bị |
| Commit | Ghi nhật ký xuống đĩa, mỗi commit một lần |
| Thực thi | Độ phức tạp câu lệnh, chỉ mục |

Với câu `INSERT` đơn giản, phần thực thi rất nhỏ. Phần lớn thời gian nằm ở round-trip và commit. Tối ưu là **giảm số round-trip và số lần commit**.

---

## 1.2 Cách đo trong phần này

Thêm 20 000 dòng vào bảng `event`, mỗi cách chạy trên bảng mới, có chạy khởi động trước để JIT ổn định. Hai môi trường:

| Môi trường | URL | Đặc điểm |
|---|---|---|
| Nhúng, dạng file | `jdbc:h2:./data/batchdb` | Cùng JVM, không có mạng |
| Máy chủ TCP | `jdbc:h2:tcp://localhost:9123/tcpdb` | Mỗi câu lệnh đi qua socket, gần với cơ sở dữ liệu thật |

Thời gian dưới đây là của một máy cụ thể. Chạy lại trên máy khác sẽ ra con số khác, nhưng thứ tự nhanh chậm giữ nguyên.

---

## 1.3 Cơ sở dữ liệu nhúng

Kết quả thật:

```text
Statement, string concat, autocommit   n=20000 rows=20000   2588 ms
PreparedStatement, autocommit          n=20000 rows=20000    875 ms
PreparedStatement, one transaction     n=20000 rows=20000    250 ms
batch of 1000, one transaction         n=20000 rows=20000    329 ms
```

| Thay đổi | Hiệu quả |
|---|---|
| Ghép chuỗi sang `PreparedStatement` | Khoảng 3 lần nhanh hơn: không phân tích lại 20 000 câu SQL khác nhau |
| Autocommit sang một giao dịch | Khoảng 3,5 lần nhanh hơn: 1 lần commit thay vì 20 000 |
| Thêm batch | Không nhanh hơn: không có mạng nên không có round-trip để tiết kiệm |

---

## 1.4 Cơ sở dữ liệu qua mạng

Kết quả thật, hai lần chạy:

```text
tcp: PreparedStatement, autocommit   n=20000   2471 ms
tcp: PreparedStatement, one tx       n=20000   1600 ms
tcp: batch of 1000, one tx           n=20000    187 ms

tcp: PreparedStatement, autocommit   n=20000   2794 ms
tcp: PreparedStatement, one tx       n=20000   1633 ms
tcp: batch of 1000, one tx           n=20000    192 ms
```

Qua mạng, dù chỉ là `localhost`, batch nhanh hơn khoảng **8 lần** so với từng câu trong một giao dịch: 20 lần gửi thay vì 20 000. Với máy chủ cơ sở dữ liệu ở máy khác, mỗi round-trip còn tốn hơn nữa, nên chênh lệch càng lớn.

---

## 1.5 Rút ra điều gì

- Đo trên môi trường giống thật. Thí nghiệm với H2 nhúng cho kết luận sai về batch.
- Ba tối ưu cộng dồn: `PreparedStatement`, gom vào một giao dịch, batch.
- Số round-trip là thước đo đầu tiên cần nghĩ tới khi code truy cập dữ liệu chậm.

---

## 1.6 Câu hỏi ôn tập

1. Một câu `INSERT` tốn những chi phí nào?
2. Vì sao `PreparedStatement` nhanh hơn ghép chuỗi khi thêm nhiều dòng?
3. Vì sao gom vào một giao dịch lại nhanh hơn nhiều so với autocommit?
4. Vì sao batch không nhanh hơn với H2 nhúng?
5. Qua TCP, batch nhanh hơn bao nhiêu lần trong thí nghiệm? Vì sao?
6. Vì sao nên đo hiệu năng trên môi trường giống thật?
