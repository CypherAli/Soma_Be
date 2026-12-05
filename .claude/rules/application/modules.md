---
paths:
  - "src/**/*.module.ts"
  - "src/**/*.service.ts"
---

# Ranh giới module NestJS

- Đặt nghiệp vụ trong module sở hữu dữ liệu và tái dùng provider đã export. Khi thêm đường phụ thuộc giữa module, xem khai báo `imports`, `exports` và test khởi tạo tương ứng.
- Giữ giao dịch và các bước cùng cập nhật một trạng thái trong luồng nghiệp vụ chung để các caller nhận cùng hành vi.
