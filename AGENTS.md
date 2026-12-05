# Soma 3D — Backend API · Hướng dẫn cho AI agent

NestJS 11, Prisma 7 và PostgreSQL. Backend sở hữu hợp đồng API, nghiệp vụ, phân quyền và dữ liệu dùng bởi Soma_Fe, Soma_App và Soma_Bo.

## 1. Tra `.claude/` trước khi viết code

| Loại việc | Skill | Dùng khi |
|---|---|---|
| Nghiệp vụ NestJS | [nestjs-module](.claude/skills/application/nestjs-module/SKILL.md) | Module, service, dependency injection, DTO và luồng xử lý trong backend. |
| Hợp đồng HTTP | [api-contract](.claude/skills/api/api-contract/SKILL.md) | Thay đổi request/response, mã lỗi, Swagger hoặc payload mà client đang dùng. |
| Cơ sở dữ liệu | [prisma-data](.claude/skills/data/prisma-data/SKILL.md) | Model Prisma, migration, transaction, seed hoặc backfill. |
| Phát hành nội dung | [cms-publishing](.claude/skills/cms/cms-publishing/SKILL.md) | Phiên bản nội dung, preview, xuất bản, nhật ký và snapshot công khai. |
| Kiểm thử | [qa-api](.claude/skills/quality/qa-api/SKILL.md) | Chọn Jest, kiểm thử HTTP hoặc kiểm tra dữ liệu cho thay đổi. |

Dùng `name` của skill trong Claude Code hoặc đọc trực tiếp `SKILL.md` khi dùng agent khác. Nếu bảng thiếu mục, tra `.claude/skills/**/SKILL.md` theo `description` và `.claude/rules/**/*.md` theo `paths`. Đọc rule [API](.claude/rules/api/api.md) và [dữ liệu](.claude/rules/data/data.md) khi khớp. Khi cần review hợp đồng hoặc migration, tra [api-reviewer](.claude/agents/api-reviewer.md). Tra thêm reference được dẫn từ skill/rule hoặc README khi cần chi tiết.

Xem thêm rule về [ranh giới module](.claude/rules/application/modules.md) và [phát hành CMS](.claude/rules/cms/publishing.md) khi làm trong các vùng này.

## 2. Lệnh

| Mục đích | Lệnh |
|---|---|
| Chạy local | `npm run start:dev` · cổng 4000, API dưới `/api` |
| Build và unit test | `npm run build` · `npm test -- --runInBand` |
| Kiểm thử HTTP | `npm run test:e2e` theo cấu hình trong `test/jest-e2e.json` |
| Sinh Prisma Client | `npm run prisma:generate` |
| Lint chỉ đọc | `npx eslint "{src,apps,libs,test}/**/*.ts"`. Script `npm run lint` có `--fix`. |

Đọc [README](README.md) để cấu hình môi trường local, PostgreSQL và Docker. Migration, seed và backfill có thể ghi dữ liệu. Xác định đích kết nối trước khi chạy các lệnh đó.

## 3. Bản đồ mã nguồn

| Vùng | Nơi để |
|---|---|
| Khởi động, prefix, validation, Swagger | `src/main.ts`, `src/app.module.ts` |
| Quản trị và nội dung website | `src/admin/`, `src/content/`; [hợp đồng CMS](docs/CONTENT_API.md) |
| Client mobile | `src/mobile/`; [hợp đồng mobile](docs/MOBILE_API.md) |
| Tài khoản và quyền | `src/auth/`, `src/membership/`; đối chiếu guard ở controller liên quan |
| Prisma | `prisma/schema.prisma`, `prisma/migrations/`, `prisma.config.ts`, `src/prisma/` |
| Test | `src/**/*.spec.ts`, `test/`, script QA có sẵn trong `package.json` |

## 4. Ranh giới dự án

- Controller đối chiếu DTO và quyền. Service giữ nghiệp vụ và giao dịch dữ liệu. Tái dùng luồng hiện có của module trước khi thêm lớp chung.
- Nội dung y khoa cần nguồn trích dẫn thật. Giữ liên kết giữa mã cấu trúc, scene và model. Giữ lịch sử riêng của `resources/medical_kb/` và đường dẫn volume hiện có.
- Với thay đổi hợp đồng, đọc `AGENTS.md` của client bị ảnh hưởng và kiểm tra khả năng đọc dữ liệu cũ.
