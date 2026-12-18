# Quyết định đã bỏ

Mỗi dòng: cái gì bị bỏ, vì sao. Không giữ thiết kế cũ; cần xem lại thì tra lịch sử git của repo này (commit `9051599` còn đủ roadmap, features, audits, history).

| Bỏ | Lý do |
|---|---|
| Backend Rust (axum, sqlx) | Khó maintain, `target/` làm đầy ổ đĩa dev. Thay bằng Go (ADR-002). |
| GraphQL, gRPC, `pkg/graphqlgateway`, `pkg/grpcapi`, `pkg/apigateway` | Ba giao thức cho một việc; không sản phẩm nào dùng gateway (waap là một service). Còn REST (ADR-116). |
| Bảng `records` JSONB dùng chung, rồi `data jsonb` trong từng bảng | Mất ràng buộc kiểu, index biểu thức khó đọc, trigger đồng bộ gây sự cố. Mỗi field một cột (ADR-106). |
| Tenant isolation trong lõi: schema-per-tenant, `tenant_id` cột, registry tenant, platform admin, provisioning, self-service signup, support session, owner recovery cấp nền tảng | metap là nền tảng metadata, không phải sản phẩm SaaS. Một DB một tenant; vòng đời tenant ở `tenant-manager` (ADR-128). |
| Tầng cấu hình "platform" trong DB (`meta_platform_configs`) | Một DB chỉ có một tenant nên chỉ là tầng thứ hai trùng lặp; cấu hình fleet đọc từ env. |
| Lớp low-code (`metap-lowcode`, bảng `low_code_*`, thiết kế lưu metadata low-code) | Không dùng; gắn chặt với tenant; archive, mang bảng riêng nếu quay lại. |
| Capability SPI (Storage/Scheduler/Identity/Cache/Search/WorkflowRuntime) | Không có trigger thật; YAGNI. Chỉ `EventBus` là interface. |
| Tách microservice cho metap-core | Modular monolith giữ ACID xuyên audit/outbox. waap tự tách theo plane vì tải khác nhau, không phải vì metap. |
| Repository/StorageProvider trừu tượng | Chưa có datastore thứ hai. Kho ngoài đi qua `pkg/virtual` (ADR-127). |
| Fail-open permission ("chưa có policy = ai cũng được") | Tenant/entity mới mở toang. Deny-by-default (ADR-120). |
| `PolicyCondition::Not` cho phủ định | Không phủ định được xuyên nhiều policy; dùng deny-overrides-allow. |
| Reconcile schema lúc khởi động | Mất kiểm soát thay đổi trên production. Migration review chạy tay (ADR-126). |
| Zero-downtime dual-write khi chuyển entity khỏi `records` | Chưa có dữ liệu sản xuất; chấp nhận downtime. Cơ chế đã xoá cùng `records`. |
| Cache role | Thu hồi quyền phải có hiệu lực ngay; chỉ cache ngắn 45 s theo ADR-120, session/khoá kiểm mỗi request. |
| Xoá tenant tự `DROP DATABASE` | Không hoàn tác được; là thao tác vận hành tường minh của `tenant-manager`. |
| Quy trình agile, team charter, checklist frontend, tài liệu `why`, audit/feature spec cũ | Dự án nhỏ, không dùng; thông tin còn đúng đã vào ADR và CLAUDE.md. |
| Demo CRM, Jira, 4 workflow chaos/benchmark/pentest từ thời Rust | Không còn người dùng; mất phủ kiểm thử có chủ đích. |
| Màn admin low-code, màn Tenants, client GraphQL control-plane và `builderStore` trong `platform-ui` | Phục vụ `metap-lowcode` (lưu trữ) và GraphQL (đã bỏ, chỉ REST); không còn người dùng. Xoá 2026-12-18. |
