# 1. Introduction and Goals

metap là nền tảng hướng metadata: hành vi entity (field, list view, validation, workflow, action) khai báo một lần
bằng Go, từ đó sinh CRUD, list, aggregate và workflow qua REST. Mỗi mối quan tâm (metadata, permission, query
planning, workflow, outbox, audit) là một service có ranh giới cố định.

**Người dùng:** đội viết sản phẩm trên metap (hạ nguồn thật duy nhất: `../waap`, quản lý tenant ở `../tenant-manager`);
admin của sản phẩm; UI dùng `@metap/platform-ui` / `@metap/ui` (repo riêng).

**Mục tiêu chất lượng hàng đầu:** (1) an toàn mặc định (deny-by-default, audit chuỗi băm); (2) nhất quán — mọi
ghi, event và audit cùng một transaction; (3) khai báo một lần, không viết lại handler cho mỗi entity;
(4) vận hành đơn giản (một binary mỗi service, migration review chạy tay).

**Không phải mục tiêu:** SaaS đa tenant trong lõi, low-code, GraphQL/gRPC (xem `09-adr/dropped.md`). Chưa release v1.
