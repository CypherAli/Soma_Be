---
paths:
  - "prisma/**"
  - "prisma.config.ts"
  - "src/prisma/**"
---

# Dữ liệu Prisma

- Kiểm tra ảnh hưởng đến hàng hiện có và các client đang chạy trước khi thêm ràng buộc. Giữ lịch sử migration đã áp dụng, thêm migration mới khi cần thay đổi schema.
- Giữ mã gắn với atlas/model và nguồn của dữ liệu y khoa. Dùng môi trường local/test có chủ đích khi xác minh migration hoặc lệnh ghi dữ liệu.
