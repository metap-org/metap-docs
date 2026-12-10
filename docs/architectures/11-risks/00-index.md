# 11. Risks and Debt

- **metap chưa release v1:** API còn đổi; không có chính sách tương thích.
- **Audit nhất quán cuối cùng** (~500 ms); chỉ tamper-evident — người sở hữu DB viết lại được, cần lưu `headHash` nơi khác.
- **Role/policy cache 45 s:** thu hồi quyền có thể trễ tới đó.
- **Virtual entity:** ghi store trước, audit sau, không atomic; không policy cấp record/field.
- **Deny policy theo nhóm role:** deny gắn role giữ ở scope A không áp ở scope B.
- **Chưa làm:** WebAuthn, mã hoá TOTP secret tại chỗ, SAML role mapping, giới hạn session đồng thời, `expand` (khoá dành riêng, chưa có service giải quyết).
- **`WorkspaceLifecycle`** đã có implementation ở `tenant-manager` (`lifecycle.Handler` + `lifecycle.Client`); sản phẩm một DB (waap) không nối nên `/admin/owner/delete` trả 501 ở đó. Chưa có sản phẩm nhiều tenant nào dùng thử end-to-end.
- **Thiếu test trực tiếp:** `storage/s3store`, một số `internal/*routes`.
- **Phụ thuộc toolchain:** golangci-lint cục bộ có thể cũ hơn Go; CI là chuẩn.
