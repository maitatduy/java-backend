# 3. Ba vùng làm việc

## Mục lục

1. [Working tree, staging area, repository](#31-working-tree-staging-area-repository)
2. [Trạng thái của file](#32-trạng-thái-của-file)
3. [Theo dõi một file qua các trạng thái](#33-theo-dõi-một-file-qua-các-trạng-thái)
4. [git status rút gọn](#34-git-status-rút-gọn)
5. [Vì sao cần staging area](#35-vì-sao-cần-staging-area)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Working tree, staging area, repository

```text
 Working tree          Staging area            Repository
 file bạn đang sửa     bản chờ commit          lịch sử commit
       │                     │                       │
       │──── git add ───────>│                       │
       │                     │──── git commit ──────>│
       │<──────────────── git restore ───────────────│
```

| Vùng | Tên khác | Nằm ở |
|---|---|---|
| Working tree | Working directory | Các file bạn thấy trong thư mục |
| Staging area | Index | File `.git/index` |
| Repository | Lịch sử | Thư mục `.git/objects` |

`git add` chép **nội dung hiện tại** của file vào staging area. `git commit` tạo commit từ staging area, không phải từ working tree.

---

## 3.2 Trạng thái của file

| Trạng thái | Nghĩa |
|---|---|
| Untracked | File mới, Git chưa theo dõi |
| Staged | Đã `add`, sẽ vào commit kế tiếp |
| Unmodified | Đã commit, chưa sửa gì |
| Modified | Đã commit, đã sửa nhưng chưa `add` |

---

## 3.3 Theo dõi một file qua các trạng thái

Repository rỗng, kết quả thật:

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Tạo `App.java`, **untracked**:

```text
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	App.java

nothing added to commit but untracked files present (use "git add" to track)
```

`git add App.java`, **staged**:

```text
Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   App.java
```

`git commit -m "Add App"`, **unmodified**:

```text
On branch main
nothing to commit, working tree clean
```

Sửa `App.java`, **modified**:

```text
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   App.java

no changes added to commit (use "git add" and/or "git commit -a")
```

`git status` luôn gợi ý lệnh tiếp theo. Đọc kỹ các dòng trong ngoặc trước khi tra cứu.

---

## 3.4 git status rút gọn

Sửa `App.java`, `add`, rồi sửa tiếp. Thêm file `notes.txt` chưa `add`. Kết quả thật của `git status -s`:

```text
MM App.java
?? notes.txt
```

| Cột | Ý nghĩa |
|---|---|
| Cột 1 | Staging area so với commit gần nhất |
| Cột 2 | Working tree so với staging area |
| `M` | Modified |
| `A` | Added, file mới đã `add` |
| `??` | Untracked |

`MM`: một phần thay đổi đã `add`, phần sửa sau đó chưa `add`. Commit lúc này chỉ lấy phần đã `add`.

---

## 3.5 Vì sao cần staging area

- Sửa năm file cho hai việc khác nhau, commit thành **hai commit** riêng, mỗi commit một việc.
- Xem lại chính xác những gì sẽ vào commit trước khi commit.
- Bỏ ra ngoài các file tạm, file debug.

Lệnh tắt `git commit -a` tự `add` các file **đã được theo dõi** rồi commit. Sửa `App.java`, tạo `Extra.java`, rồi `git commit -qam "Update App"`, kết quả thật:

```text
$ git status -s
?? Extra.java
```

File untracked `Extra.java` không được thêm vào commit.

---

## 3.6 Câu hỏi ôn tập

1. Kể ba vùng làm việc của Git và nơi lưu mỗi vùng.
2. `git add` chép gì vào staging area?
3. Kể bốn trạng thái của file.
4. `git status` hiển thị gì cho file untracked, staged, modified?
5. `MM` trong `git status -s` nghĩa là gì? Commit lúc đó lấy phần nào?
6. Nêu ba lợi ích của staging area.
7. `git commit -a` có thêm file untracked không?
