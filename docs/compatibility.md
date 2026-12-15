# Chính sách tương thích (v1)

Từ `v1.0.0`, module `github.com/metap-org/metap` theo [Semantic Versioning](https://semver.org/lang/vi/): bản `1.x` không phá
những gì tài liệu này hứa; thay đổi phá vỡ phải đợi `v2.0.0` (đường dẫn module đổi thành `/v2`). Tài liệu này nói **cái gì được hứa**,
**thay đổi nào là tương thích**, và **cách một thay đổi cũ đi qua giai đoạn báo trước**.

## 1. Cái gì được hứa

| Bề mặt | Lời hứa | Được kiểm bằng |
|---|---|---|
| **REST API chung** (`/api/{entity}…`, `/metadata/*`) | Đường dẫn, tham số, hình dạng response, mã trạng thái. | `pkg/metadata/testdata/openapi.golden.json` |
| **Thao tác có kiểu** (`/auth/*`, `/me*`, `/admin/*`, `/scim/v2`) | Như trên. | `pkg/web/testdata/api.golden.json`, `routes.golden` |
| **Phong bao lỗi** `{"error":{"code","message",…}}` và các mã trong `pkg/kit/errcode` | Một mã đã phát hành không đổi nghĩa và không bị bỏ; có thể thêm mã mới. | `errcode`, test từng route |
| **Metadata thực thể** (`metadata.EntityDefinition`, DSL `pkg/metadata/dsl.go`, JQL) | Một định nghĩa hợp lệ ở 1.x vẫn hợp lệ và cho cùng hành vi. | `pkg/metadata` tests |
| **Go API tầng 1** (mục 2) | Theo semver của Go: không xoá hay đổi chữ ký ký hiệu xuất. | `go vet`, build của repo hạ nguồn trong CI |
| **Lược đồ DB của nền tảng** (`migrations/`) | Chỉ tiến, mỗi migration có `.down.sql`, migration đã phát hành không sửa; mọi thay đổi có đường nâng cấp tài liệu hoá. Ngoại lệ duy nhất, có chủ ý: gộp 0000-0073 thành 0100-0103 ở 1.1.0 (ADR-131), nâng cấp bằng `db-migrate adopt`. | `TestTheBaselineHoldsWhatTheMigrationsBuild`, test `.down` |
| **Cấu hình**: tên biến môi trường và khoá YAML | Không đổi tên hay đổi nghĩa trong 1.x; bỏ đi phải qua mục 4. | `config` tests |
| **Hợp đồng giữa các dịch vụ**: claim JWT và JWKS, payload sự kiện (`"v"`), `/lifecycle` | Cộng thêm trường thì không tăng `v`; đổi tên hay bỏ trường thì tăng `v` và hỗ trợ cả hai trong một bản minor. | `events`, `TestTheLifecycleWireContract` |

Không được hứa: mọi thứ trong `internal/`, thứ tự phần tử trong mảng không nói là có thứ tự, nội dung thông báo lỗi (`message`; dựa vào
`code`), định dạng log, tên metric Prometheus, và mọi thứ không nằm trong bảng trên.

## 2. Go API: hai tầng

Go buộc mọi gói dùng chung phải xuất, nên v1 chia hai tầng theo **thực tế sử dụng** (các repo `waap` và `tenant-manager` import gì):

**Tầng 1, ổn định (semver đầy đủ):**
`pkg/app`, `pkg/action` (+ `actiontest`, `actionmock`), `pkg/metadata`, `pkg/permission` (+ `permissiontest`, `policypg`, `rolestore`),
`pkg/web` (+ `webtest`, `middleware`), `pkg/query`, `pkg/reconciler`, `pkg/tenancy` (+ `tenantctx`), `pkg/secrets`, `pkg/virtual`
(+ `virtualtest`), `pkg/bootstrap`, `pkg/config`, `pkg/db`, `pkg/db/migrate`, `pkg/recordclient`, `pkg/testkit`,
`pkg/messaging/events`, `pkg/messaging/eventbus`, `pkg/auth/identity`, `pkg/auth/jwks`, `pkg/auth/mail`, `pkg/auth/workspace`,
toàn bộ `pkg/kit/*`, và `migrations.FS`.

**Tầng 2, thử nghiệm (có thể đổi ở bản minor, có ghi trong CHANGELOG):**
`pkg/attachments`, `pkg/audit`, `pkg/auth/captcha`, `pkg/auth/oauthserver`, `pkg/auth/sso`, `pkg/auth/webauthn` (+ `webauthntest`), `pkg/dashboards`, `pkg/jobs/*`,
`pkg/messaging/outbox`, `pkg/secrets/backend`, `pkg/storage/*`, `pkg/tenancy/split`, `pkg/workflow`, `pkg/web/internal/testhook`.
Các gói này là phần ruột của nền tảng hoặc mới có một người dùng; chuyển lên tầng 1 khi một sản phẩm hạ nguồn thật sự cần và API đã yên.
Muốn dùng gói tầng 2 trong sản phẩm: mở issue để nó được xét lên tầng 1.

Trong tầng 1, những ký hiệu có chú thích `// Deprecated:` vẫn được hứa tới hết thời hạn ở mục 4.

## 3. Thay đổi nào là tương thích

**Tương thích (bản minor):** thêm endpoint; thêm tham số tuỳ chọn hay trường response; thêm mã lỗi, giá trị enum, loại field, hành động,
cấu hình, biến môi trường (mặc định giữ hành vi cũ); thêm ký hiệu Go; thêm migration tương thích ngược; siết một lỗi **vốn đã là bug**
(ví dụ trả 400 cho đầu vào trước đây bị bỏ qua lặng lẽ, như bộ lọc không hợp lệ) khi có ghi chú trong CHANGELOG.

**Phá vỡ (chỉ ở v2):** bỏ hay đổi tên đường dẫn, tham số, trường, mã lỗi; đổi kiểu hay biến trường tuỳ chọn thành bắt buộc; đổi nghĩa của một
mã trạng thái hay một mã lỗi; đổi chữ ký ký hiệu Go tầng 1; đổi tên biến cấu hình; migration cần thao tác tay không có đường nâng cấp.

Client phải **bỏ qua trường lạ** và **chịu được mã lỗi hay giá trị enum chưa biết**: đó là điều kiện để cộng thêm được là tương thích.

Ngoại lệ duy nhất: sửa lỗ hổng bảo mật có thể buộc thay đổi hành vi trong bản minor; khi đó CHANGELOG nêu rõ và đi kèm hướng dẫn.

## 4. Báo trước và loại bỏ

1. Đánh dấu `// Deprecated:` (Go) hoặc `deprecated: true` trong OpenAPI, cộng một dòng trong CHANGELOG nói thay bằng gì.
2. Giữ ít nhất **một bản minor và 90 ngày**, tính từ bản đầu tiên có đánh dấu.
3. Gỡ ở bản major kế tiếp. Với cấu hình thì cảnh báo trong log khi dùng.

## 5. Phiên bản Go và phụ thuộc

`go.mod` ghi bản Go tối thiểu. Nó có thể tăng ở bản minor (cần để vá lỗ hổng trong thư viện chuẩn, như `govulncheck` đã buộc ở 1.26.12) và
luôn ghi trong CHANGELOG. Phụ thuộc trực tiếp được cập nhật trong 1.x khi có bản vá bảo mật; không đổi API công khai vì chúng.

## 6. Cách một thay đổi đi qua cổng

- Đổi REST hay metadata: `go test ./pkg/metadata ./pkg/web` sẽ đỏ vì golden. Nếu thay đổi tương thích (mục 3), chạy lại với
  `UPDATE_GOLDEN=1`, commit file golden cùng thay đổi, ghi CHANGELOG. Nếu phá vỡ thì không merge vào 1.x.
- Đổi Go API tầng 1: build của `waap` và `tenant-manager` phải xanh với bản mới (CI của chúng kéo `master` của metap).
- Đổi schema: thêm migration mới có `.down.sql`, chạy `dev-tools gen-baseline`, không sửa migration cũ.

## 7. Phát hành

Quy trình, kiểm tra trước khi gắn tag: `release.md` cùng thư mục; nhật ký thay đổi: `CHANGELOG.md` ở gốc repo `metap`.
