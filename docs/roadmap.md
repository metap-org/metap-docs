# Roadmap

Lịch sử các phase đã xoá khi dọn docs (2026-12-08); quyết định còn hiệu lực ở `architectures/09-adr/00-index.md`,
quyết định đã bỏ ở `architectures/09-adr/dropped.md`.

## Đã xong (đến 2026-12)
Lõi Go hướng metadata, REST-only, cột có kiểu, migration review, JWKS một issuer, RBAC/scope/MFA/SSO/SCIM/API key,
audit chuỗi băm, outbox, cron có lease, entity ảo, bootstrap, tenancy ra khỏi lõi (roadmap 128).

## Còn mở
- **Audit kiến trúc trước v1:** xong (lô 1–4, 2026-12-11), báo cáo ở `roadmap/129-audit-kien-truc-2026-12.md`; còn #7 (route cron/dashboard sang typed operation) đã chủ ý hoãn.
- **WebAuthn (khoá bảo mật và passkey) làm yếu tố thứ hai:** backend xong (2026-12-14, PR 1–6), thiết kế ở `roadmap/130-webauthn.md`; chờ phát hành metap 1.1.0 và giao diện platform-ui.
- **Đăng nhập không mật khẩu bằng passkey:** backend xong (2026-12-14), chờ phát hành 1.1.0 và giao diện platform-ui, `roadmap/131-passkey-dang-nhap-khong-mat-khau.md` (8 câu hỏi ở mục 10).
- **Test double (2026-12-15):** mọi fake/spy/memstore viết tay có `var _ Iface = (*Fake)(nil)` (metap #181); quy tắc ở `CLAUDE.md` nói rõ fake khi test cần hành vi, mock mockery khi chỉ kiểm tra lời gọi (#182). Bản thử chuyển `EventBus`/`events.Tx` sang mock không ngắn hơn.
- **Dọn `kernel.Deps` (2026-12-15, metap #183):** `Cfg`→`Config`, `NowFor`→`Clock`, bỏ `Deps.Caller`/`Deps.At` (chỉ gọi lại `kernel.Authenticated`/`kernel.At`).
- **tenant-manager xoá DB tenant `deleted` (2026-12-15, #18):** `lifecycle.Service.DropExpired`, bật bằng `TENANT_DROP_AFTER_SECONDS` (mặc định tắt); dọn luôn DB mồ côi sau signup lỗi.
- **Gộp migration nền:** 0000-0073 thành 0100-0103, DB cũ nâng bằng `db-migrate adopt` (ADR-131, 2026-12-14).
- Đã kiểm end-to-end waap bằng docker compose (2026-12): ổn.
- **Đóng đường tenancy nhiều tenant:** hợp đồng `/lifecycle` đã có test hai phía (tenant-manager: `TestTheLifecycleWireContract`, binary khởi động đủ; metap: `TestCancelByLinkSeparatesAWrongStateFromAnUnreachableLifecycle`, `TestTwoTenantsOnTheirOwnDatabasesNeverSeeEachOther`). Còn lại chỉ là phía sản phẩm: chưa có sản phẩm nhiều tenant nào nối `app.Options.Lifecycle` (cách nối: `07-deployment`); khi có, chạy thử xoá và huỷ workspace thật.
- **Release v1:** chốt API REST và metadata, chính sách tương thích, `CLAUDE.md` đã rút còn ~40 KB (ghi chú tính năng ở `reference-nen-tang-ghi-chu.md`).
- WebAuthn. (Đã làm: ánh xạ vai trò từ OIDC/SAML (`roleClaim`/`roleMap`); SCIM Groups = vai trò tenant-wide, metap #164; giới hạn session đồng thời `auth.maxConcurrentSessions`.) (TOTP secret đã được niêm phong khi có `SECRETS_ENCRYPTION_KEYS`, metap #152.)
- Rà `muxfw`, `metap-themes`; Dependabot #9 của waap đóng tay (đã vá, đường dẫn cũ không còn).
