# 4. Solution Strategy

| Mục tiêu | Cách |
|---|---|
| Khai báo một lần | `EntityDefinition` bằng DSL Go, đăng ký ở `init()`; CRUD/list/aggregate/workflow/OpenAPI sinh từ đó |
| Nhất quán | `action.Service` = một transaction: quyền, validate, ghi, workflow, outbox, audit |
| An toàn | RBAC ở router deny-by-default, ABAC khi cần, scope theo tài nguyên; mặc định an toàn (ADR-120/124) |
| Typed, không JSON blob | mỗi field một cột (ADR-106); `query.PlanList` là nơi duy nhất biến filter thành SQL |
| Mở rộng không sửa lõi | declared action, `WrapBackend`, `ExternalEntities`/`virtual`, `bootstrap`, `events` |
| Vận hành | migration review chạy tay; một issuer JWKS; tenant là khoá định tuyến, một tenant/DB |

Chi tiết mỗi quyết định: [09-adr](../09-adr/00-index.md).
