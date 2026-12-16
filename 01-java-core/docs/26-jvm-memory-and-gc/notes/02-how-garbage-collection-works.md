# 2. Garbage Collection hoạt động thế nào

## Mục lục

1. [Garbage Collection là gì](#21-garbage-collection-là-gì)
2. [Object nào còn sống](#22-object-nào-còn-sống)
3. [Giả thuyết thế hệ](#23-giả-thuyết-thế-hệ)
4. [Minor GC](#24-minor-gc)
5. [Major GC và Full GC](#25-major-gc-và-full-gc)
6. [Stop-the-world](#26-stop-the-world)
7. [Các thuật toán thu gom](#27-các-thuật-toán-thu-gom)
8. [Câu hỏi ôn tập](#28-câu-hỏi-ôn-tập)

---

## 2.1 Garbage Collection là gì

Trong C, lập trình viên tự `malloc` và `free`. Quên `free` thì rò rỉ, `free` hai lần hoặc dùng sau khi `free` thì chương trình hỏng.

Java **tự động** thu hồi bộ nhớ của object không còn dùng. Bộ phận làm việc này là **garbage collector**, GC.

| Lợi ích | Cái giá |
|---|---|
| Không có lỗi `free` sai | Tốn CPU cho GC |
| Không con trỏ treo | Có lúc dừng ứng dụng để dọn |
| Code đơn giản hơn | Không kiểm soát chính xác thời điểm thu hồi |

GC **không** ngăn được mọi rò rỉ: object vẫn được tham chiếu tới thì không bị thu hồi, dù chương trình không bao giờ dùng lại. Xem ghi chú 4.

---

## 2.2 Object nào còn sống

Java **không** dùng đếm tham chiếu. GC bắt đầu từ các **GC root** rồi đi theo mọi tham chiếu. Object **tới được** từ root là còn sống, còn lại là rác.

```text
GC roots                         Heap
┌────────────────────┐
│ biến local trong   │ ──────>  Order ──> Customer ──> Address
│ stack các thread   │
│ field static       │ ──────>  Cache (HashMap) ──> ... ──> ...
│ thread đang chạy   │
│ tham chiếu JNI     │          Item ──> Product      <- không tới được: RÁC
└────────────────────┘                  ^
                                        └── Product trỏ lại Item: vòng tròn, vẫn là RÁC
```

| GC root | Ví dụ |
|---|---|
| Biến local, tham số trong stack các thread đang chạy | `Order o = ...` trong method đang thực thi |
| Field `static` của class đã nạp | `static Map<Long, User> CACHE` |
| Thread đang sống | Chính object `Thread` |
| Tham chiếu từ code native, khóa đang được giữ | JNI, monitor |

Tham chiếu **vòng tròn** không phải vấn đề: hai object trỏ lẫn nhau mà không root nào tới được thì cả hai đều bị thu hồi. Đây là ưu điểm so với đếm tham chiếu.

Hệ quả: field `static` giữ object **sống mãi** chừng nào class còn được nạp. Collection `static` không bao giờ xóa phần tử là nguồn rò rỉ hàng đầu.

---

## 2.3 Giả thuyết thế hệ

Quan sát thực tế trên hầu hết chương trình, gọi là **weak generational hypothesis**:

1. **Phần lớn object chết rất trẻ**: DTO của một request, chuỗi tạm, iterator, lambda.
2. Số ít object sống lâu thì thường sống **rất lâu**: bean Spring, cache, connection pool.

```text
số object
  │█
  │█
  │██
  │███
  │█████▄▄▄▂▂▂▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁▁
  └──────────────────────────────────────── tuổi object
   chết ngay sau request      sống suốt ứng dụng
```

Vì vậy chia heap thành Young và Old:

- **Young** nhỏ, dọn **thường xuyên**, nhanh vì hầu hết là rác, chỉ cần chép số ít object còn sống.
- **Old** lớn, dọn **hiếm**, vì phần lớn object ở đây vẫn còn sống.

---

## 2.4 Minor GC

**Minor GC**, Young GC, chạy khi **Eden đầy**:

```text
Trước:   Eden [A B C D E F G H]   S0 [x y]   S1 [ ]
         sống: B, G trong Eden; y trong S0

Minor GC:
  1. đánh dấu object sống trong Eden và S0, bắt đầu từ root và từ Old trỏ xuống
  2. chép B, G, y sang S1, tăng tuổi mỗi object thêm 1
  3. xóa sạch Eden và S0 một lần
  4. object đủ tuổi thì chép lên Old thay vì S1

Sau:     Eden [ ]                 S0 [ ]     S1 [B G y]
```

Đặc điểm:

- Thời gian phụ thuộc **số object còn sống**, không phụ thuộc kích thước Eden. Eden 1 GB toàn rác dọn rất nhanh.
- Xảy ra thường xuyên, mỗi lần vài mili giây tới vài chục mili giây.
- Hai vùng Survivor luân phiên vai trò nguồn và đích.

Ứng dụng tạo nhiều object tạm là bình thường và rẻ. Đừng tối ưu sớm bằng cách tái sử dụng object, việc đó thường làm code phức tạp mà không nhanh hơn.

---

## 2.5 Major GC và Full GC

| Loại | Dọn | Khi nào |
|---|---|---|
| **Minor GC** | Young | Eden đầy |
| **Major GC**, Old GC | Old | Old gần đầy, tùy bộ GC |
| **Mixed GC**, G1 | Young và một phần Old | G1 dọn dần vùng Old nhiều rác |
| **Full GC** | Toàn bộ heap và Metaspace | Old đầy mà không dọn kịp, gọi `System.gc()`, Metaspace đầy |

**Full GC** là thứ cần tránh trong ứng dụng web: thường dừng toàn bộ ứng dụng trong thời gian dài, hàng trăm mili giây tới nhiều giây với heap lớn.

Full GC lặp lại liên tục mà mỗi lần thu hồi được rất ít là dấu hiệu **heap sắp cạn**: ứng dụng chậm dần rồi `OutOfMemoryError`. Hiện tượng này gọi là **GC thrashing**. JVM ném `OutOfMemoryError: GC overhead limit exceeded` khi dành quá 98 phần trăm thời gian cho GC mà thu hồi dưới 2 phần trăm heap, với Parallel GC.

---

## 2.6 Stop-the-world

Để đánh dấu chính xác object còn sống, GC thường phải **dừng mọi thread ứng dụng** trong một khoảng, gọi là **stop-the-world pause**, STW.

```text
thread ứng dụng   ════════════╗           ╔════════════════
                              ║  dừng     ║
GC                            ╚═ GC ══════╝
                              <-- pause -->
```

Tác động lên backend:

- Mọi request đang xử lý **cùng bị treo** trong thời gian pause.
- Pause 2 giây làm request vượt timeout, load balancer đánh dấu instance hỏng.
- Độ trễ p99, p999 tăng vọt dù trung bình vẫn ổn.

Hai mục tiêu tối ưu thường mâu thuẫn:

| Mục tiêu | Ý nghĩa | Phù hợp |
|---|---|---|
| **Throughput**, thông lượng | Tỉ lệ thời gian chạy code ứng dụng cao nhất | Batch job, xử lý dữ liệu |
| **Latency**, độ trễ | Pause ngắn nhất | API, web, game |

Bộ GC hiện đại như G1, ZGC làm phần lớn việc **đồng thời** với thread ứng dụng, chỉ dừng rất ngắn ở vài bước.

---

## 2.7 Các thuật toán thu gom

| Thuật toán | Cách làm | Ưu | Nhược |
|---|---|---|---|
| **Mark-Sweep** | Đánh dấu sống, quét xóa rác tại chỗ | Không chép object | Bộ nhớ bị **phân mảnh** |
| **Mark-Compact** | Đánh dấu, rồi dồn object sống về một phía | Không phân mảnh | Dồn tốn thời gian |
| **Copying** | Chép object sống sang vùng trống, bỏ cả vùng cũ | Nhanh khi ít object sống, không phân mảnh | Cần thêm vùng trống |

```text
Mark-Sweep:     [A][ ][B][ ][ ][C][ ]     còn chỗ trống rải rác: phân mảnh
Mark-Compact:   [A][B][C][ ][ ][ ][ ]     dồn về một phía
Copying:        từ [A][ ][B][ ][C] sang [A][B][C][ ][ ]  rồi bỏ cả vùng cũ
```

Young dùng **Copying**: hợp lý vì hầu hết là rác, số object phải chép rất ít.

Old dùng **Mark-Sweep** hoặc **Mark-Compact**: phần lớn object còn sống, chép hết sẽ tốn kém.

Phân mảnh khiến không tìm được vùng liên tục đủ lớn cho mảng lớn, dù tổng bộ nhớ trống còn nhiều.

---

## 2.8 Câu hỏi ôn tập

1. GC giải quyết vấn đề gì của quản lý bộ nhớ thủ công? GC có ngăn mọi rò rỉ không?
2. GC root là gì? Kể bốn loại.
3. Hai object tham chiếu vòng tròn lẫn nhau có bị thu hồi không?
4. Giả thuyết thế hệ nói gì? Vì sao nó dẫn tới chia Young và Old?
5. Mô tả các bước của Minor GC. Thời gian Minor GC phụ thuộc vào gì?
6. Full GC xảy ra khi nào? Vì sao cần tránh trong ứng dụng web?
7. Stop-the-world ảnh hưởng tới request thế nào?
8. Vì sao Young dùng Copying còn Old dùng Mark-Compact?
