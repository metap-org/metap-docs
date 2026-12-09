# 5.3 Core services

| Service | Việc làm | Ranh giới |
|---|---|---|
| `metadata.Registry` | Giữ định nghĩa entity; compile và kiểm tra lúc boot (`version` là hash định nghĩa); sinh OpenAPI | Không biết DB |
| `action.Service` | CRUD, transition, declared action, chạy trong một transaction; thứ tự: quyền entity → scope/field/record → validate → ghi → workflow → outbox → audit | Route chỉ gọi qua đây |
| `permission` | RBAC theo entity, ABAC theo field/bản ghi; role theo scope (workspace/account/zone); mức entity mặc định cấm; cache role 45 s | Không có policy ngoài DB, thu hồi quyền có hiệu lực ngay |
| `query` | `PlanList`/`PlanAggregate` từ list view; filter chỉ trên field khai báo; `jql` cho điều kiện lồng; cursor hoặc offset | Sinh SQL tham số hoá, không nhận SQL từ request |
| `workflow` | Trạng thái, transition, guard (condition builder), validator, `wait_event` | Ghi `meta_workflow_events` |
| `audit` | `Enqueue` trong transaction nghiệp vụ, `Drain` nối chuỗi băm (`seq`, `prev_hash`, `hash`) | Phân vùng theo thời gian |
| `messaging` | `events.Emit` ghi `meta_outbox_events`; publisher đẩy RabbitMQ; consumer idempotent theo `MessageID` | `EventBus` là interface |
| `reconciler` | So metadata với `pg_catalog`, sinh migration; không chạy lúc boot | Chỉ thêm, không xoá dữ liệu |
| `tenancy` | `Router` chọn DB theo tenant của request; `Registry` tenant→DB; sản phẩm một DB dùng `SingleDatabase` | Tenant chỉ là khoá định tuyến |
| `jobs` | Cron: job, lượt chạy có lease, retry/backoff; scheduler claim và thực thi | at-least-once |
| `secrets` | `Store`, ref dẫn xuất từ hàng (không gõ tay); backend DB (AES-256-GCM), Vault, AWS, GCP | Giá trị write-only |
| `auth/*` | Danh tính, JWKS (EdDSA, một issuer), SSO OIDC/SAML, OAuth server, MFA, captcha | Chỉ issuer giữ khoá ký |
