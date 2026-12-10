# Roadmap

Lịch sử các phase đã xoá khi dọn docs (2026-12-08); quyết định còn hiệu lực ở `architectures/09-adr/00-index.md`,
quyết định đã bỏ ở `architectures/09-adr/dropped.md`.

## Đã xong (đến 2026-12)
Lõi Go hướng metadata, REST-only, cột có kiểu, migration review, JWKS một issuer, RBAC/scope/MFA/SSO/SCIM/API key,
audit chuỗi băm, outbox, cron có lease, entity ảo, bootstrap, tenancy ra khỏi lõi (roadmap 128).

## Còn mở
- **Kiểm end-to-end waap** bằng docker compose sau khi bỏ tenant (chưa ai chạy): migrate, bootstrap, đăng nhập, zone → rule-set → edge, ingest → a-api.
- **Đóng đường tenancy nhiều tenant:** `tenant-manager` đã có `lifecycle.Handler`/`Client`, nhưng chưa sản phẩm nhiều tenant nào nối `app.Options.Lifecycle` và chạy thử xoá workspace.
- **Release v1:** chốt API REST và metadata, chính sách tương thích, bản `CLAUDE.md` gọn (còn ~70 KB, cần viết lại có review).
- WebAuthn; mã hoá TOTP secret ở trạng thái nghỉ; SAML role mapping; giới hạn session đồng thời.
- `expand` là khoá nhận nhưng bỏ qua (không service nào giải quyết; platform-ui vẫn gửi): bỏ hẳn hoặc làm lại bằng gateway.
- Test thêm cho `internal/cronroutes` (các route khác đã được test integration của `pkg/web` phủ).
- Rà `muxfw`, `metap-themes`; Dependabot #9 của waap đóng tay (đã vá, đường dẫn cũ không còn).
