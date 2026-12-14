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

Mỗi request đã đăng nhập (`web.authenticate`, `pkg/web/auth.go`) — role luôn đọc lại từ DB, không tin token:

```mermaid
flowchart TD
  R["Request"] --> H{"Có header Authorization?"}
  H -- "có" --> T["token = Bearer"]
  H -- "không" --> CK{"Cookie phiên + (method ghi) CSRF khớp?"}
  CK -- "không" --> E401["401"]
  CK -- "có" --> T
  T --> K{"Tiền tố mk_ (API key)?"}
  K -- "có" --> AK["ResolveAPIKeyContext: băm SHA-256, kiểm revoke/hết hạn trong SQL,\nvai trò của member"]
  K -- "không" --> V["VerifyToken (JWKS, leeway 20s): lỗi → 401"]
  V --> RC["ResolveRequestContext: role + thuộc tính ngữ cảnh đọc từ DB\n(member bị khoá → 401 account_disabled)"]
  RC --> S{"Token có sid?"}
  S -- "có" --> AS["ApplySessionClaim: hàng phiên bị thu hồi hoặc mất → 401 session_revoked;\nlast-seen ghi tối đa 1 lần/phút"]
  S -- "không (API key, OAuth2, service token)" --> OA["OAuth scope nếu token có"]
  AS --> OA
  AK --> FWD["rc.ForwardedBearerToken = token"]
  OA --> FWD
  FWD --> GATE["Cổng của nhóm route: Public / Authenticated / Admin / SelfAuth"]
```

Đăng nhập, phần chọn tenant và SSO (bổ sung cho sơ đồ trên): `Login` xác thực theo tenant của request
(`tenantId` trong body, hoặc `X-Tenant-ID` do proxy gắn); một người thuộc nhiều tenant mà chưa chọn thì nhận
`SelectTenant`. Sau mật khẩu, `RequirePasswordAllowed` chặn (403 `sso_required`) mọi thành viên trừ owner khi tenant bật
SSO enforced; rồi `mfaGate` (đã đăng ký → `mfaRequired`; tenant đòi MFA mà chưa đăng ký → `mfaSetupRequired`). Mọi đường
(mật khẩu, MFA, SSO, mời, đặt lại mật khẩu) kết thúc ở `signin.Service.Issue`: tạo hàng `meta_sessions`, cắt các phiên cũ nhất
vượt `auth.maxConcurrentSessions`, ký token mang `sid`. Chỉ service là issuer (`JWKS_KEYS_DIR`) mới ký; verifier trả
501 `not_token_issuer` trước khi kiểm mật khẩu.

**Bước hai bằng khoá bảo mật hoặc passkey (WebAuthn, roadmap 130).** `mfaRequired` kèm `mfaMethods` (`totp`, `webauthn`, `recovery`):
`POST /auth/login/webauthn/options {mfaToken}` cấp `options` (trạng thái lưu ở `meta_webauthn_ceremonies`, dùng một lần, 5 phút), trình duyệt
gọi `navigator.credentials.get`, rồi `POST /auth/login/webauthn {mfaToken, credential}` kiểm origin, RP ID, chữ ký và `sign_count`
(đi lùi là `ErrCloned`) và kết thúc ở `Issue`. Sai thì `webauthn_invalid` và tính vào số lần thử của challenge (5 lần giết challenge). Mã khôi phục luôn
dùng được ở `/auth/login/mfa`, kể cả khi tài khoản chỉ có khoá. Tenant bắt buộc MFA mà người dùng chưa có yếu tố nào (`mfaSetupRequired`) đăng ký
khoá qua `/auth/mfa/webauthn/setup/options` và `/confirm`, và nhận mã khôi phục một lần. Người đã đăng nhập quản lý khoá ở
`/me/mfa/webauthn/*` (thêm hoặc gỡ cần mật khẩu và, nếu đã có yếu tố thứ hai, một mã).

Xác nhận lại bằng khoá: người đã đăng nhập gọi `POST /me/mfa/webauthn/assertion/options`, trình duyệt ký bằng `navigator.credentials.get`, rồi
`POST /me/mfa/webauthn/assertion` trả token `wap_…` (một lần, 2 phút, chỉ lưu băm). Token được điền vào ô `code`/`mfaCode` của thao tác nhạy cảm kế tiếp (tắt hai bước,
tạo lại mã khôi phục, thêm hoặc gỡ khoá, xoá workspace); `VerifyMFA` nhận nó như một mã, chỉ cho tài khoản có khoá.

**Đăng nhập không mật khẩu bằng passkey (roadmap 131).** Người đã đăng ký khoá bằng `POST /me/mfa/webauthn/registration {"passkey": true}` (resident key và xác minh người dùng bắt buộc; cột
`passwordless`) đăng nhập mà không gõ gì: `POST /auth/login/passkey/options` (không body, không phiên) cấp `{ceremonyId, options}` (trạng thái lưu ở `meta_webauthn_ceremonies` với `user_id` rỗng,
một lần, 5 phút, trần 10 000 lượt chờ), trình duyệt gọi `navigator.credentials.get` (hỗ trợ `mediation: conditional`), rồi `POST /auth/login/passkey {ceremonyId, credential, tenantId?}`.
Máy chủ biết tài khoản từ `userHandle` (id tài khoản), kiểm khoá có `passwordless` và đúng chủ, chữ ký, origin, RP ID, bộ đếm và cờ xác minh người dùng, rồi kết thúc ở `Issue`.
Passkey là cả hai yếu tố nên **không có bước hai** (tenant bắt buộc MFA vẫn cấp phiên ngay); tenant SSO enforced chặn như mật khẩu (owner ngoại lệ); `auth.passkeyLoginEnabled` hoặc
`auth.webauthnEnabled` tắt thì 403 `passkey_disabled`. Mọi từ chối xác minh là một mã `webauthn_invalid`.

Cấu hình: `WEBAUTHN_RP_ID` (mặc định: host của `PublicAppURL`), `WEBAUTHN_ORIGINS` (mặc định: origin của `PublicAppURL`), `WEBAUTHN_RP_NAME`;
không có RP ID thì tính năng tắt (501 `webauthn_disabled`). **Đổi RP ID làm mọi khoá đã đăng ký vô dụng**, nên đặt một lần. Một tenant tắt được bằng
khoá `auth.webauthnEnabled`. Một khoá chỉ chống lừa đảo khi origin đúng: RP ID là miền cha thì mọi subdomain dùng chung khoá.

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
