# 1. Nhánh

## Mục lục

1. [Vì sao cần nhánh](#11-vì-sao-cần-nhánh)
2. [Nhánh là một con trỏ](#12-nhánh-là-một-con-trỏ)
3. [HEAD](#13-head)
4. [Tạo và chuyển nhánh](#14-tạo-và-chuyển-nhánh)
5. [Chuyển nhánh khi có thay đổi chưa commit](#15-chuyển-nhánh-khi-có-thay-đổi-chưa-commit)
6. [Detached HEAD](#16-detached-head)
7. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần nhánh

- Làm tính năng mới mà không ảnh hưởng nhánh chính đang chạy ổn.
- Nhiều người, nhiều tính năng làm song song.
- Thử ý tưởng, không được thì bỏ cả nhánh.
- Sửa lỗi khẩn cấp trong khi tính năng đang làm dở.

Nhánh chính thường tên `main`. Mỗi tính năng, mỗi lần sửa lỗi một nhánh riêng, xong thì merge vào `main`.

---

## 1.2 Nhánh là một con trỏ

Nhánh chỉ là **một file nhỏ chứa mã của một commit**. Tạo nhánh không sao chép file nào. Kết quả thật:

```text
$ git branch feature/login
$ cat .git/refs/heads/feature/login
4f32a7e93a0d014cec5d23ad504f6926a648070a
$ git rev-parse --short HEAD
4f32a7e
```

Nhánh mới trỏ vào đúng commit hiện tại. Commit trên nhánh nào thì con trỏ nhánh đó **tự tiến lên** commit mới.

```text
          main
           │
 4f32a7e ◄─┘
     ▲
     └── 9b4745e  ◄── feature/login
```

---

## 1.3 HEAD

`HEAD` cho biết bạn **đang ở nhánh nào**. Kết quả thật:

```text
$ cat .git/HEAD
ref: refs/heads/main
$ git switch feature/login
Switched to branch 'feature/login'
$ cat .git/HEAD
ref: refs/heads/feature/login
```

`git branch` đánh dấu nhánh hiện tại bằng dấu `*`:

```text
* main
  feature/login
```

---

## 1.4 Tạo và chuyển nhánh

| Lệnh | Tác dụng |
|---|---|
| `git branch ten` | Tạo nhánh, vẫn ở nhánh cũ |
| `git switch ten` | Chuyển sang nhánh có sẵn |
| `git switch -c ten` | Tạo và chuyển luôn |
| `git switch -c ten main` | Tạo từ `main` dù đang ở nhánh khác |
| `git switch -` | Quay lại nhánh trước đó |
| `git checkout -b ten` | Lệnh cũ, tương đương `switch -c` |

Kết quả thật của `git switch -c feature/cart main` rồi `git branch -v`:

```text
Switched to a new branch 'feature/cart'
* feature/cart  4f32a7e Init
  feature/login 9b4745e Add login
  main          4f32a7e Init
```

Chuyển nhánh làm working tree đổi theo: file chỉ có ở nhánh kia sẽ biến mất, file khác nội dung sẽ đổi nội dung.

---

## 1.5 Chuyển nhánh khi có thay đổi chưa commit

Thay đổi chưa commit **đi theo** bạn sang nhánh mới nếu không xung đột. Kết quả thật khi `App.java` đang sửa dở:

```text
$ git switch feature/login
Switched to branch 'feature/login'
M	App.java
```

Nếu nhánh đích cũng sửa `App.java`, Git từ chối để không ghi đè. Kết quả thật:

```text
$ git switch feature/cart
error: Your local changes to the following files would be overwritten by checkout:
	App.java
Please commit your changes or stash them before you switch branches.
Aborting
```

Cách xử lý: commit, hoặc cất tạm bằng `git stash` ở phần 05, hoặc bỏ thay đổi bằng `git restore`.

---

## 1.6 Detached HEAD

Chuyển tới một **commit** thay vì một nhánh, kết quả thật:

```text
$ git checkout 4f32a7e
Note: switching to '4f32a7e'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>
```

Lúc này `.git/HEAD` chứa thẳng mã commit, không chứa tên nhánh. Commit thêm rồi quay về `main`, kết quả thật:

```text
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  a6a7f60 Experiment

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> a6a7f60
```

Commit `a6a7f60` không thuộc nhánh nào, sẽ bị dọn sau một thời gian. Muốn giữ: `git branch experiment a6a7f60`. Lỡ quên mã commit thì tìm lại bằng `git reflog`, ở phần 04.

---

## 1.7 Câu hỏi ôn tập

1. Kể bốn lý do dùng nhánh.
2. Nhánh được lưu thế nào? Tạo nhánh có sao chép file không?
3. `HEAD` là gì? Xem nó ở đâu?
4. `git branch ten` và `git switch -c ten` khác nhau thế nào?
5. Thay đổi chưa commit có đi theo khi chuyển nhánh không? Khi nào Git từ chối?
6. Detached HEAD là gì? Commit trong trạng thái này có mất không?
7. Giữ lại commit tạo trong detached HEAD thế nào?
