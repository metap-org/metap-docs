# 2. Constraints

- Go (module `github.com/metap-org/metap` ở gốc repo), PostgreSQL (pgx), RabbitMQ, Redis/Dragonfly (cache, rate limit).
- Chỉ HTTP/JSON. Router chuẩn `http.ServeMux` qua `pkg/kit/httpx/router`; không `chi`.
- `pkg/kit/*` chỉ stdlib (depguard) để code không dựng trên metap (edge, analytics của waap) dùng được.
- Test: unit mặc định; `//go:build integration` cần Postgres/Redis qua `pkg/testkit` (fail, không skip). testify; mockery v3.
- Dòng tối đa 100 ký tự; literal struct nhiều field mỗi field một dòng (`golangci-lint fmt`).
- Doc viết tiếng Việt (thuật ngữ kỹ thuật giữ tiếng Anh); code, comment, commit, CLAUDE.md tiếng Anh.
- Schema chỉ đổi bằng migration đã review (ADR-126); không đổi lúc khởi động.
- Frontend không tự kiểm bằng browser automation: typecheck, lint, giao người dùng xem.
