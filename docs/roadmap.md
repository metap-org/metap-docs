# Roadmap

Lịch sử các phase đã xoá khi dọn docs (2026-12-08); quyết định còn hiệu lực ở `architectures/09-adr/00-index.md`,
quyết định đã bỏ ở `architectures/09-adr/dropped.md`.

## Đã xong (đến 2026-12)
Lõi Go hướng metadata, REST-only, cột có kiểu, migration review, JWKS một issuer, RBAC/scope/MFA/SSO/SCIM/API key,
audit chuỗi băm, outbox, cron có lease, entity ảo, bootstrap, tenancy ra khỏi lõi (roadmap 128).

## Còn mở
- `WorkspaceLifecycle` implementation + REST/client ở `tenant-manager` (workspace deletion đang 501).
- WebAuthn; mã hoá TOTP secret ở trạng thái nghỉ; SAML role mapping; giới hạn session đồng thời.
- `expand` chưa có service giải quyết (khoá dành riêng).
- Test trực tiếp cho `storage/s3store`, `internal/*routes`.
- Chạy full-stack waap bằng docker compose; xem lại `design-system`, `metap-themes`.
- Release v1: chốt API, chính sách tương thích.
