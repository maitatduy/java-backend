# 4. reflog và quy tắc vàng

## Mục lục

1. [reflog là gì](#41-reflog-là-gì)
2. [Cứu commit sau reset --hard](#42-cứu-commit-sau-reset---hard)
3. [Quay lại trước khi rebase](#43-quay-lại-trước-khi-rebase)
4. [Thứ không cứu được](#44-thứ-không-cứu-được)
5. [Quy tắc vàng](#45-quy-tắc-vàng)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 reflog là gì

Reflog ghi lại **mọi lần `HEAD` di chuyển** trên máy bạn: commit, reset, switch, rebase, merge. Kể cả commit không còn thuộc nhánh nào vẫn xuất hiện ở đây.

Kết quả thật sau một loạt `commit` và `reset`:

```text
$ git reflog
b0666e3 HEAD@{0}: reset: moving to HEAD~1
e37cfe8 HEAD@{1}: commit: Commit 4 third
b0666e3 HEAD@{2}: reset: moving to HEAD~1
e7e435a HEAD@{3}: commit: Commit 4 again
b0666e3 HEAD@{4}: reset: moving to HEAD~1
80fa138 HEAD@{5}: commit: Commit 4
b0666e3 HEAD@{6}: commit: Commit 3
9917b98 HEAD@{7}: commit: Commit 2
```

`HEAD@{1}` là vị trí của `HEAD` một bước trước đó.

- Reflog chỉ có trên máy bạn, không được push.
- Mặc định giữ 90 ngày với mục còn trỏ tới được, 30 ngày với commit đã bị bỏ.

---

## 4.2 Cứu commit sau reset --hard

Lỡ `reset --hard` mất `Commit 4 third`. Reflog cho thấy nó ở `HEAD@{1}`. Kết quả thật:

```text
$ git reset --hard HEAD@{1}
HEAD is now at e37cfe8 Commit 4 third
$ tail -1 Log.txt
line 4
```

Cách khác an toàn hơn: tạo nhánh từ mã commit tìm được, rồi xem xét trước khi quyết định.

```text
git branch rescue e37cfe8
```

Cùng cách này cứu được nhánh bị `branch -D` nhầm, commit tạo trong detached HEAD.

---

## 4.3 Quay lại trước khi rebase

Sau rebase, merge, reset, Git lưu vị trí cũ vào `ORIG_HEAD`. Kết quả thật sau rebase `--autosquash`:

```text
$ git rev-parse --short ORIG_HEAD
a47a15e
$ git reset --hard ORIG_HEAD
HEAD is now at a47a15e fixup! Add search box
$ git reflog -4
a47a15e HEAD@{0}: reset: moving to ORIG_HEAD
643c211 HEAD@{1}: rebase (finish): returning to refs/heads/main
643c211 HEAD@{2}: rebase (pick): Add search API
b0164ec HEAD@{3}: rebase (fixup): Add search box
```

Lịch sử trở về đúng như trước khi rebase.

---

## 4.4 Thứ không cứu được

| Mất | Cứu được? |
|---|---|
| Commit bị reset, rebase, xóa nhánh | Có, qua reflog trong thời hạn |
| Thay đổi đã `add` nhưng chưa commit, rồi `reset --hard` | Có thể, qua `git fsck --lost-found`, nhưng mất tên file |
| Thay đổi chưa `add`, rồi `restore` hoặc `reset --hard` | **Không** |
| Repository bị xóa cả thư mục `.git` | Chỉ từ bản clone hoặc máy chủ |

Thử thật: `add` file `Work.java` chứa `important work`, rồi `reset --hard`. File biến mất khỏi thư mục, nhưng nội dung đã được lưu vào `.git` lúc `add`:

```text
$ git fsck --lost-found
dangling blob 5bed3d6c36ee94754896e6ab866f9a35040265f0
$ cat .git/lost-found/other/5bed3d6c36ee94754896e6ab866f9a35040265f0
important work
```

Có lại nội dung nhưng không biết nó từng là file nào. Có nhiều file thì phải mở từng cái để đoán.

Bài học: **commit thường xuyên**. Đã commit thì gần như không mất được.

---

## 4.5 Quy tắc vàng

> Không viết lại lịch sử đã push lên nhánh mà người khác đang dùng.

Viết lại lịch sử gồm: `commit --amend`, `reset` lùi, `rebase`, `push --force`. Chúng đều tạo commit mới thay cho commit cũ. Người khác đã có commit cũ sẽ bị lệch, như đã thấy ở phần 03 với `non-fast-forward` và `stale info`.

| Nhánh | Được viết lại? |
|---|---|
| Nhánh cục bộ chưa push | Thoải mái |
| Nhánh tính năng đã push nhưng chỉ mình bạn dùng | Được, push bằng `--force-with-lease` |
| `main`, `develop`, nhánh phát hành | **Không**, dùng `revert` |
| Nhánh tính năng có người khác cùng làm | Hỏi trước |

---

## 4.6 Câu hỏi ôn tập

1. Reflog ghi lại gì? Có được push không?
2. Đọc `e37cfe8 HEAD@{1}: commit: Commit 4 third`.
3. Cứu commit sau `reset --hard` thế nào? Vì sao tạo nhánh mới an toàn hơn?
4. `ORIG_HEAD` là gì? Dùng khi nào?
5. Kể những thứ reflog không cứu được.
6. Phát biểu quy tắc vàng. Những lệnh nào là viết lại lịch sử?
7. Trên nhánh nào được viết lại lịch sử?
