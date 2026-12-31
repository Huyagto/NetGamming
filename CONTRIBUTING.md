# Hướng dẫn đóng góp

## Quy ước commit

Dùng Conventional Commits, mô tả ngắn gọn thay đổi bằng tiếng Anh và giữ mỗi commit tập trung vào một mục đích:

```text
<type>(<scope>): <summary>
```

Ví dụ: `feat(accounts): add member search`, `fix: validate session duration`, `docs: update setup guide`, `refactor: separate data access`, `chore: organize solution files`.

Các type thường dùng: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `style`, `perf`, `build`, `ci`. Scope có thể bỏ nếu không cần. Dùng động từ chủ động; tránh message chung chung như `update`, `fix bug` hoặc `final`.

## Nhánh và pull request

- Tạo nhánh từ `main`: `feat/<ten-ngan>`, `fix/<ten-ngan>`, `docs/<ten-ngan>` hoặc `chore/<ten-ngan>`.
- Mỗi pull request tập trung vào một thay đổi và mô tả cách kiểm tra.
- Giữ mã nguồn trong thư mục solution hiện có; cập nhật hướng dẫn nếu thay đổi cấu trúc hoặc cách chạy.
- Không commit credentials, dữ liệu người dùng hoặc file build tạm.

## Kiểm tra

Build và chạy thử phần bị thay đổi trước khi gửi; nêu rõ kết quả và môi trường.