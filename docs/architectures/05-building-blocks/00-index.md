# 5. Building Blocks

```
transport   pkg/web (+web/middleware)        quyền khai một lần mỗi nhóm route
  └ services  pkg/action, internal/admin/<slice>, internal/signin   lỗi là *action.Error
     └ lõi      metadata · permission · query · workflow · audit · reconciler
        └ Postgres (pgx, mở theo request qua tenancy.Router) + outbox → eventbus → RabbitMQ
```

| Package | Vai trò |
|---|---|
| `pkg/kit` | stdlib-only: `httpx`, `router`, `env`, `shutdown`, `errcode`, `standard`, `scope` |
| `pkg/metadata` | `MetadataRegistry`, DSL, OpenAPI sinh từ metadata |
| `pkg/action` | `Service`/`Backend`, declared action, `Registry`, lỗi `*action.Error` |
| `pkg/permission` | RBAC/ABAC, role theo scope, resource quyền ảo (`rolestore`, `policypg`) |
| `pkg/query` | `PlanList`/`PlanAggregate`, JQL |
| `pkg/workflow`, `pkg/audit` | transition có guard; audit chuỗi băm (enqueue → drain) |
| `pkg/reconciler`, `pkg/db/migrate` | sinh/áp migration (không chạy lúc boot) |
| `pkg/tenancy` | `Router`, `TenantRegistry`, `WorkspaceLifecycle`, `tenantctx` |
| `pkg/auth/*` | `identity`, `jwks`, `sso`, `oauthserver`, `mail`, `workspace`, `captcha` |
| `pkg/messaging/*` | `outbox`, `eventbus`, `events`, `notify` |
| `pkg/jobs/*` | `cron` (job, claim), `scheduler` (ticker, executor) |
| `pkg/secrets` | `Store`, derive ref; `secrets/backend` cho Vault/AWS/GCP/DB |
| `pkg/config`, `pkg/db` | cấu hình tầng + file YAML; kết nối, health |
| `pkg/virtual` | entity trên kho ngoài |
| `pkg/recordclient` | `Backend`/`Invoker` qua REST |
| `pkg/app`, `pkg/bootstrap`, `pkg/testkit` | khởi động dịch vụ, bootstrap lần đầu, test DB |
| `internal/` | `admin/<slice>`, `signin`, `scim`, `access`, `authctx`, route tuỳ chọn |

Ranh giới cố định: `action.Service` là thứ duy nhất route gọi cho record; route không import pgx/AMQP;
không package thư viện nào biết entity nghiệp vụ. Model dữ liệu: bảng entity có 9 cột framework + cột field có kiểu;
bảng nền tảng (`meta_*`, `users`, `roles`…) ở `migrations/`.

## Chi tiết

- [5.1 Sơ đồ C4](01-c4-diagrams.md): bối cảnh, container, component
- [5.2 Logical view](02-logical-view.md): phụ thuộc giữa các package
- [5.3 Core services](03-core-services.md)
- [5.4 Data model](04-data-model.md): ER của bảng nền tảng
- [5.5 Service boundaries và development view](05-service-boundaries-and-dev-view.md)
- [5.6 Metadata reference](06-metadata-reference.md): các khai báo của một entity
