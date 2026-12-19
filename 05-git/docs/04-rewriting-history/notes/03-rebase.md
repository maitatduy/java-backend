# 3. rebase

## Mục lục

1. [rebase làm gì](#31-rebase-làm-gì)
2. [Rebase nhánh lên main](#32-rebase-nhánh-lên-main)
3. [Xung đột khi rebase](#33-xung-đột-khi-rebase)
4. [Rebase tương tác](#34-rebase-tương-tác)
5. [fixup và autosquash](#35-fixup-và-autosquash)
6. [Merge hay rebase](#36-merge-hay-rebase)
7. [Câu hỏi ôn tập](#37-câu-hỏi-ôn-tập)

---

## 3.1 rebase làm gì

`git rebase main` lấy các commit của nhánh hiện tại, **đặt lại** chúng lên đầu `main`, từng commit một. Mỗi commit được tạo mới nên có mã mới.

---

## 3.2 Rebase nhánh lên main

Trước, kết quả thật của `log --graph --all`:

```text
* ad561bf Login validation
* f026f6c Login form
| * 6d45ce1 Main update
|/  
* cca5e8e Base
```

Đứng ở `feature/login`, kết quả thật:

```text
$ git rebase main
Successfully rebased and updated refs/heads/feature/login.
$ git log --oneline --graph --all
* ed20c62 Login validation
* 9cf2aef Login form
* 6d45ce1 Main update
* cca5e8e Base
```

- Lịch sử thẳng, như thể `feature/login` được tạo sau `Main update`.
- Hai commit có mã mới: `f026f6c` thành `9cf2aef`, `ad561bf` thành `ed20c62`.

Sau đó merge vào `main` sẽ là fast-forward, kết quả thật:

```text
$ git switch main
$ git merge feature/login
Updating 6d45ce1..ed20c62
Fast-forward
```

---

## 3.3 Xung đột khi rebase

Cả hai nhánh tạo `P.txt` với nội dung khác nhau. Kết quả thật:

```text
$ git rebase main
CONFLICT (add/add): Merge conflict in P.txt
error: could not apply 413798f... Price 200
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

| Lệnh | Tác dụng |
|---|---|
| Sửa file, `git add`, `git rebase --continue` | Tiếp tục với commit kế |
| `git rebase --skip` | Bỏ commit đang lỗi |
| `git rebase --abort` | Quay về như trước khi rebase |

Kết quả thật sau khi sửa và tiếp tục:

```text
$ git add P.txt
$ git rebase --continue
[detached HEAD c3e4de3] Price 200
Successfully rebased and updated refs/heads/feature/price.
```

Nhánh có mười commit thì có thể phải giải quyết xung đột tới mười lần, mỗi commit một lần. Merge chỉ giải quyết một lần.

---

## 3.4 Rebase tương tác

Dọn năm commit lộn xộn trước khi mở pull request:

```text
6afee49 add search api
205f579 Add debug print
49ec3f4 fix typo
c2bb5a0 wip
9239a3f Add search box
```

`git rebase -i HEAD~5` mở danh sách việc cần làm. Kết quả thật, đã sửa lệnh ở đầu mỗi dòng:

```text
pick 9239a3f # Add search box
squash c2bb5a0 # wip
fixup 49ec3f4 # fix typo
drop 205f579 # Add debug print
reword 6afee49 # add search api
```

| Lệnh | Tác dụng |
|---|---|
| `pick` | Giữ nguyên |
| `reword` | Giữ, sửa message |
| `squash` | Gộp vào commit trước, gộp cả message |
| `fixup` | Gộp vào commit trước, bỏ message |
| `drop` | Bỏ commit |
| `edit` | Dừng lại để sửa commit |

Đổi thứ tự các dòng để đổi thứ tự commit. Kết quả thật sau khi lưu:

```text
56952a3 Add search API
f2abfdf Add search box
55adfe9 Base
```

Năm commit còn hai, message sạch, commit debug đã bỏ.

---

## 3.5 fixup và autosquash

Phát hiện lỗi nhỏ trong `Add search box` sau khi đã có commit khác phía trên. Kết quả thật:

```text
$ git commit --fixup=f2abfdf
[main a47a15e] fixup! Add search box
```

Rebase với `--autosquash`, Git tự xếp commit `fixup!` ngay dưới commit đích. Danh sách việc, kết quả thật:

```text
pick f2abfdf # Add search box
fixup a47a15e # fixup! Add search box
pick 56952a3 # Add search API
```

Bật mặc định: `git config --global rebase.autoSquash true`.

---

## 3.6 Merge hay rebase

| | Merge | Rebase |
|---|---|---|
| Lịch sử | Giữ đúng như đã xảy ra, có merge commit | Thẳng, gọn |
| Mã commit | Không đổi | Đổi |
| Xung đột | Giải quyết một lần | Có thể nhiều lần |
| Commit đã push dùng chung | An toàn | **Không** được |

Cách dùng phổ biến:

- Rebase nhánh **của mình** lên `main` mới nhất, dọn commit bằng `-i` trước khi mở pull request.
- Merge nhánh tính năng vào `main`.
- `git pull --rebase` cho commit cục bộ chưa push, như phần 03.

---

## 3.7 Câu hỏi ôn tập

1. `git rebase main` làm gì với các commit của nhánh hiện tại?
2. Vì sao commit sau rebase có mã mới?
3. Sau khi rebase, merge vào `main` là kiểu merge gì?
4. Ba lựa chọn khi rebase bị xung đột là gì?
5. Kể sáu lệnh trong rebase tương tác.
6. `squash` và `fixup` khác nhau thế nào?
7. Dùng `--fixup` và `--autosquash` thế nào?
8. Khi nào merge, khi nào rebase?
