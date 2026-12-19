# 1. GitHub flow

## Mục lục

1. [Vì sao cần quy trình](#11-vì-sao-cần-quy-trình)
2. [Sáu bước của GitHub flow](#12-sáu-bước-của-github-flow)
3. [Đặt tên nhánh](#13-đặt-tên-nhánh)
4. [Giữ nhánh ngắn và mới](#14-giữ-nhánh-ngắn-và-mới)
5. [Các mô hình nhánh khác](#15-các-mô-hình-nhánh-khác)
6. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## 1.1 Vì sao cần quy trình

Năm người cùng push thẳng lên `main` sẽ gặp đủ thứ đã thấy ở các phần trước: push bị từ chối, xung đột, code lỗi lọt vào `main` mà không ai xem. Một quy trình chung trả lời:

- Làm việc ở đâu: nhánh riêng.
- Ai xem code trước khi vào `main`: review qua pull request.
- `main` có luôn chạy được không: có, nhờ review và CI.

---

## 1.2 Sáu bước của GitHub flow

```text
main ──●────────────────────────●──── luôn deploy được
        \                      /
         ●──●──●  push  PR  review  merge
         feature/search
```

| Bước | Lệnh hoặc hành động |
|---|---|
| 1. Tạo nhánh từ `main` mới nhất | `git switch main`, `git pull`, `git switch -c feature/search` |
| 2. Commit nhỏ, thường xuyên | `git add`, `git commit` |
| 3. Push nhánh | `git push -u origin feature/search` |
| 4. Mở pull request | Trên GitHub, hoặc `gh pr create` |
| 5. Review, CI, sửa theo góp ý | Commit thêm rồi `git push` |
| 6. Merge, xóa nhánh | Nút Merge trên GitHub, `git push origin --delete` hoặc tự xóa |

Sau bước 6, mọi người `git switch main`, `git pull`, và nhánh cục bộ đã merge có thể xóa bằng `git branch -d`.

---

## 1.3 Đặt tên nhánh

| Tiền tố | Dùng cho | Ví dụ |
|---|---|---|
| `feature/` hoặc `feat/` | Tính năng mới | `feature/search` |
| `fix/` hoặc `bugfix/` | Sửa lỗi | `fix/cart-total` |
| `hotfix/` | Sửa gấp trên bản đang chạy | `hotfix/1.0.1` |
| `docs/`, `chore/`, `refactor/` | Tài liệu, việc vặt, tái cấu trúc | `docs/git-notes` |

- Chữ thường, nối bằng dấu gạch ngang.
- Có thể kèm số issue: `fix/42-cart-total`.
- Một nhánh, một mục đích.

---

## 1.4 Giữ nhánh ngắn và mới

Nhánh sống càng lâu, càng lệch xa `main`, xung đột càng lớn.

- Chia tính năng lớn thành nhiều pull request nhỏ, mỗi cái vài trăm dòng.
- Cập nhật nhánh theo `main` thường xuyên: `git fetch`, rồi `git rebase origin/main` nếu nhánh chỉ mình bạn dùng, hoặc `git merge origin/main` nếu có người cùng làm.
- Tính năng chưa xong nhưng cần merge sớm: ẩn sau một cờ cấu hình, gọi là feature flag.

---

## 1.5 Các mô hình nhánh khác

| Mô hình | Ý chính | Hợp với |
|---|---|---|
| GitHub flow | `main` và nhánh tính năng ngắn | Web, dịch vụ deploy liên tục |
| Trunk-based | Commit lên `main` rất thường xuyên, nhánh sống vài giờ, dựa nhiều vào CI và feature flag | Nhóm có CI mạnh |
| Git flow | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Phần mềm phát hành theo phiên bản định kỳ |

Git flow có nhiều nhánh sống lâu, ngày nay ít dùng cho dịch vụ web. Người mới nên bắt đầu với GitHub flow.

---

## 1.6 Câu hỏi ôn tập

1. Quy trình làm việc nhóm giải quyết những vấn đề gì?
2. Kể sáu bước của GitHub flow và lệnh tương ứng.
3. Đặt tên nhánh sửa lỗi tổng tiền giỏ hàng, issue số 42, thế nào?
4. Vì sao nên giữ nhánh ngắn? Cập nhật nhánh theo `main` thế nào?
5. Feature flag dùng để làm gì?
6. So sánh GitHub flow, trunk-based và Git flow.
