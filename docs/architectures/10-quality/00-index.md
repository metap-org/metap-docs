# 10. Quality

| Thuộc tính | Cách kiểm chứng |
|---|---|
| Bảo mật mặc định | test từ chối cho mọi `operationAccess`; `TestRouteInventory`; test rò quyền giữa scope; cookie `Secure` |
| Nhất quán | integration test outbox/audit nguyên tử; `Step` một transaction |
| Tính đúng của schema | `TestTheMigrationsCoverTheEntities`; migration sau 0061 có `.down.sql` |
| Ranh giới code | depguard (`one-router`, `transport-no-driver`, `kit` chỉ stdlib) |
| Chịu lỗi | cron lease/claim; consumer idempotent; rate limiter giới hạn bộ nhớ |
| CI | `go build/vet/test ./...`, `go test -tags integration ./...`, `golangci-lint run`, `gofmt -l .` |
