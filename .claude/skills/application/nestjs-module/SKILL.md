---
name: nestjs-module
description: Thêm hoặc sửa module, service, controller, DTO và luồng nghiệp vụ NestJS trong soma_be. Dùng để tìm điểm triển khai và tái dùng kiến trúc sẵn có.
---

# Thay đổi nghiệp vụ NestJS

1. Tìm module sở hữu luồng. Đọc module, controller, service, DTO và test lân cận. Đối chiếu các thiết lập chung trong `src/main.ts`.
2. Đặt xử lý HTTP và kiểm tra dữ liệu đầu vào theo mẫu của controller/DTO. Đặt bất biến nghiệp vụ và giao dịch vào service. Tái dùng provider qua module đã export nó.
3. Nếu thay đổi kết quả mà client nhận, dùng [api-contract](../../api/api-contract/SKILL.md). Nếu thay schema, giao dịch hoặc backfill, dùng [prisma-data](../../data/prisma-data/SKILL.md).
4. Dùng [qa-api](../../quality/qa-api/SKILL.md) chọn kiểm tra cho luồng và module đã thay đổi.
