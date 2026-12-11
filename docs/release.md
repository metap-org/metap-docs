# Quy trình phát hành

Áp dụng cho `github.com/metap-org/metap`. Chính sách tương thích: `compatibility.md`. Một tag **không thu hồi được**: proxy module
của Go lưu bản đã tải, nên không gắn lại tag cũ; sửa lỗi bằng bản vá mới.

## 1. Trước khi gắn tag

1. **`master` xanh**: CI (build, vet, unit, fmt/lint, integration, CodeQL, Semgrep, govulncheck) trên commit sẽ gắn tag.
2. **Chạy bộ đầy đủ với hạ tầng thật** (workflow `e2e-manual.yml`, hoặc cục bộ `docker compose up -d`): `go test -tags integration ./...`
   cần Postgres, RabbitMQ, Redis/Dragonfly, OpenBao. Các test eventbus, cache và `secrets/backend` chỉ chạy được khi có chúng.
3. **Hạ nguồn xanh trên `master` mới**: CI của `waap` và `tenant-manager` (chúng build với metap `master`).
4. **Hợp đồng không bị phá vô ý**: so golden với tag trước:
   `git diff <tag-trước>..HEAD -- pkg/metadata/testdata pkg/web/testdata`. Mỗi thay đổi phải là tương thích (mục 3 của
   `compatibility.md`) và có dòng trong CHANGELOG.
5. **Migration**: mọi migration mới có `.down.sql`, `migrations/baseline/baseline.sql` đã sinh lại (`dev-tools gen-baseline`).
6. **CHANGELOG.md** có mục `## [x.y.z] - ngày` cho bản này (workflow phát hành từ chối tag nếu thiếu).
7. **`go.mod`**: bản Go tối thiểu đã ghi trong CHANGELOG nếu có đổi; `go mod tidy` không để lại khác biệt.

## 2. Gắn tag

```
git checkout master && git pull
git tag -a vX.Y.Z -m "metap vX.Y.Z"
git push origin vX.Y.Z
```

Workflow `release.yml` chạy khi có tag `v*`: build, vet, unit test, kiểm CHANGELOG, rồi tạo GitHub Release với phần ghi chú của đúng
bản đó. Không cần tạo release tay.

## 3. Sau khi phát hành

- Sản phẩm hạ nguồn đổi `replace github.com/metap-org/metap => ../metap` thành `require github.com/metap-org/metap vX.Y.Z` khi muốn
  ghim phiên bản (repo riêng cần `GOPRIVATE=github.com/metap-org/*`); lên bản bằng `go get github.com/metap-org/metap@vX.Y.Z`.
- Bản vá (`X.Y.Z+1`) đi từ `master` theo đúng quy trình trên; nếu `master` đã có thay đổi minor chưa muốn phát hành, tạo nhánh
  `release-X.Y` từ tag, cherry-pick bản sửa, gắn tag trên nhánh đó.
- Một lỗ hổng bảo mật: sửa trước, phát hành bản vá, nêu trong CHANGELOG mục "Bảo mật".

## 4. Đánh số

- `X` tăng khi phá vỡ tương thích (cần đường dẫn module `/vX`), `Y` khi thêm tính năng hay đánh dấu loại bỏ, `Z` khi chỉ sửa lỗi hay bảo mật.
- Tiền phát hành: `vX.Y.Z-rc.N` cho ứng viên; không dùng cho production.
