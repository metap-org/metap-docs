# 7. Deployment

- Mỗi service là một binary Go dựng bằng `app.Main` (REST, health, metrics). Tiến trình phụ trợ: `outbox-publisher`
  (hoặc `app.Run` tự chạy), `cron-scheduler`, `db-migrate`.
- Thứ tự: **migrate trước** (`<service> migrate up`; service từ chối chạy nếu thiếu — `ErrSchemaNotReady`), rồi mới
  khởi động service; cron-scheduler mới sau migration 0060/0061.
- Hạ tầng: PostgreSQL, RabbitMQ, Redis/Dragonfly, (tuỳ chọn) OpenBao/Vault. Dev: `docker compose up -d postgres dragonfly`
  (Postgres `localhost:5433`).
- Token: một service là issuer (`JWKS_KEYS_DIR`), còn lại verifier (`JWKS_URL`).
- Sau reverse proxy đặt `TRUSTED_PROXIES`, nếu không mọi người dùng chung một bucket rate limit.
- Một tenant một DB; tenant→DB do `tenant-manager`/`app.Options.Registry`; sản phẩm một DB dùng `SingleDatabase`.
- Cookie `Secure` trừ `COOKIE_SECURE=false` (chỉ dev http).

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
