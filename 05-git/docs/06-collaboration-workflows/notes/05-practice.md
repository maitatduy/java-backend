# 5. Thực hành

## Mục lục

1. [Cấu trúc thư mục gợi ý](#51-cấu-trúc-thư-mục-gợi-ý)
2. [Nội dung từng phần](#52-nội-dung-từng-phần)
3. [Lỗi thường gặp](#53-lỗi-thường-gặp)
4. [Thử nhanh với dòng lệnh](#54-thử-nhanh-với-dòng-lệnh)
5. [Bài tập](#55-bài-tập)
6. [Tự kiểm tra](#56-tự-kiểm-tra)

---

## 5.1 Cấu trúc thư mục gợi ý

```text
git-practice/
├── 00-introduction/
├── 01-basic-workflow/
├── 02-branching-and-merging/
├── 03-remote-repositories/
├── 04-rewriting-history/
├── 05-stash-tags-and-inspection/
└── 06-collaboration-workflows/
    ├── theory/
    │   ├── merge-strategies/       ba nhánh f1, f2, f3, mỗi nhánh ba commit
    │   ├── pr-review/              main..feature, hai và ba dấu chấm, pull/1/head
    │   └── fork/                   upstream.git, fork.git, bản clone me
    └── exercises/
        ├── ex01-github-flow/
        ├── ex02-branch-names/
        ├── ex03-pr-description/
        ├── ex04-review-locally/
        ├── ex05-commit-messages/
        ├── ex06-squash-merge/
        ├── ex07-rebase-merge/
        ├── ex08-branch-protection/
        ├── ex09-fork-sync/
        └── ex10-find-bug/
```

---

## 5.2 Nội dung từng phần

| Phần | Ghi chú tương ứng | Nên thể hiện |
|---|---|---|
| `merge-strategies` | Ghi chú 4 | `log --graph` sau ba cách merge, `not fully merged`, xung đột khi dùng lại nhánh đã squash |
| `pr-review` | Ghi chú 2 | `main..feature`, `diff` hai và ba dấu chấm, `merge-base` |
| `fork` | Ghi chú 4 | Hai remote, đồng bộ fast-forward, push nhánh lên fork |

---

## 5.3 Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|
| Pull request vài nghìn dòng, không ai review nổi | Gộp nhiều việc vào một nhánh | Chia nhỏ, một mục đích mỗi pull request |
| Pull request xung đột lớn với `main` | Nhánh sống quá lâu | Cập nhật theo `main` thường xuyên |
| Files changed có thay đổi lạ của người khác | Nhánh tạo từ `main` cũ, hoặc nhầm nhánh đích | Tạo nhánh từ `main` vừa pull, kiểm tra base |
| `branch -d` báo `not fully merged` sau khi squash | Commit squash là commit mới | Kiểm tra đã merge rồi `branch -D` |
| Xung đột với chính code của mình | Commit tiếp trên nhánh đã squash | Nhánh mới từ `main` |
| Lịch sử `main` đầy `wip`, `fix typo` | Merge commit hoặc rebase với commit chưa dọn | Squash, hoặc `rebase -i` trước |
| `main` của fork lệch với dự án gốc | Commit lên `main` của fork | Làm trên nhánh riêng, giữ `main` để đồng bộ |
| Fork không thấy commit mới của dự án gốc | Chưa có hoặc chưa fetch `upstream` | `remote add upstream`, `fetch upstream` |
| Issue không tự đóng | Không ghi `Closes #12` | Thêm vào mô tả pull request |

---

## 5.4 Thử nhanh với dòng lệnh

```text
git switch -c feature/search
git push -u origin feature/search
gh pr create --base main --fill
git log --oneline main..feature/search
git diff --stat main...feature/search
git merge --squash feature/search
git fetch upstream
git merge --ff-only upstream/main
```

---

## 5.5 Bài tập

1. **Một vòng GitHub flow**: tạo repository riêng trên GitHub, làm đủ sáu bước cho một tính năng nhỏ, merge và xóa nhánh.

2. **Đặt tên nhánh**: đặt tên cho năm việc: thêm thanh toán, sửa lỗi làm tròn tổng tiền ở issue 42, sửa gấp bản 1.2.0, cập nhật README, nâng phiên bản Spring Boot.

3. **Mô tả pull request**: viết mô tả cho pull request ở bài 1 theo ba câu làm gì, vì sao, kiểm tra thế nào, có `Closes #...`.

4. **Review ở máy**: tạo tình huống `main` có commit mới sau khi tạo nhánh. So sánh `diff` hai và ba dấu chấm, giải thích khác biệt.

5. **Commit message**: viết lại mười message trong một dự án cũ của bạn theo Conventional Commits.

6. **Squash merge**: mô phỏng squash, gặp `not fully merged`, rồi tái hiện xung đột khi dùng lại nhánh.

7. **Rebase merge**: dọn nhánh bằng `rebase -i` còn hai commit sạch, rồi rebase và fast-forward vào `main`.

8. **Bảo vệ nhánh**: trên repository GitHub ở bài 1, bật bắt buộc pull request và chặn push ép. Thử push thẳng lên `main`, ghi lại thông báo.

9. **Fork**: fork một repository công khai bất kỳ, thêm `upstream`, đồng bộ, tạo nhánh và push lên fork. Không cần mở pull request thật.

10. **Tìm bug**: quy trình của một nhóm như sau. Tìm năm vấn đề:

```text
- Mọi người push thẳng lên main, ai xong trước push trước.
- Nhánh tên: test, an-branch, new2.
- Một pull request gồm thanh toán, đổi giao diện và nâng Spring Boot.
- Message: "update", "fix", "ok".
- Sau squash merge, tiếp tục commit trên nhánh cũ cho tính năng tiếp theo.
```

---

## 5.6 Tự kiểm tra

Sau khi làm xong phần này, bạn nên trả lời được mà không nhìn tài liệu:

- Sáu bước GitHub flow, đặt tên nhánh, giữ nhánh ngắn, trunk-based và Git flow.
- Pull request, mô tả tốt, `main..feature`, hai và ba dấu chấm, `pull/1/head`, branch protection, CODEOWNERS.
- Cấu trúc message, Conventional Commits, `!` và `BREAKING CHANGE`.
- Ba cách merge trên GitHub, hệ quả của squash, quy trình fork với `upstream`.
