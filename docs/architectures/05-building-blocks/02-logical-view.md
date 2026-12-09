# 5.2 Logical view

Quan hệ phụ thuộc giữa các package của `metap`. Mũi tên là "import". Quy tắc: một chiều từ trên xuống; không package thư viện nào biết entity nghiệp vụ; route không import pgx hay AMQP (depguard bắt buộc).

```mermaid
flowchart TD
  app["pkg/app, pkg/bootstrap"] --> web["pkg/web (+ middleware)"]
  app --> internal["internal/admin, signin, scim, access"]
  web --> action["pkg/action"]
  internal --> action
  internal --> authpk["pkg/auth/*: identity, jwks, sso, oauthserver, mail, workspace, captcha"]
  action --> metadata["pkg/metadata"]
  action --> permission["pkg/permission"]
  action --> query["pkg/query"]
  action --> workflow["pkg/workflow"]
  action --> audit["pkg/audit"]
  action --> messaging["pkg/messaging: outbox, eventbus, events, notify"]
  action --> tenancy["pkg/tenancy: Router, Registry, tenantctx"]
  permission --> metadata
  query --> metadata
  workflow --> metadata
  tenancy --> db["pkg/db"]
  audit --> db
  messaging --> db
  reconciler["pkg/reconciler, pkg/db/migrate"] --> metadata
  reconciler --> db
  jobs["pkg/jobs: cron, scheduler"] --> db
  jobs --> secrets["pkg/secrets"]
  virtual["pkg/virtual: kho ngoài"] --> action
  client["pkg/recordclient: REST"] --> action
  kit["pkg/kit: httpx, router, env, shutdown, errcode, standard, scope (chỉ stdlib)"]
  web --> kit
  action --> kit
```

Các điểm đáng nhớ:

- `action.Service` là thứ duy nhất route gọi cho record; sản phẩm bọc nó bằng `app.Options.WrapBackend` (guard riêng) và route REST phục vụ bản đã bọc.
- Entity nằm ngoài Postgres (`pkg/virtual`, `app.Options.ExternalEntities`) đi qua cùng `action.Backend` nhưng không bao giờ được reconcile.
- `pkg/kit` chỉ dùng stdlib để `e-edge` và `a-api` của waap import được mà không kéo lõi.
