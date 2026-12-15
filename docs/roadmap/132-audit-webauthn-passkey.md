# 132 — Audit WebAuthn và passkey (2026-12-15)

Đọc lại `pkg/auth/webauthn`, `identity/webauthn.go`, `internal/signin/passkey.go` và đường step-up trước khi người dùng thật dùng.

## Đã kiểm, đúng

- Challenge dùng một lần và hết hạn sau `CeremonyTTL` (5 phút): `TakeAnonymousCeremony` là `DELETE ... RETURNING`, nên hai lần hoàn tất cùng một ceremony chỉ một lần qua.
- Mọi từ chối của assertion trả cùng `webauthn_invalid` (không lộ khoá lạ hay chữ ký sai).
- Passkey chỉ đăng nhập khi khoá được đăng ký là `passwordless`; một khoá chỉ làm yếu tố thứ hai, id lạ, hay user handle không phải chủ khoá đều bị từ chối (`PasskeyOwner`). Tài khoản bị khoá hoặc đã xoá cũng bị loại ở đây.
- Người dùng phải được xác minh (UV): thư viện kiểm và `FinishPasskeyLogin` kiểm lại cờ.
- Tenant tắt passkey hoặc bật SSO bắt buộc thì không đăng nhập được (`passkeyIssue`).

## Phát hiện

| # | Mức | Nội dung | Xử lý |
|---|---|---|---|
| 1 | Thấp–trung bình | `ErrCloned` (bộ đếm chữ ký đi lùi, khoá có thể bị sao chép) bị trả như một assertion sai và không để lại dấu vết nào. | Đã ghi log cảnh báo kèm account id ở ba đường (passkey, yếu tố thứ hai, step-up), metap #184. |
| 2 | Thấp | `UseWebAuthnKey` ghi đè `sign_count` không điều kiện; hai assertion song song cùng đọc bộ đếm cũ đều qua. | Chưa sửa: nhiều authenticator luôn báo 0 nên điều kiện `sign_count < $3` phải cho phép 0; ghi lại để làm cùng lần chỉnh bộ đếm sau. |
| 3 | Thấp | `PasskeyOptions` ghi một dòng cho mỗi lần gọi ẩn danh, trần toàn cục 10 000 (`MaxAnonymousCeremonies`) trong 5 phút. Botnet vượt giới hạn theo IP có thể làm đầy trần và khiến mọi người nhận `service_busy` đến khi hết hạn. | Chưa sửa: cần giới hạn theo IP cho riêng route này hoặc trần theo IP; quyết định của chủ dự án. |
