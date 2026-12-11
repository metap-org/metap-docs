# 7. Deployment

- Mỗi service là một binary Go dựng bằng `app.Main` (REST, health, metrics). Tiến trình phụ trợ: `outbox-publisher`
  (bắt buộc để event tới RabbitMQ; `app.Run` chỉ nối audit), `cron-scheduler`, `db-migrate`.
- Thứ tự: **migrate trước** (`<service> migrate up`; service từ chối chạy nếu thiếu — `ErrSchemaNotReady`), rồi mới
  khởi động service; cron-scheduler mới sau migration 0060/0061.
- Hạ tầng: PostgreSQL, RabbitMQ, Redis/Dragonfly, (tuỳ chọn) OpenBao/Vault. Dev: `docker compose up -d postgres dragonfly`
  (Postgres `localhost:5433`).
- Token: một service là issuer (`JWKS_KEYS_DIR`), còn lại verifier (`JWKS_URL`).
- Sau reverse proxy đặt `TRUSTED_PROXIES`, nếu không mọi người dùng chung một bucket rate limit.
- Một tenant một DB; tenant→DB do `tenant-manager`/`app.Options.Registry`; sản phẩm một DB dùng `SingleDatabase`.
- Cookie `Secure` trừ `COOKIE_SECURE=false` (chỉ dev http).

## Nối sản phẩm nhiều tenant với tenant-manager

Sản phẩm một DB (như waap) không nối gì: `app.Options.SingleDatabase`, không `Lifecycle`, xoá workspace trả 501. Sản phẩm mỗi tenant một DB:

1. Chạy `tenant-manager` với `LIFECYCLE_SECRET` (rỗng thì `/lifecycle` không phục vụ gì) và `TENANT_PURGE_INTERVAL_SECONDS` (vòng đánh dấu `deleted` tenant quá hạn; không drop DB, `provision.Drop` là bước riêng).
2. Trong `main` của sản phẩm: `app.Options.Registry` = registry của tenant-manager (thêm `TenantLister` nếu cần drain audit/bootstrap mọi tenant) và `app.Options.Lifecycle = &lifecycle.Client{BaseURL, Secret}`.
3. Hợp đồng: `lifecycle.ErrState` chính là `tenancy.ErrWrongState` (409); lỗi khác của `Client` (mạng, 5xx) là lỗi máy chủ, không bao giờ bị báo thành "đã có lịch xoá" hay "link không hợp lệ". Secret là niềm tin giữa các backend của người vận hành, tenant admin không thấy.
4. Phía người dùng: chủ workspace gọi xoá (cần mật khẩu và mã MFA nếu có), nhận link huỷ qua email; huỷ bằng link hoặc bởi admin nền tảng trong thời gian giữ lại.

## Thứ tự khởi động từng tiến trình

| Tiến trình | Cần có trước | Việc làm lúc khởi động |
|---|---|---|
| `<service> migrate up` / `db-migrate` | PostgreSQL | Áp migration (người hoặc bước deploy chạy; service không bao giờ tự đổi schema). |
| Service (`app.Run`) | PostgreSQL đã migrate; Redis nếu dùng cache | Đọc config → mở pool → dựng secret Manager (và `identity.UseMFASecretSealer` nếu có `SECRETS_ENCRYPTION_KEYS`) → router tenant → token auth (issuer hay verifier) → đăng ký entity đã `Submit` và **kiểm schema** (`ErrSchemaNotReady` nếu thiếu) → (tuỳ chọn `BOOTSTRAP_ON_BOOT`) → dựng route, kiểm mọi route nằm đúng một nhóm truy cập và mọi action đã có handler → nghe cổng. Chạy nền: audit drain, bảo trì partition audit. |
| `outbox-publisher` | PostgreSQL đã migrate; RabbitMQ | `dbmigrate.Require` → đẩy outbox sang RabbitMQ; cùng vòng nối audit vào chuỗi băm và bảo trì partition. Tắt drain trùng bằng `AUDIT_DRAIN_DISABLED`. |
| `cron-scheduler` | PostgreSQL đã migrate (≥0061); RabbitMQ; service đích (`CRON_TARGET_URL`) | `Require` → ticker, executor, trigger listener, vòng dọn dẹp. |
| Service verifier | Không cần issuer chạy trước | JWKS được lấy lười (lần xác minh đầu, làm mới ≥5 s/lần và theo timer): token chỉ bị từ chối cho tới khi issuer lên. |

Thứ tự gợi ý khi dựng cả hệ: hạ tầng (Postgres, RabbitMQ, Redis) → migrate mọi service → issuer → các service còn lại và
`outbox-publisher` → `cron-scheduler`. Một service không có `outbox-publisher` vẫn chạy và vẫn ghi outbox, nhưng sự kiện
không tới RabbitMQ cho tới khi publisher lên: `app.Run` chỉ chạy vòng nối audit và bảo trì partition, **không** đẩy outbox
sang RabbitMQ — luôn triển khai `outbox-publisher`.

```mermaid
flowchart LR
  subgraph proxy["Reverse proxy (đặt TRUSTED_PROXIES ở service)"]
    nginx["nginx / LB"]
  end
  subgraph run["Tiến trình"]
    svc["Service (app.Main)"]
    pub["outbox-publisher"]
    cron["cron-scheduler"]
    mig["migrate up (chạy trước)"]
  end
  subgraph infra["Hạ tầng"]
    pg[("PostgreSQL")]
    mq["RabbitMQ"]
    rd["Redis / Dragonfly"]
    vt["OpenBao / Vault (tuỳ chọn)"]
  end
  nginx --> svc
  mig --> pg
  svc --> pg
  svc --> rd
  svc --> vt
  pub --> pg
  pub --> mq
  cron --> pg
```
