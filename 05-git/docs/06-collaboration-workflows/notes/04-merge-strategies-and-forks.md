# 4. Cách merge và fork

## Mục lục

1. [Ba nút merge trên GitHub](#41-ba-nút-merge-trên-github)
2. [Create a merge commit](#42-create-a-merge-commit)
3. [Squash and merge](#43-squash-and-merge)
4. [Rebase and merge](#44-rebase-and-merge)
5. [Chọn cách nào](#45-chọn-cách-nào)
6. [Quy trình fork](#46-quy-trình-fork)
7. [Câu hỏi ôn tập](#47-câu-hỏi-ôn-tập)

---

## 4.1 Ba nút merge trên GitHub

Nút Merge trên GitHub có ba lựa chọn. Ghi chú này mô phỏng từng cách bằng lệnh Git trên máy, với nhánh có ba commit:

```text
feat(search): add search box
wip
fix typo
```

---

## 4.2 Create a merge commit

Tương đương `merge --no-ff`. Kết quả thật:

```text
$ git merge --no-ff f1 -m "Merge pull request #1 from an/f1"
$ git log --oneline --graph -6
*   84a1dd0 Merge pull request #1 from an/f1
|\  
| * 56f82f5 fix typo
| * 7fed79f wip
| * f945c19 feat(search): add search box
|/  
* cf657c3 docs: add readme
```

Giữ đủ mọi commit, kể cả `wip`, `fix typo`. Gỡ cả pull request bằng `revert -m 1` như phần 04.

---

## 4.3 Squash and merge

Gộp mọi commit của nhánh thành **một** commit trên `main`. Kết quả thật:

```text
$ git merge --squash f2
Squash commit -- not updating HEAD
 S.txt | 3 +++
$ git status -s
A  S.txt
$ git commit -m "feat(search): add search box (#2)"
$ git log --oneline -3
43d3cf1 feat(search): add search box (#2)
cf657c3 docs: add readme
2607565 chore: init project
```

- `main` thẳng, mỗi pull request một commit, tiêu đề lấy từ pull request.
- Commit lẻ như `wip` biến mất khỏi `main`.

Hệ quả thường gặp: Git không coi nhánh đã merge, vì commit trên `main` là commit mới. Kết quả thật:

```text
$ git branch -d f2
error: the branch 'f2' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D f2'
```

Sau khi kiểm tra pull request đã merge, xóa bằng `-D`.

Đừng tiếp tục commit trên nhánh đã squash. Thử thật: thêm commit `feat(search): add filter` lên `f2` rồi merge lại vào `main`:

```text
$ git merge f2
Auto-merging S.txt
CONFLICT (add/add): Merge conflict in S.txt
```

Xung đột với chính code của mình, vì Git không biết ba commit cũ đã nằm trong commit squash. Việc tiếp theo nên làm trên nhánh mới tạo từ `main`.

---

## 4.4 Rebase and merge

Đặt lại các commit của nhánh lên đầu `main`, rồi fast-forward. Kết quả thật:

```text
$ git rebase main
$ git switch main
$ git merge --ff-only f3
Updating cf657c3..e81de28
Fast-forward
$ git log --oneline -4
e81de28 fix typo
653a68b wip
cba550b feat(search): add search box
cf657c3 docs: add readme
```

Lịch sử thẳng nhưng giữ đủ từng commit. Hợp với nhánh đã được dọn sạch bằng `rebase -i`.

---

## 4.5 Chọn cách nào

| Cách | Lịch sử `main` | Hợp khi |
|---|---|---|
| Merge commit | Đủ commit, có nhánh rẽ | Muốn giữ nguyên lịch sử, dễ revert cả tính năng |
| Squash | Một commit cho mỗi pull request | Commit lẻ lộn xộn. Phổ biến nhất |
| Rebase | Đủ commit, thẳng | Mỗi commit đã sạch, có ý nghĩa riêng |

Nhóm nên thống nhất một cách và tắt các nút còn lại trong Settings của repository.

---

## 4.6 Quy trình fork

Đóng góp vào dự án không có quyền push, ví dụ thư viện mã nguồn mở:

```text
upstream.git   dự án gốc, chỉ đọc
    │ fork trên GitHub
fork.git       bản sao của bạn, có quyền push, gọi là origin
    │ clone
me/            máy bạn
```

Thêm remote `upstream`, kết quả thật:

```text
$ git remote add upstream ../upstream.git
$ git remote -v
origin	.../fork.git (fetch)
origin	.../fork.git (push)
upstream	../upstream.git (fetch)
upstream	../upstream.git (push)
```

Dự án gốc có commit mới, đồng bộ, kết quả thật:

```text
$ git fetch upstream
From ../upstream
 * [new branch]      main       -> upstream/main
$ git switch main
$ git merge --ff-only upstream/main
Updating 76c334f..ac56642
Fast-forward
$ git push origin main
   76c334f..ac56642  main -> main
$ git switch fix-typo
$ git rebase main
Successfully rebased and updated refs/heads/fix-typo.
$ git push -u origin fix-typo
 * [new branch]      fix-typo -> fix-typo
```

Sau đó mở pull request từ `fix-typo` của fork vào `main` của dự án gốc. Không commit lên `main` của fork, giữ nó giống `upstream/main` để đồng bộ luôn là fast-forward.

---

## 4.7 Câu hỏi ôn tập

1. Ba nút merge trên GitHub tương đương lệnh Git nào?
2. Squash and merge cho lịch sử thế nào? Vì sao `branch -d` báo `not fully merged` sau đó?
3. Vì sao không nên tiếp tục commit trên nhánh đã squash?
4. Rebase and merge khác squash thế nào?
5. Khi nào chọn mỗi cách?
6. `origin` và `upstream` trong quy trình fork trỏ tới đâu?
7. Đồng bộ fork với dự án gốc thế nào?
8. Vì sao không commit lên `main` của fork?
