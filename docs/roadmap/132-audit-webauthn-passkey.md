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
| 2 | Thấp | `UseWebAuthnKey` ghi đè `sign_count` không điều kiện; hai assertion song song cùng đọc bộ đếm cũ đều qua. | Đã sửa (metap #190): câu `UPDATE` đòi bộ đếm tăng (hoặc bằng 0 với khoá không giữ bộ đếm), không thì `ErrStaleSignCount`, trả như khoá bị sao chép và ghi log. |
| 3 | Thấp | `PasskeyOptions` ghi một dòng cho mỗi lần gọi ẩn danh, trần toàn cục 10 000 trong 5 phút; làm đầy trần thì mọi người nhận `service_busy`. | Đã sửa (metap #190): vượt trần thì bỏ lượt cũ nhất thay vì từ chối lượt mới; một đợt gọi dồn chỉ làm chậm, không khoá được passkey của mọi người. `service_busy` bỏ. |
