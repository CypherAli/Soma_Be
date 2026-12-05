---
paths:
  - "src/**/*.controller.ts"
  - "src/**/*.dto.ts"
  - "src/**/dto/**/*.ts"
  - "src/main.ts"
---

# Ranh giới HTTP

- Giữ đường dẫn, mã lỗi và payload đã được client sử dụng khi yêu cầu không đổi hợp đồng.
- Đối chiếu DTO thực thi và mô tả Swagger. Giữ kiểm tra quyền ở backend cho các hành động quản trị và dữ liệu thuộc tài khoản.
