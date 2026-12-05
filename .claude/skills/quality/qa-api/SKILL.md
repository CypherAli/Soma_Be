---
name: qa-api
description: Kiểm thử backend Soma bằng Jest, kiểm tra HTTP hoặc xác minh hành vi dữ liệu trên môi trường local/test. Dùng khi review hoặc bàn giao thay đổi API hay nghiệp vụ.
---

# Kiểm thử backend Soma

1. Chọn test theo hợp đồng cần bảo toàn. Với service, chạy `npm test -- --runInBand <tên-file-test>`. Với HTTP, dùng `npm run test:e2e` nếu môi trường test phù hợp và đối chiếu các test HTTP gần controller.
2. Với thay đổi DTO/response, kiểm tra dữ liệu hợp lệ và lỗi đầu vào từ hành vi đã được định nghĩa. Với migration, xác minh dữ liệu cũ còn đọc được và giữ đúng các giá trị mặc định.
3. Chạy `npm run build` khi sửa mã. Báo rõ môi trường, lệnh đã chạy và các luồng còn cần kiểm tra cùng web, app hoặc BO.
