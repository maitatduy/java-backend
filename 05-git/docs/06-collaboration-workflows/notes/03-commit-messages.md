# 3. Commit message

## Mục lục

1. [Vì sao message quan trọng](#31-vì-sao-message-quan-trọng)
2. [Cấu trúc một message tốt](#32-cấu-trúc-một-message-tốt)
3. [Conventional Commits](#33-conventional-commits)
4. [Thay đổi phá vỡ tương thích](#34-thay-đổi-phá-vỡ-tương-thích)
5. [Ví dụ tốt và chưa tốt](#35-ví-dụ-tốt-và-chưa-tốt)
6. [Câu hỏi ôn tập](#36-câu-hỏi-ôn-tập)

---

## 3.1 Vì sao message quan trọng

Ở phần 05, `log --grep`, `blame` và `bisect` đều dẫn tới một commit. Lúc đó message là thứ duy nhất giải thích **vì sao** code như vậy. `fix`, `update`, `wip` không giúp được gì.

---

## 3.2 Cấu trúc một message tốt

```text
feat(cart): apply bulk discount            dòng tiêu đề, khoảng 50 ký tự

Orders with more than 10 items get 5 off   thân: vì sao, ngắt dòng khoảng 72 ký tự
per order.

Closes #42                                 chân: issue, BREAKING CHANGE
```

Tạo bằng nhiều `-m`, mỗi `-m` là một đoạn. Kết quả thật:

```text
$ git commit -m "feat(cart): apply bulk discount" -m "Orders with more than 10 items get 5 off per order." -m "Closes #42"
$ git log -1 --format=%B
feat(cart): apply bulk discount

Orders with more than 10 items get 5 off per order.

Closes #42

$ git log --oneline -1
3c14ab2 feat(cart): apply bulk discount
```

`--oneline` chỉ hiện dòng tiêu đề, vì vậy tiêu đề phải tự đủ nghĩa.

Quy tắc dòng tiêu đề:

- Thể mệnh lệnh: `add`, không phải `added` hay `adds`.
- Không chấm câu ở cuối.
- Nói **cái gì**, thân nói **vì sao**. Diff đã cho biết **thế nào**.

---

## 3.3 Conventional Commits

Dạng `type(scope): mô tả`. Repository này cũng dùng quy ước đó.

| Type | Dùng khi |
|---|---|
| `feat` | Thêm tính năng |
| `fix` | Sửa lỗi |
| `docs` | Chỉ tài liệu |
| `test` | Thêm, sửa test |
| `refactor` | Đổi cấu trúc code, không đổi hành vi |
| `perf` | Tăng hiệu năng |
| `style` | Định dạng, không đổi logic |
| `build`, `ci` | Công cụ build, cấu hình CI |
| `chore` | Việc vặt khác |

`scope` là phần bị ảnh hưởng, tùy chọn: `feat(search)`, `fix(cart)`, `docs(java-core)`.

Lợi ích:

- Đọc lịch sử nhanh, lọc được: `git log --oneline --grep="^feat"`.
- Công cụ sinh changelog và tự tăng số phiên bản: `feat` tăng MINOR, `fix` tăng PATCH.
- Kiểm tra tự động bằng hook `commit-msg` ở phần 07.

---

## 3.4 Thay đổi phá vỡ tương thích

Thêm `!` sau type, hoặc ghi `BREAKING CHANGE:` ở chân:

```text
feat(api)!: remove v1 endpoints

BREAKING CHANGE: clients must call /api/v2.
```

Theo Semantic Versioning ở phần 05, thay đổi này tăng MAJOR.

---

## 3.5 Ví dụ tốt và chưa tốt

| Chưa tốt | Tốt hơn |
|---|---|
| `fix` | `fix(cart): round total to 2 decimals` |
| `update code` | `refactor(order): extract price calculation` |
| `Added login.` | `feat(auth): add login form` |
| `wip`, `asdf` | Dọn bằng `rebase -i` trước khi mở pull request |
| `fix bug and add search and update readme` | Tách thành ba commit |

---

## 3.6 Câu hỏi ôn tập

1. Vì sao message quan trọng khi dùng `blame` và `bisect`?
2. Ba phần của một message là gì? Tạo message nhiều đoạn bằng lệnh nào?
3. Kể ba quy tắc cho dòng tiêu đề.
4. Kể sáu type của Conventional Commits.
5. `scope` là gì? Cho ví dụ.
6. Đánh dấu thay đổi phá vỡ tương thích thế nào? Tăng phần nào của số phiên bản?
7. Sửa lại message `fix bug and add search`.
