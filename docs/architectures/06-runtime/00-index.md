# 6. Runtime View

**Ghi record** (`POST /api/{entity}`): xác thực (`web.authenticate`: JWT/API key/session, role đọc mới) → quyền entity
(+ scope, field, record) → validate theo metadata → một transaction: INSERT cột có kiểu, workflow status, `events.Emit`
vào outbox, `audit.Enqueue` → trả `{"data":…}`. `outbox-publisher` đẩy event sang RabbitMQ; `audit.Drain` nối entry vào chuỗi băm.

**List** (`GET /api/{entity}`): `query.PlanList` từ list view + `PlanAccess` (quyền theo scope) → SQL tham số hoá;
filter lạ → 400. `jql` cho điều kiện lồng; cursor hoặc offset.

**Declared action**: `POST /api/{entity}[/{id}]/actions/{action}` body `{"input":…}`; kiểm `Requires/Roles/AnyMember`;
handler đọc/ghi qua `a.Records`; `a.Step` gom record, event, audit vào một transaction.

**Đăng nhập**: mật khẩu (đếm lần thử trước) → MFA nếu có → `signin.Service.Issue` tạo session (`sid`) → cookie `HttpOnly` +
CSRF; SSO OIDC/SAML cũng kết thúc ở `Issue`. 401 `session_revoked` khi session bị thu hồi.

**Cron**: scheduler claim lượt chạy (lease) → thực thi webhook/email/workflow → ghi kết quả bởi người giữ lease; at-least-once.

## Sơ đồ

Ghi record:

```mermaid
sequenceDiagram
  participant C as Client
  participant W as pkg/web
  participant A as action.Service
  participant P as permission
  participant DB as PostgreSQL
  participant O as outbox-publisher
  participant MQ as RabbitMQ
  C->>W: POST /api/{entity}
  W->>W: authenticate (JWT / API key / session)
  W->>A: Create(ctx, entity, input)
  A->>P: quyền entity, scope, field
  A->>A: validate theo metadata
  A->>DB: BEGIN, INSERT, workflow status, events.Emit, audit.Enqueue, COMMIT
  A-->>C: 201 {"data": ...}
  O->>DB: đọc meta_outbox_events chưa publish
  O->>MQ: publish
  O->>DB: đánh dấu published_at
```

Đăng nhập:

```mermaid
sequenceDiagram
  participant U as Người dùng
  participant W as /auth/login
  participant S as signin.Service
  participant DB as PostgreSQL
  U->>W: email + mật khẩu
  W->>DB: đếm lần thử (claimAttempt, một UPDATE)
  W->>W: kiểm mật khẩu (identity bị khoá thì invalid_credentials)
  alt có MFA
    W-->>U: yêu cầu mã
    U->>W: mã MFA
  end
  W->>S: Issue
  S->>DB: tạo meta_sessions (sid)
  S-->>U: cookie HttpOnly + CSRF
  Note over U,S: SSO OIDC/SAML cũng kết thúc ở Issue
```

Cron (at-least-once):

```mermaid
sequenceDiagram
  participant S as cron-scheduler
  participant DB as PostgreSQL
  participant T as Mục tiêu (webhook / email / workflow)
  S->>DB: claim lượt chạy (lease_token, lease_expires_at)
  S->>T: thực thi
  T-->>S: kết quả
  S->>DB: ghi kết quả, chỉ người giữ lease được ghi
```
