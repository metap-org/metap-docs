# 8. Cross-cutting Concepts

- **Lỗi:** `*action.Error{Status, Code, Message, FieldErrors}`; `web.Error` / `apiErr` map một lần; body `{"error":{code,message}}`; code ở `errcode`.
- **REST conventions:** `GET /api/{entity}`: `limit`, `sort`, `cursor|offset`, `withTotal`, `search`, `listView`, `field=value`, `jql`, `ids`, `fields` (khoá dành riêng: `ids`, `expand`, `fields`). Mutation bằng cookie cần `X-CSRF-Token`.
- **Quyền:** entity deny-by-default; field/record allow-by-default khi không có policy; role đọc mới mỗi request; role theo scope (OR của các nhóm role); resource ảo `resource:<name>`; scope OAuth kiểm trước.
- **Tenant:** khoá định tuyến (`RequestContext.TenantID`, `tenantctx`), không lưu trong bảng.
- **Event:** `pkg/events` biết topic và payload; outbox, consumer idempotent theo `MessageID`; `AckLogged/NackLogged`.
- **Audit:** enqueue trong transaction ghi, drain vào chuỗi băm (`seq`, `prev_hash`, `hash`), không bao giờ prune.
- **Cấu hình:** khoá Tenant ở `meta_tenant_configs`; khoá Operator đọc từ env lúc khởi động; YAML + env override.
- **Secret:** `secrets.Manager` (DB mã hoá AES-256-GCM trước, rồi kho ngoài, rồi env); giá trị chỉ ghi.
- **HTTP baseline:** `httpx` (timeout, body ≤ 1 MiB mặc định, `Recover`, `ClientIP`). Không `io.ReadAll` body không giới hạn.
- **Test:** unit + `integration` (`testkit`); route inventory golden; không mock SQL.
