# 3. Kích thước pool và cạn kết nối

## Mục lục

1. [Pool cạn kết nối](#31-pool-cạn-kết-nối)
2. [Kích thước pool ảnh hưởng thế nào](#32-kích-thước-pool-ảnh-hưởng-thế-nào)
3. [Lớn hơn không phải lúc nào cũng tốt](#33-lớn-hơn-không-phải-lúc-nào-cũng-tốt)
4. [Giữ kết nối càng ngắn càng tốt](#34-giữ-kết-nối-càng-ngắn-càng-tốt)
5. [Câu hỏi ôn tập](#35-câu-hỏi-ôn-tập)

---

## 3.1 Pool cạn kết nối

Pool `maximumPoolSize=2`, `connectionTimeout=500`. Mượn hai kết nối không trả, rồi mượn thêm cái thứ ba. Kết quả thật:

```text
after borrowing 1: active=1 idle=0 total=1
after borrowing 2: active=2 idle=0
third getConnection after 517 ms: SQLTransientConnectionException: demo-pool - Connection is not available, request timed out after 501ms (total=2, active=2, idle=0, waiting=0)
after a.close(): active=1 idle=1 total=2, a.isClosed()=true
```

| Quan sát | Ý nghĩa |
|---|---|
| Lần mượn thứ ba chờ khoảng 500 ms rồi lỗi | Đó là `connectionTimeout` |
| Thông báo có `total`, `active`, `idle`, `waiting` | Đọc ngay được tình trạng pool khi sự cố |
| Sau `a.close()`, `idle=1` | Kết nối được trả về, sẵn sàng cho người khác |
| `a.isClosed()=true` | Với code đã mượn, proxy coi như đã đóng, không dùng tiếp được |

Gặp thông báo "Connection is not available" trong log nghĩa là mọi kết nối đều đang bận: hoặc tải quá cao, hoặc truy vấn quá chậm, hoặc có chỗ quên trả kết nối, ghi chú 4.

---

## 3.2 Kích thước pool ảnh hưởng thế nào

Tám luồng, mỗi luồng 25 request, mỗi request giữ kết nối 20 ms để mô phỏng một truy vấn. Kết quả thật:

```text
pool=2  8 threads x 25 requests of 20 ms: total 3240 ms, avg wait for connection  87.1 ms
pool=4  8 threads x 25 requests of 20 ms: total 1590 ms, avg wait for connection  28.9 ms
pool=8  8 threads x 25 requests of 20 ms: total  791 ms, avg wait for connection   0.1 ms
pool=16 8 threads x 25 requests of 20 ms: total  809 ms, avg wait for connection   0.2 ms
```

- Pool nhỏ hơn số luồng đồng thời: request xếp hàng chờ kết nối, tổng thời gian tăng theo tỉ lệ.
- Pool bằng số luồng đồng thời: gần như không chờ.
- Pool lớn hơn số luồng: **không nhanh hơn**, vì không ai dùng tới các kết nối thừa.

---

## 3.3 Lớn hơn không phải lúc nào cũng tốt

Thí nghiệm trên mô phỏng truy vấn bằng `Thread.sleep`, nên cơ sở dữ liệu không thực sự bận. Với cơ sở dữ liệu thật:

| Lý do không đặt pool quá lớn | Giải thích |
|---|---|
| Mỗi kết nối tốn tài nguyên máy chủ | Bộ nhớ, tiến trình hoặc luồng phía cơ sở dữ liệu |
| Máy chủ có giới hạn kết nối | Nhiều bản ứng dụng cùng chạy nhân lên tổng số kết nối |
| CPU và đĩa của máy chủ có hạn | Thêm kết nối đồng thời vượt sức máy chủ chỉ làm mọi truy vấn chậm đi |

Cách làm thực tế: bắt đầu với giá trị nhỏ như mặc định 10, đo thời gian chờ kết nối và tải máy chủ dưới tải thật, rồi điều chỉnh. Nhân số kết nối với số bản ứng dụng để so với giới hạn của máy chủ.

---

## 3.4 Giữ kết nối càng ngắn càng tốt

Thời gian giữ kết nối quyết định pool cần lớn bao nhiêu. Với cùng một lượng request:

| Giữ kết nối trong lúc | Hậu quả |
|---|---|
| Gọi API bên ngoài | Kết nối rảnh mà vẫn bị chiếm |
| Xử lý tính toán dài, đọc file | Như trên |
| Chờ người dùng | Pool cạn rất nhanh |

Mượn kết nối ngay trước khi cần, trả ngay khi xong. Phần việc không cần cơ sở dữ liệu làm trước hoặc sau.

---

## 3.5 Câu hỏi ôn tập

1. Khi pool hết kết nối rảnh, `getConnection()` làm gì? Chờ bao lâu?
2. Thông báo lỗi khi pool cạn chứa những thông tin gì?
3. Trong thí nghiệm, pool 2 và pool 8 khác nhau thế nào? Vì sao pool 16 không nhanh hơn pool 8?
4. Kể ba lý do không nên đặt pool quá lớn.
5. Chọn kích thước pool thế nào trong thực tế?
6. Vì sao không nên gọi API bên ngoài khi đang giữ kết nối?
