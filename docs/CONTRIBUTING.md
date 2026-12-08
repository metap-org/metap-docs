# Contributing

Từ gốc repo `metap`: `go build ./...`, `go vet ./...`, `go test ./...`, `gofmt -l .`, `golangci-lint run ./...`;
integration: `docker compose up -d postgres dragonfly` rồi `go test -tags integration ./...`.
Quy ước code: `../metap/CLAUDE.md`. Squash merge, một commit mỗi PR. Docs tiếng Việt, code/commit tiếng Anh.
