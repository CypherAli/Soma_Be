---
name: cms-publishing
description: Sửa dịch vụ ContentModule phía backend cho nháp, preview, xuất bản, lịch sử, snapshot công khai hoặc hợp đồng danh mục CMS.
---

# Phát hành CMS phía backend

1. Đọc [hợp đồng CMS](../../../../docs/CONTENT_API.md) và [quy tắc phát hành](../../../rules/cms/publishing.md). Xác định các client đọc endpoint và mã tài liệu bị ảnh hưởng.
2. Đối chiếu luồng ghi trong `src/content/` với trường phiên bản, lịch sử và cách hủy cache. Kiểm tra dữ liệu phát hành cũ vẫn đọc được sau khi đổi.
3. Khi đổi danh mục hoặc snapshot, kiểm tra đầu đọc bên web và form bên BO. Dùng [qa-api](../../quality/qa-api/SKILL.md) với các test `content.*.spec.ts` liên quan và thử luồng liên repo với dữ liệu local khi cần.
