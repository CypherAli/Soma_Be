---
name: prisma-data
description: Sửa dữ liệu và database của soma_be. Dùng cho schema Prisma, migration SQL, transaction, index, seed và backfill.
---

# Dữ liệu và migration Prisma

1. Đọc `prisma/schema.prisma`, migration liên quan, hàm truy cập dữ liệu và test. Xác định dữ liệu đã tồn tại, mặc định, quan hệ và ràng buộc mà code đang dựa vào.
2. Khi đối tượng cũ cần giá trị mới, xác định cách điền dữ liệu và thứ tự áp ràng buộc. Kiểm tra khả năng chạy lại cho backfill hoặc tác vụ có thể bị gián đoạn.
3. Thay schema và tạo migration theo quy trình repo khi cần. Chạy `npm run prisma:generate` nếu code dùng client mới. Đối chiếu migration với cơ sở dữ liệu local/test đã xác định trước khi áp dụng.
4. Khi cập nhật dữ liệu giải phẫu, đối chiếu mã liên quan ở client và nguồn trích dẫn thật. Xem [quy tắc dữ liệu](../../../rules/data/data.md) trước khi chỉnh seed hoặc corpus.
