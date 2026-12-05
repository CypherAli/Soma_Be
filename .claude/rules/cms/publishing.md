---
paths:
  - "src/content/**"
  - "docs/CONTENT_API.md"
---

# Phát hành nội dung CMS

- Dùng phiên bản bản ghi khi ghi đè và giữ phản hồi xung đột theo hợp đồng. Các thay đổi nội dung có nhật ký giữ cập nhật và nhật ký trong cùng giao dịch.
- Tách dữ liệu nháp, bản xem trước và snapshot công khai. Sau khi thay trạng thái xuất bản, xóa cache theo cơ chế đang dùng của `ContentModule`.
