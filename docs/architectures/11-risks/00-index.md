# 11. Risks and Debt

- **metap chưa release v1:** API còn đổi; không có chính sách tương thích.
- **Audit nhất quán cuối cùng** (~500 ms); chỉ tamper-evident — người sở hữu DB viết lại được, cần lưu `headHash` nơi khác.
- **Role/policy cache 45 s:** thu hồi quyền có thể trễ tới đó.
- **Virtual entity:** ghi store trước, audit sau, không atomic; không policy cấp record/field.
- **Deny policy theo nhóm role:** deny gắn role giữ ở scope A không áp ở scope B.
- **Chưa làm:** WebAuthn, mã hoá TOTP secret tại chỗ, SAML role mapping, giới hạn session đồng thời, `expand` (khoá dành riêng, chưa có service giải quyết).
- **`WorkspaceLifecycle` chưa có implementation** (cần REST endpoint + client ở tenant-manager): `/admin/owner/delete` trả 501.
- **Thiếu test trực tiếp:** `storage/s3store`, một số `internal/*routes`.
- **Phụ thuộc toolchain:** golangci-lint cục bộ có thể cũ hơn Go; CI là chuẩn.
