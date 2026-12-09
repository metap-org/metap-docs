# 5.1 Sơ đồ C4

Ba mức: bối cảnh, container, component. Đúng với code Go hiện tại (không còn gateway, GraphQL, gRPC hay tenant trong lõi).

## Mức 1: bối cảnh

```mermaid
C4Context
  Person(user, "Người dùng", "Dùng UI của một sản phẩm viết trên metap")
  Person(admin, "Admin", "Quản lý user, role, policy, credential")
  System(product, "Service của sản phẩm", "Viết bằng app.Main trên metap (vd waap management)")
  System_Ext(idp, "IdP", "OIDC / SAML / SCIM")
  System_Ext(smtp, "SMTP", "Thư mời, đặt lại mật khẩu, thông báo")
  System_Ext(vault, "Kho secret", "Vault/OpenBao, AWS, GCP")
  System_Ext(tm, "tenant-manager", "Chỉ khi sản phẩm cần mỗi tenant một DB")
  Rel(user, product, "HTTPS, REST/JSON")
  Rel(admin, product, "HTTPS, /admin/*")
  Rel(product, idp, "Đăng nhập SSO, đồng bộ user")
  Rel(product, smtp, "Gửi thư")
  Rel(product, vault, "Đọc secret")
  Rel(product, tm, "Chọn DB của tenant")
```

## Mức 2: container

```mermaid
C4Container
  Person(user, "Người dùng")
  System_Boundary(b, "Một sản phẩm trên metap") {
    Container(api, "Service REST", "Go, app.Main", "/api/{entity}, actions, /admin/*, /auth/*, /metadata/*, health, metrics")
    Container(pub, "outbox-publisher", "Go", "Đọc meta_outbox_events, đẩy sang RabbitMQ (hoặc app.Run tự chạy)")
    Container(cron, "cron-scheduler", "Go", "Claim lượt chạy theo lease, chạy webhook/email/workflow")
    Container(notif, "notification-worker", "Go", "Tiêu thụ event, gửi thông báo")
    Container(mig, "db-migrate / migrate up", "Go", "Áp migration đã review")
    ContainerDb(db, "PostgreSQL", "pgx", "Bảng entity + meta_* (users, roles, policies, audit, outbox, cron...)")
    Container(mq, "RabbitMQ", "AMQP", "Event bus")
    Container(redis, "Redis / Dragonfly", "", "Cache, rate limit")
  }
  Rel(user, api, "REST/JSON")
  Rel(api, db, "Một transaction mỗi request; ghi outbox và audit cùng transaction")
  Rel(api, redis, "Rate limit, cache ngắn")
  Rel(pub, db, "Drain outbox")
  Rel(pub, mq, "Publish")
  Rel(notif, mq, "Subscribe")
  Rel(cron, db, "Claim, ghi kết quả")
  Rel(cron, api, "Gọi mục tiêu qua recordclient (CRON_TARGET_URL)")
  Rel(mig, db, "DDL")
```

## Mức 3: component của một service

```mermaid
flowchart TB
  subgraph transport["Transport: pkg/web"]
    mw["middleware: Recover, ClientIP, rate limit, authenticate (JWT / API key / session)"]
    routes["route: /api/{entity}, /admin/*, /auth/*, /metadata/*"]
  end
  subgraph services["Service"]
    act["action.Service: CRUD, transition, declared action"]
    adm["internal/admin/&lt;slice&gt;"]
    sig["internal/signin: Issue session"]
  end
  subgraph core["Lõi"]
    meta["metadata.Registry"]
    perm["permission: RBAC/ABAC, role theo scope"]
    qry["query: PlanList / PlanAggregate / JQL"]
    wf["workflow: transition có guard"]
    aud["audit: Enqueue → Drain, chuỗi băm"]
    out["messaging/outbox: events.Emit"]
  end
  db[("PostgreSQL")]
  mw --> routes
  routes --> act
  routes --> adm
  routes --> sig
  act --> meta
  act --> perm
  act --> qry
  act --> wf
  act --> aud
  act --> out
  adm --> perm
  act --> db
  adm --> db
  aud --> db
  out --> db
```
