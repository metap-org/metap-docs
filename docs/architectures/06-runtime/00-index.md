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
