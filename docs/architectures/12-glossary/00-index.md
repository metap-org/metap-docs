# 12. Glossary

| Thuật ngữ | Nghĩa |
|---|---|
| **Entity** | Kiểu đối tượng nghiệp vụ khai báo một lần bằng `EntityDefinition` (field, list view, workflow, action, scope); có bảng riêng, mỗi field một cột có kiểu |
| **MetadataRegistry** | Nơi giữ định nghĩa entity; chỉ đọc sau khi khởi động |
| **Declared action** | Thao tác không phải CRUD/transition, khai trên entity và phục vụ ở `POST …/actions/{action}` |
| **Backend** (`action.Backend`) | Giao diện đọc/ghi record; `Service` là cài đặt Postgres, `recordclient` qua REST, `virtual` trên kho ngoài |
| **Outbox** | Bảng event ghi trong transaction nghiệp vụ, `outbox-publisher` đẩy sang RabbitMQ |
| **EventBus** | Interface broker (RabbitMQ) |
| **Audit chain** | Chuỗi băm `seq/prev_hash/hash` của audit entry; một chuỗi mỗi database |
| **Tenant** | Khoá định tuyến chọn database; một DB một tenant, không lưu trong bảng |
| **Registry / Lifecycle** | `TenantRegistry`: tenant→DB; `WorkspaceLifecycle`: xoá/đổi tên workspace — do tenant-manager cung cấp |
| **Scope** (`scope.Scope`) | Giới hạn thu hẹp theo chiều cho kho ngoài; zero value bị từ chối |
| **Scoped role** | Role chỉ có hiệu lực trong một tài nguyên (`role_assignments`) |
| **RBAC / ABAC** | Role→action tra ở router; điều kiện theo thuộc tính khi entity cần |
| **Resource** | Quyền ảo không thuộc entity (`resource:<name>`) |
| **Issuer / Verifier** | Service ký token (JWKS) / service chỉ xác minh |
| **Virtual entity** | Entity phục vụ bởi `pkg/virtual` từ kho ngoài |
| **Bootstrap** | Khai báo role, grant, tài khoản đầu tiên; chỉ cộng thêm |
| **Keyset pagination** | Phân trang theo `cursor`, ổn định hơn offset |
| **JQL** | Ngôn ngữ lọc lồng nhau của `GET /api/{entity}?jql=` |
