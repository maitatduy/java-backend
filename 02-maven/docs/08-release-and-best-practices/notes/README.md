# Notes: Phát hành và thực hành tốt

Ghi chú chi tiết cho phần 08-release-and-best-practices của module Maven, đi kèm bộ trang tóm tắt trong thư mục `images`.

## Mục lục

| STT | Ghi chú | Nội dung chính |
|---|---|---|
| 1 | [Deploy và distributionManagement](01-deploy-and-distribution.md) | Phát hành lên kho, `distributionManagement`, kho release và snapshot, xác thực, Maven Central |
| 2 | [Quản lý phiên bản và phát hành](02-versioning-and-releasing.md) | Semantic Versioning, quy trình phát hành thủ công, `maven-release-plugin`, cập nhật thư viện |
| 3 | [Kiểm soát chất lượng build](03-build-quality-checks.md) | Enforcer, `dependency:analyze`, quét lỗ hổng bảo mật, build tái lập được |
| 4 | [CI và xử lý sự cố](04-ci-and-troubleshooting.md) | Maven trong GitHub Actions, cache, danh sách việc nên làm, bảng tra lỗi tổng hợp |
| 5 | [Thực hành](05-practice.md) | Cấu trúc thư mục, các dự án nên tạo, lỗi thường gặp, bài tập |

## Trang tóm tắt

| Trang | Chủ đề |
|---|---|
| `images/00-cover.png` | Trang bìa |
| `images/01-page.png` | Deploy, phiên bản, phát hành, mục 1 đến 10 |
| `images/02-page.png` | Kiểm soát chất lượng, CI, xử lý sự cố, mục 11 đến 20 |

## Kiến thức cần có

- [Repository từ xa](../../03-repositories/notes/03-remote-repositories-and-mirrors.md): kho release và snapshot.
- [settings.xml](../../03-repositories/notes/04-settings-xml.md): thẻ `servers`.
- [Plugin đóng gói](../../05-plugins/notes/04-packaging-plugins.md): jar mã nguồn, javadoc.
- [Dự án nhiều module](../../06-multi-module/notes/README.md): `${revision}`, parent.

## Cách học gợi ý

1. Xem trang tóm tắt để nắm bức tranh tổng thể.
2. Đọc lần lượt từng ghi chú theo thứ tự trên.
3. Dựng một kho Nexus hoặc dùng thư mục làm kho file để thử `deploy` thật.
4. Thêm enforcer vào một dự án cũ của bạn, sửa cho tới khi mọi luật đều qua.
5. Trả lời lại các câu hỏi ôn tập cuối mỗi ghi chú mà không nhìn tài liệu.
