# 4. Push bị từ chối và xác thực

## Mục lục

1. [Push bị từ chối vì máy chủ có commit mới](#41-push-bị-từ-chối-vì-máy-chủ-có-commit-mới)
2. [Push bị từ chối sau khi sửa lịch sử](#42-push-bị-từ-chối-sau-khi-sửa-lịch-sử)
3. [force và force-with-lease](#43-force-và-force-with-lease)
4. [Xác thực qua HTTPS](#44-xác-thực-qua-https)
5. [Xác thực qua SSH](#45-xác-thực-qua-ssh)
6. [Câu hỏi ôn tập](#46-câu-hỏi-ôn-tập)

---

## 4.1 Push bị từ chối vì máy chủ có commit mới

Bình push trước, An push sau, kết quả thật:

```text
$ git push
To ../server.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '../server.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
```

Git không cho push đè lên commit của người khác. Cách sửa: `git pull --rebase` rồi `git push`, như ghi chú 3.

---

## 4.2 Push bị từ chối sau khi sửa lịch sử

An push `Add F`, sau đó `commit --amend` đổi message. Commit trên máy và trên máy chủ giờ khác nhau. Kết quả thật:

```text
$ git push
To ../server.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to '../server.git'
```

Đây là lý do không amend hay rebase commit **đã push lên nhánh dùng chung**.

---

## 4.3 force và force-with-lease

Trên nhánh **của riêng bạn**, ví dụ nhánh tính năng chưa ai dùng, có thể ghi đè:

| Lệnh | Hành vi |
|---|---|
| `git push --force` | Ghi đè bất kể máy chủ đang có gì |
| `git push --force-with-lease` | Chỉ ghi đè nếu máy chủ vẫn đúng như lần fetch cuối |

Máy chủ không đổi, kết quả thật:

```text
$ git push --force-with-lease
To ../server.git
 + 2c036ae...a49cd43 main -> main (forced update)
```

Bình vừa push `Binh B2`, An chưa fetch mà lại amend và push ép, kết quả thật:

```text
$ git push --force-with-lease
To ../server.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to '../server.git'
```

`--force-with-lease` cứu commit của Bình. `--force` thì sẽ **xóa mất** commit đó trên máy chủ.

Quy tắc:

- Không bao giờ push ép lên `main` hay nhánh dùng chung.
- Nếu phải ép trên nhánh của mình, luôn dùng `--force-with-lease`.
- GitHub có thể bật **branch protection** để chặn push ép lên `main`.

---

## 4.4 Xác thực qua HTTPS

Từ năm 2021, GitHub không nhận mật khẩu tài khoản khi push qua HTTPS. Thay vào đó dùng:

| Cách | Ghi chú |
|---|---|
| Personal access token | Tạo trong Settings, Developer settings. Dán vào chỗ hỏi mật khẩu |
| Git Credential Manager | Đi kèm Git cho Windows, mở trình duyệt để đăng nhập, lưu thông tin an toàn |
| GitHub CLI | `gh auth login` cấu hình luôn cho Git |

Không đưa token vào URL như `https://token@github.com/...`, vì nó sẽ nằm trong `.git/config` và lịch sử lệnh.

---

## 4.5 Xác thực qua SSH

Tạo cặp khóa. Lệnh dưới ghi vào thư mục hiện tại bằng `-f` để thử, kết quả thật:

```text
$ ssh-keygen -t ed25519 -C "an@example.com" -f ./demo_key -N ""
Generating public/private ed25519 key pair.
Your identification has been saved in ./demo_key
Your public key has been saved in ./demo_key.pub
The key fingerprint is:
SHA256:vulRSM1g5R+YRDaFyHk+RtjrqaRaRFLQrYClzauvOw4 an@example.com
```

Dùng thật thì bỏ `-f` và `-N ""`: khóa lưu vào `~/.ssh`, và nên đặt passphrase khi được hỏi.

| File | Dùng |
|---|---|
| Khóa bí mật, mặc định `~/.ssh/id_ed25519` | Giữ trên máy, **không bao giờ** gửi cho ai |
| Khóa công khai, đuôi `.pub` | Dán vào GitHub, Settings, SSH and GPG keys |

Nội dung khóa công khai bắt đầu bằng `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5...`. Sau khi thêm vào GitHub, kiểm tra bằng `ssh -T git@github.com`, rồi dùng URL dạng `git@github.com:an/shop.git`.

Đổi repository đang dùng HTTPS sang SSH: `git remote set-url origin git@github.com:an/shop.git`.

---

## 4.6 Câu hỏi ôn tập

1. `rejected (fetch first)` nghĩa là gì? Sửa thế nào?
2. Vì sao push bị `non-fast-forward` sau khi amend commit đã push?
3. `--force` và `--force-with-lease` khác nhau thế nào? Khi nào lease báo `stale info`?
4. Kể ba quy tắc khi push ép.
5. GitHub có nhận mật khẩu tài khoản khi push qua HTTPS không? Dùng gì thay thế?
6. Khóa bí mật và khóa công khai SSH dùng thế nào?
7. Đổi remote từ HTTPS sang SSH bằng lệnh nào?
