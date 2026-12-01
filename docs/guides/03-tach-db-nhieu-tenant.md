# Tách một DB nhiều tenant thành mỗi tenant một DB

Áp dụng cho DB **trước migration 0064** (roadmap 128 P3) đang chứa nhiều tenant. 0064 bỏ cột `tenant_id`, nên email, tên role, key cấu hình vốn unique theo tenant trở thành unique trong cả DB; DB nhiều tenant thì 0064 **fail** (`could not create unique index "users_email_unique"`) thay vì trộn dữ liệu hai tenant. Phải tách trước.

## Kiểm tra DB có nhiều tenant không

```bash
DATABASE_URL=postgres://.../shared go run ./cmd/dev-tools list-tenants
```

In mỗi `tenant_id` tìm thấy và số hàng. Một tenant duy nhất: chạy `db-migrate up` bình thường. Từ hai tenant trở lên: làm tiếp.

## Tách

Mỗi tenant một bản sao của DB, rồi xoá dữ liệu của các tenant khác trong bản sao đó:

```bash
createdb -T shared tenant_a          # bản sao (DB nguồn không được có kết nối khác)
DATABASE_URL=postgres://.../tenant_a go run ./cmd/dev-tools keep-tenant <tenantId>          # chạy thử, không đổi gì
DATABASE_URL=postgres://.../tenant_a go run ./cmd/dev-tools keep-tenant <tenantId> --apply  # xoá thật
DATABASE_URL=postgres://.../tenant_a go run ./cmd/db-migrate up                              # áp 0064
```

Lặp lại cho từng tenant. Sau đó trỏ tenant vào DB riêng của nó trong registry (tenant-manager: `tm.tenants`, DSN) và tắt DB dùng chung khi đã kiểm tra xong.

Cần biết:

- `keep-tenant` chạy trong **một transaction**: bảng nào có khoá ngoại chặn thì thử lại sau các bảng khác; không bảng nào xoá được thì dừng và rollback. Không `--apply` thì cũng rollback, chỉ báo số hàng.
- Hàng mang `tenant_id` rỗng (`00000000-...`, tenant "nền tảng" cũ chứa platform admin) **bị xoá** trừ khi chính nó là tenant giữ lại. Quản lý tenant nay thuộc tenant-manager; tạo lại platform admin ở đó.
- Không đụng `control.*`, `low_code_*`, `lowcode_*`, `reconciler_entity_*` (còn `tenant_id` sau 0064).
- Audit: 0064 dựng lại chuỗi băm trong từng DB theo thứ tự thời gian; `VerifyChain` chạy lại sau khi tách.
- Chỉ xử lý bảng của metap. Bảng của sản phẩm cũng có `tenant_id` được xoá theo cùng cách, nhưng migration riêng của sản phẩm (nếu bỏ cột) phải chạy sau.

Kiểm chứng (2026-12-01): DB ở migration 63 có hai tenant cùng email; 0064 fail; `keep-tenant` rồi 0064 chạy xong, còn lại đúng một tài khoản.
