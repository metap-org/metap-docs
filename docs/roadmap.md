# Roadmap

Lịch sử các phase đã xoá khi dọn docs (2026-12-08); quyết định còn hiệu lực ở `architectures/09-adr/00-index.md`,
quyết định đã bỏ ở `architectures/09-adr/dropped.md`. Mỗi việc lớn có bản thiết kế hoặc báo cáo ở `roadmap/NNN-*.md`.

## Đã xong

**Đến v1.0.0 (2026-12-11).** Lõi Go hướng metadata, REST-only, cột có kiểu, migration review, JWKS một issuer, RBAC/scope/MFA/SSO/SCIM/API key,
audit chuỗi băm, outbox, cron có lease, entity ảo, bootstrap, tenancy ra khỏi lõi (roadmap 128). Audit kiến trúc trước v1 (roadmap 129, lô 1–4).
Chính sách tương thích, golden OpenAPI, `CLAUDE.md` rút còn ~40 KB (ghi chú tính năng ở `reference-nen-tang-ghi-chu.md`). Ánh xạ vai trò từ OIDC/SAML
(`roleClaim`/`roleMap`), giới hạn phiên đồng thời (`auth.maxConcurrentSessions`), niêm phong TOTP secret (`SECRETS_ENCRYPTION_KEYS`). Đã kiểm end-to-end
waap bằng docker compose.

**v1.4.0 (tag 2026-12-27).** SSO nhiều kết nối (`roadmap/133-sso-nhieu-ket-noi.md`): một database có nhiều IdP OIDC/SAML, chọn theo tên miền
email, kết nối có thể thuộc một phạm vi và do admin của phạm vi đó quản lý (metap #240, #241, #242; platform-ui #59; waap #185, mỗi account tự
cấu hình SSO). Migration nền 0109 và 0110: chạy `db-migrate` trước khi khởi động bản mới. Các mục khác ở `CHANGELOG.md` của metap.
Giao diện SSO chưa thử trên trình duyệt.

**v1.2.0 (tag 2026-12-20; CHANGELOG ghi 2026-12-15).** Đã ghim cho waap (#155). `mail.Mailer.Send` gửi một email văn bản cho thông báo riêng của sản phẩm
(waap dùng cho cảnh báo), kiểm địa chỉ trần. Cộng thêm, không có migration; tenant-manager vẫn ở 1.1.0, không bắt buộc nâng.

**v1.1.0 (phát hành 2026-12-15).** Đã ghim cho waap (#131) và tenant-manager (#20).
- **WebAuthn làm yếu tố thứ hai** (roadmap 130, metap PR 1–6) và **xác nhận lại bằng khoá** (#172).
- **Đăng nhập không mật khẩu bằng passkey** (roadmap 131, #173–#176); tám câu hỏi đã quyết, xem mục 10 của 131.
- **Chính sách khoá theo tenant:** `auth.webauthnAllowSyncedKeys`, `auth.webauthnAllowedAaguids` (#185).
- **Audit WebAuthn/passkey** (roadmap 132): ba phát hiện đều đã sửa (#184, #190).
- **Phương thức đăng nhập** ghi vào phiên và audit (#178). **SCIM Groups** = vai trò tenant-wide (#164).
- **Gộp migration nền** 0000–0073 thành 0100–0103, DB cũ nâng bằng `db-migrate adopt` (ADR-131, #179).
- **Giao diện platform-ui:** khoá bảo mật, passkey, phương thức đăng nhập trong danh sách phiên (#39, #40), chính sách khoá trong tab Bảo mật của
  workspace (#41).

**Chất lượng mã (2026-12-15, không đổi hành vi).**
- **Repository:** mỗi slice đặt interface tên theo mình (`UserRepository`, ...) cạnh service, bản Postgres là `Pg<Slice>Repository` (#169, #177).
- **Test double:** mọi fake viết tay có `var _ Iface = (*Fake)(nil)` (#181); fake khi test cần hành vi, mockery khi chỉ kiểm lời gọi (`CLAUDE.md`, #182).
- **Dependency rõ ràng:** constructor nhận đúng thứ nó dùng, struct gom dependency chỉ ở composition root, không DI framework. `kernel.Deps` thay bằng
  `Gate`/`Journal`/`Databases` (#183, #186), `signin.Deps` bằng `signin.New(...).With...` (#187), handler HTTP không nhận `*State` (#188, #189).

**tenant-manager.** `WorkspaceLifecycle` qua REST và client; hợp đồng `/lifecycle` có test hai phía. Sweep xoá DB của tenant `deleted`, dọn cả DB mồ côi
sau signup lỗi, mặc định tắt (`TENANT_DROP_AFTER_SECONDS`, #18). `resolve.Middleware` gắn tenant theo Host cho `/auth/login` (#19).

**Frontend (2026-12-19, ADR-FE).** Chuẩn kiến trúc ở `guides/04-chuan-kien-truc-frontend.md`. Xoá màn low-code, Tenants và client GraphQL trong
platform-ui; điều khiển thô chuyển sang atom của `@metap/ui` (`SelectableItem`, `Button` link/xs, `Chip`); tách các màn quá dài; sửa lỗi "A request is
already pending" khi đăng nhập passkey (design-system #11, platform-ui #42, waap #154). Đã thử giao diện khoá bảo mật, passkey và chính sách khoá trên
trình duyệt.

**Admin của một phạm vi tự quản lý người (2026-12-30, `roadmap/134-admin-pham-vi-gan-nguoi.md`).** `/admin/scope-members` mở cho admin của phạm vi
(metap 1.6.0, waap #192). `app.Options.PeopleScopes` giới hạn `GET /tenant-users`, nên khách của account này không thấy email khách của account khác
(metap 1.7.0, waap #193). Chưa thử trên trình duyệt.

## Còn mở

- **Nâng DB lên 1.1.0:** mỗi DB đang chạy của tenant-manager (và mọi DB waap ngoài máy dev) backup rồi chạy `db-migrate adopt` một lần trước khi khởi
  động bản mới. `adopt` chỉ nhận DB đã ở v1.0.0; DB dev của waap cũ hơn nên đã dựng lại ở v1.1.0.
- **Tenancy nhiều tenant phía sản phẩm:** chưa có sản phẩm nhiều tenant nào nối `app.Options.Lifecycle` (cách nối: `07-deployment`); khi có, chạy thử xoá và
  huỷ workspace thật.

## Hoãn có chủ ý

- **Audit 129 #7:** route cron và dashboard sang typed operation.
- **Middleware truy cập vẫn đọc `*State`** (`AccessGroups`, gate, `RequireAuth`, cùng `invokeDeclaredAction` và `entityAccess`): cần tra người gọi, quyền
  và metadata cùng lúc; tách là một quyết định thiết kế riêng.
- **SSO:** đăng xuất một lần (SLO) và assertion SAML mã hoá.
- **WebAuthn/passkey:** gỡ mật khẩu khỏi tài khoản chỉ có passkey, username-first, "bắt buộc passkey" hay "bắt buộc yếu tố chống lừa đảo" theo tenant,
  attestation, admin quản lý khoá của người khác, passkey trong SSO (mục 9 của roadmap 130 và 131).
