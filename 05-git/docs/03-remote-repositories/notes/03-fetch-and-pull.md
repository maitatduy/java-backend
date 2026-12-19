# 3. Fetch và pull

## Mục lục

1. [Fetch và pull khác nhau thế nào](#31-fetch-và-pull-khác-nhau-thế-nào)
2. [Ahead, behind, diverged](#32-ahead-behind-diverged)
3. [Pull fast-forward](#33-pull-fast-forward)
4. [Pull khi hai bên đã tách nhau](#34-pull-khi-hai-bên-đã-tách-nhau)
5. [Pull bằng merge hay rebase](#35-pull-bằng-merge-hay-rebase)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Fetch và pull khác nhau thế nào

| | `git fetch` | `git pull` |
|---|---|---|
| Tải commit mới về | Có | Có |
| Cập nhật `origin/main` | Có | Có |
| Đổi nhánh `main` và file của bạn | **Không** | Có |
| Tương đương | | `fetch` rồi `merge` hoặc `rebase` |

`fetch` luôn an toàn: xem máy chủ có gì mới trước, rồi mới quyết định gộp.

---

## 3.2 Ahead, behind, diverged

Bình push `Add cart`. Trên máy An, trước khi fetch, kết quả thật:

```text
$ git status
On branch main
Your branch is up to date with 'origin/main'.
```

`up to date` ở đây chỉ so với `origin/main` **cũ** trong máy. Sau `git fetch`:

```text
From ../server
   fa02b4d..ed2372e  main       -> origin/main
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
```

Ba tình huống, kết quả thật:

| Tình huống | `git status` |
|---|---|
| Bạn có commit chưa push | `Your branch is ahead of 'origin/main' by 1 commit.` |
| Máy chủ có commit mới | `Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.` |
| Cả hai đều có commit mới | `Your branch and 'origin/main' have diverged, and have 1 and 1 different commits each, respectively.` |

---

## 3.3 Pull fast-forward

An chỉ bị behind, kết quả thật:

```text
$ git pull
Updating fa02b4d..ed2372e
Fast-forward
 Cart.java | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 Cart.java
```

Giống merge fast-forward ở phần 02: `main` chỉ dời lên `origin/main`.

---

## 3.4 Pull khi hai bên đã tách nhau

An commit `An work`, Bình commit `Binh work` và push trước. An `git pull`, kết quả thật với Git 2.56 khi chưa cấu hình:

```text
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint:
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
...
fatal: Need to specify how to reconcile divergent branches.
```

Git bắt bạn chọn cách gộp. Chưa có gì thay đổi.

---

## 3.5 Pull bằng merge hay rebase

**Rebase**: đặt commit của bạn lên **sau** commit trên máy chủ. Kết quả thật:

```text
$ git pull --rebase
Successfully rebased and updated refs/heads/main.
$ git log --oneline --graph -4
* f400286 An work
* 29c8347 Binh work
* ed2372e Add cart
* fa02b4d Init
```

Lịch sử thẳng. Commit `An work` được tạo lại với mã mới.

**Merge**: tạo merge commit. Kết quả thật trên máy Bình:

```text
$ git pull --no-rebase
Merge made by the 'ort' strategy.
$ git log --oneline --graph -4
*   4ca6ab1 Merge branch 'main' of C:/.../gl/t07/server
|\  
| * e540a35 X
| * f400286 An work
* | 9000762 Y
|/  
```

Mỗi lần pull lại sinh một merge commit kiểu `Merge branch 'main' of ...` không mang thông tin gì, làm lịch sử rối.

| Cấu hình | Khi tách nhau |
|---|---|
| `pull.rebase true` | Rebase, lịch sử thẳng, nhiều nhóm chọn |
| `pull.rebase false` | Merge |
| `pull.ff only` | Báo lỗi, bạn tự quyết |

Cấu hình một lần: `git config --global pull.rebase true`. Rebase gặp xung đột thì xử lý giống merge, phần 04 nói kỹ về rebase.

---

## 3.6 Câu hỏi ôn tập

1. `fetch` và `pull` khác nhau thế nào? Lệnh nào luôn an toàn?
2. Vì sao `git status` báo `up to date` dù máy chủ đã có commit mới?
3. Đọc ba thông báo ahead, behind, diverged.
4. Pull khi chỉ bị behind thì xảy ra gì?
5. Vì sao Git 2.56 từ chối pull khi hai bên đã tách nhau?
6. `pull --rebase` và `pull --no-rebase` cho lịch sử thế nào?
7. Đặt mặc định pull bằng rebase thế nào?
