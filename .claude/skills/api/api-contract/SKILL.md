---
name: api-contract
description: Thiết kế, sửa hoặc review hợp đồng HTTP của backend Soma. Dùng cho DTO, response, phân trang, mã lỗi, Swagger và điểm tích hợp web, mobile hoặc back office.
---

# Hợp đồng API Soma

1. Xác định controller và client đang gọi API. Đối chiếu [CMS](../../../../docs/CONTENT_API.md), [mobile](../../../../docs/MOBILE_API.md) hoặc README theo luồng.
2. So sánh request, response, mã lỗi, quyền và semantics của giá trị null/thiếu trước khi sửa. Giữ tương thích với client đang dùng, hoặc ghi rõ lộ trình nếu hợp đồng phải đổi.
3. Cập nhật DTO, mô tả Swagger và tài liệu hợp đồng liên quan. Khi cần đổi nhiều repo, đọc `AGENTS.md` của client bị ảnh hưởng.
4. Dùng [qa-api](../../quality/qa-api/SKILL.md) kiểm tra response thực tế và hành vi của caller.
