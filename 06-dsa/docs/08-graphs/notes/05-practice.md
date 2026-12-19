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

Đặt code của phần này trong package `com.backend.dsa.graphs`:

```text
src/main/java/com/backend/dsa/
├── introduction/
├── arrays/
├── linkedlist/
├── stackqueue/
├── hashing/
├── recursion/
├── sorting/
├── trees/
└── graphs/
    ├── theory/
    │   ├── GraphDemo.java
    │   ├── DeepDfs.java
    │   └── Directed.java
    └── exercises/
        ├── Ex01NumberOfIslands.java
        ├── Ex02FriendSuggestions.java
        ├── Ex03CloneGraph.java
        ├── Ex04CourseSchedule.java
        ├── Ex05BuildOrderWithCycleReport.java
        ├── Ex06RottingOranges.java
        ├── Ex07NetworkDelay.java
        ├── Ex08MergeAccounts.java
        ├── Ex09WordLadder.java
        └── Ex10FindBug.java
```

---

## 5.2 Nội dung từng file

| File | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `GraphDemo.java` | Ghi chú 1 và 2 | Danh sách kề, BFS kèm khoảng cách và đường đi, DFS hai cách, thành phần liên thông, lưới, bộ nhớ hai cách biểu diễn |
| `DeepDfs.java` | Ghi chú 2 | DFS đệ quy tràn stack, bản không đệ quy chạy được |
| `Directed.java` | Ghi chú 3 và 4 | Kahn, chu trình, DFS ba màu, Dijkstra, BFS sai với trọng số, union-find |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Vòng lặp vô hạn, hết bộ nhớ | Không đánh dấu đỉnh đã thăm | Tập `seen` hoặc mảng `boolean` |
| Một đỉnh vào queue nhiều lần | Đánh dấu lúc lấy ra thay vì lúc thêm vào | Đánh dấu ngay khi `offer` |
| Thiếu kết quả với đồ thị vô hướng | Chỉ thêm cạnh một chiều | Thêm cả `u -> v` và `v -> u` |
| Bỏ sót đỉnh | Chỉ duyệt từ một đỉnh, đồ thị không liên thông | Lặp qua mọi đỉnh |
| `NullPointerException` với đỉnh không có cạnh đi ra | `g.get(u)` trả `null` | `getOrDefault(u, List.of())` |
| `StackOverflowError` | DFS đệ quy trên đồ thị sâu | Stack tự quản lý |
| Đường "ngắn nhất" sai | Dùng BFS cho đồ thị có trọng số | Dijkstra |
| Báo chu trình nhầm ở đồ thị có hướng | Dùng một tập `seen` thay vì ba màu | DFS ba màu, hoặc Kahn |
| Dijkstra chậm, kết quả lạ | Không bỏ qua bản ghi cũ trong hàng đợi | `if (d > dist.get(u)) continue;` |
| Truy vấn cơ sở dữ liệu cho từng đỉnh | Duyệt đồ thị bằng truy vấn trong vòng lặp | Tải bảng cạnh một lần |

---

## 5.4 Thử nhanh với dòng lệnh

```text
java GraphDemo.java
java DeepDfs.java
java Directed.java
```

---

## 5.5 Bài tập

1. **Đếm số đảo**: lưới `'1'` là đất, `'0'` là nước. Đếm số vùng đất liên thông bằng BFS, rồi làm lại bằng union-find.

2. **Gợi ý kết bạn**: với một người dùng, liệt kê bạn của bạn chưa là bạn, xếp theo số bạn chung giảm dần.

3. **Sao chép đồ thị**: sao chép sâu đồ thị có chu trình. Dùng `Map` từ node cũ sang node mới.

4. **Có học hết được không**: cho số môn và các cặp `[môn, môn tiên quyết]`, trả `true` nếu không có phụ thuộc vòng.

5. **Thứ tự build kèm báo lỗi**: in thứ tự build các module, nếu có vòng thì in đường đi cụ thể như `a -> b -> c -> a`.

6. **Cam thối**: mỗi phút cam thối lây sang cam kề. Bao nhiêu phút để mọi quả thối, hoặc `-1`. BFS bắt đầu từ **nhiều** nguồn cùng lúc.

7. **Độ trễ mạng**: cho thời gian truyền giữa các máy, tính thời gian để tín hiệu từ máy `k` tới mọi máy, dùng Dijkstra.

8. **Gộp tài khoản**: mỗi tài khoản có tên và danh sách email. Hai tài khoản chung một email là cùng một người. Gộp bằng union-find.

9. **Chuỗi biến đổi từ**: từ `hit` tới `cog`, mỗi bước đổi một chữ cái, từ trung gian phải có trong từ điển. Tìm số bước ít nhất bằng BFS.

10. **Tìm bug**: đoạn code sau tìm số bậc giữa hai người dùng và kiểm tra phụ thuộc vòng. Tìm năm vấn đề:

```java
public class Ex10FindBug {
    static Map<String, List<String>> friends = new HashMap<>();

    static void addFriend(String a, String b) {
        friends.computeIfAbsent(a, k -> new ArrayList<>()).add(b);
    }

    static int degree(String from, String to) {
        Deque<String> q = new ArrayDeque<>(List.of(from));
        Map<String, Integer> dist = new HashMap<>(Map.of(from, 0));
        while (!q.isEmpty()) {
            String u = q.poll();
            if (u.equals(to)) return dist.get(u);
            for (String v : friends.get(u)) { dist.put(v, dist.get(u) + 1); q.offer(v); }
        }
        return -1;
    }

    static boolean hasCycle(Map<String, List<String>> deps, String u, Set<String> seen) {
        if (seen.contains(u)) return true;
        seen.add(u);
        for (String v : deps.getOrDefault(u, List.of())) if (hasCycle(deps, v, seen)) return true;
        return false;
    }

    public static void main(String[] args) {
        addFriend("an", "binh"); addFriend("binh", "chi");
        System.out.println(degree("chi", "an"));
        Map<String, List<String>> deps = Map.of("app", List.of("core", "web"), "web", List.of("core"));
        System.out.println(hasCycle(deps, "app", new HashSet<>()));
    }
}
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Đỉnh, cạnh, các loại đồ thị, danh sách kề và ma trận kề, bộ nhớ đo thật.
- BFS, khoảng cách, khôi phục đường đi, DFS hai cách, thành phần liên thông, lưới.
- Sắp xếp tô pô bằng Kahn, phát hiện chu trình bằng Kahn và DFS ba màu.
- Dijkstra, vì sao BFS sai khi có trọng số, giới hạn với cạnh âm, union-find.
