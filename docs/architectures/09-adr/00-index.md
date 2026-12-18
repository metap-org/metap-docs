# 9. Architecture Decisions

Chỉ các quyết định **đang có hiệu lực**. metap chưa release v1, nên không giữ lịch sử: quyết định bị thay
hoặc bỏ nằm ở [dropped.md](dropped.md) kèm lý do ngắn. Mã `ADR-NNN` là số phase roadmap cũ (giữ làm ID ổn
định; nội dung phase cũ đã được gộp vào đây và xoá).

## Nền tảng

- **ADR-001. Metadata-driven.** Hành vi entity (field, list view, validation, workflow, action) khai báo một
  lần bằng metadata Go; CRUD/list/workflow sinh từ đó. Mỗi mối quan tâm (metadata, permission, query planning,
  workflow, outbox) là một service có ranh giới cố định, không phải helper dùng chung.
- **ADR-002. Go, PostgreSQL, RabbitMQ, outbox.** Event đi qua transactional outbox trong cùng transaction
  nghiệp vụ (`events.Emit`, `audit.Enqueue`), không bao giờ gửi thẳng RabbitMQ. Consumer idempotent
  (khoá theo `MessageID` của outbox row). *(Chuyển từ Rust sang Go 2026-10-30: Rust khó maintain và thư mục
  build chiếm ổ đĩa dev; đây là đánh đổi chi phí vận hành, không phải đánh giá ngôn ngữ.)*
- **ADR-003. Không có lớp Repository trừu tượng; chỉ interface nhỏ đặt ở phía dùng.** pgx dùng trực tiếp.
  Interface (`action.TxBeginner`, `PermissionChecker`, `query.TenantScoper`) chỉ khi cần mock. Không mock SQL:
  hành vi DB là integration test (`pkg/testkit`).
- **ADR-004. `EventBus` là interface** (RabbitMQ là implementation duy nhất); đổi broker = thêm implementation.
- **ADR-005. Phân tầng một chiều:** transport (`pkg/web`) → service (`action.Service`, `internal/admin/<slice>`,
  `internal/signin`) → lõi (`metadata`, `permission`, `query`, `workflow`, `audit`) → Postgres. Route không import
  pgx/AMQP; handler không viết SQL; không package thư viện nào biết entity nghiệp vụ (đó là code của sản phẩm).
  depguard bắt buộc.

## Dữ liệu

- **ADR-106. Mỗi field một cột có kiểu thật, không `data jsonb`.** Giữ ràng buộc kiểu, index đọc được, không
  cần trigger đồng bộ (trigger biến mất / backfill rỗng từng gây hai sự cố). Biên service vẫn là JSON; dịch ở
  `pkg/action/record_sql.go` và `pkg/query`. Bảng cũ còn `data` bị từ chối khi khởi động
  (`ErrLegacyDataColumn`); chuyển bằng `dev-tools migrate-to-native-columns`. Đánh đổi: đổi kiểu cột viết lại bảng.
- **ADR-126. Migration là file SQL đã review, chạy bằng tay, có rollback.** `app.Run` không bao giờ đổi
  schema, chỉ kiểm tra và từ chối khởi động nếu thiếu (`ErrSchemaNotReady`). `<service> migrate generate`
  sinh up/down từ `schema.snapshot.json` (không cần DB); `migrate up/down/status/baseline` chạy. Migration nền
  tảng sau 0061 phải có `.down.sql` (test bắt buộc). `reconciler.Reconcile` chỉ cho test/tool. Xem `../../migrations.md`.
- **ADR-131. Gộp migration nền 0000-0073 thành 0100-0103, nâng cấp bằng `adopt`** (2026-12-14, theo yêu cầu của chủ dự án).
  74 file đã phình qua nhiều đợt (drizzle, schema `metadata`/`control`, tenant_id, rồi bỏ hết) và không replay được
  vào một schema, trong khi chỉ v1.0.0 được phát hành. Bốn file theo chủ đề (tài khoản và quyền, xác thực, audit và công việc
  nền, metadata và nội dung), mỗi file có down, dựng đúng schema cũ (đối chiếu bằng `pg_dump` hai bộ). **Đây là ngoại lệ có chủ ý của
  cam kết "migration đã phát hành không sửa"** (`compatibility.md`), nên đi kèm đường nâng cấp: DB cũ bị `RunFS`/`Require`/`Rollback`
  từ chối (`ErrLegacyHistory`) cho tới khi chạy **một lần** `db-migrate adopt` (hoặc `<service> migrate adopt`), lệnh này chỉ nhận
  sổ đúng là 0000-0070 (v1.0.0) hoặc 0000-0073 với **đúng checksum đã phát hành**, chạy phần 0071-0073 nếu từ v1.0.0, rồi thay sổ
  bằng 0100-0103 trong một transaction mà không chạy lại schema. DB cũ hơn v1.0.0 nâng lên v1.0.0 trước. Từ đây mọi migration nền có down
  (`PlatformBaseline = 0`) và đánh số tiếp từ 0104. Đánh đổi: bảng checksum cũ (74 dòng) nằm trong mã (`legacy_checksums.go`) và phần delta
  0071-0073 trong `pkg/db/migrate/legacy/` cho tới khi không còn DB nào ở lịch sử cũ; xoá chúng cùng `adopt` ở bản major kế tiếp.
- **ADR-127. Entity ảo trên kho dữ liệu metap không sở hữu** (Mongo, ClickHouse, service khác): khai báo bằng
  code, phục vụ bởi `pkg/virtual` qua `virtual.Repository` với `scope.Scope` bắt buộc. Adapter làm việc của
  `PlanList` (filter lạ → 400, giới hạn limit, capability thiếu → 400). Quyền khai tường minh
  (`AccessByEntity/ByRoles/ByResource/Any`); không có policy cấp record/field. Ghi vào store trước, audit/event
  sau trong transaction riêng (không atomic, lỗi journal chỉ log).
- **ADR-121. `scope.Scope` cho dữ liệu ngoài metap** (`pkg/kit/scope`): giới hạn chỉ thu hẹp theo chiều, zero
  value bị từ chối, giới hạn rỗng là đóng, chiều store không lọc được là lỗi. Không còn chiều tenant (ADR-128).
- **ADR-125. Filter list/aggregate không được phép là 400, không bao giờ bị bỏ lặng lẽ.** `PlanList` cho phép
  filter của list view; `PlanAggregate` hợp của mọi view; còn lại `UnknownFilterError`. Bỏ filter trả *nhiều
  bản ghi hơn* yêu cầu — code lọc theo "của tenant/domain này" sẽ tác động lên tất cả.
- **Tên khai một lần (ADR-110).** Error code ở `pkg/kit/errcode`; header, media type, layout thời gian, tên
  schema, log key ở `pkg/kit/standard`; role/action quyền ở `permission`. Không gõ lại chuỗi literal.

## Tenancy

- **ADR-128. Tenant là khoá định tuyến, không phải dữ liệu.** Một database chứa một tenant: không cột
  `tenant_id`, không bảng registry tenant trong metap (migration 0062–0069). `RequestContext.TenantID` chọn
  database qua `tenancy.Router`. metap không có đăng ký/xoá/đình chỉ workspace, support session, khôi phục
  owner cấp nền tảng: đó là việc của `tenant-manager`. Sản phẩm một DB đặt `app.Options.SingleDatabase` và
  `DefaultTenant`. Mỗi tenant một tài khoản riêng (`users`), cùng email ở hai tenant là hai tài khoản.
  Cấu hình chung cả fleet là của operator, đọc từ env lúc khởi động (`config.SnapshotFromEnv`), không lưu DB.
  Tách DB nhiều tenant cũ: `docs/guides/03-tach-db-nhieu-tenant.md`.

## Giao thức và HTTP

- **ADR-116. Chỉ HTTP/JSON (REST).** Không GraphQL, không gRPC, kể cả giữa service. Ba giao thức cho một việc
  bắt mỗi thao tác viết ba lần và lỗi dịch ba lần; GraphQL dồn mọi thứ vào một route nên không rate-limit/
  phân quyền theo đường dẫn được. CRUD là `/api/{entity}`; thao tác khác là declared action
  (`POST /api/{entity}[/{id}]/actions/{action}`) hoặc operation huma v2 (OpenAPI sinh từ kiểu); service gọi
  service bằng `pkg/recordclient`, chuyển tiếp token của người gọi. Đánh đổi: mất gom nhiều query, mất IDL proto.
- **ADR-118. Một router, ba tầng.** `pkg/kit/httpx/router` bọc `http.ServeMux` (không `chi`). Truy cập khai một
  lần mỗi nhóm route (`Public`, `Authenticated`, `Admin`, `SelfAuth`); mỗi route đúng một nhóm
  (`TestRouteInventory` + `routes.golden`). `pkg/kit/httpx` là chuẩn HTTP chung (timeout, body giới hạn, một
  dạng lỗi, `Recover`, `ClientIP` qua `TRUSTED_PROXIES`).
- **ADR-119. Bố cục `pkg/`:** `kit` (chỉ stdlib) · lõi dữ liệu · `tenancy` · `auth/` · `messaging/` · `jobs/` ·
  `secrets` · `config` · `db` · `web` (+`web/middleware`) · `recordclient` · `app` · `bootstrap` · `testkit`;
  `internal/` cho route tuỳ chọn và `admin`. Không thêm hàm chỉ gọi lại hàm khác với cùng đối số.
- **ADR-122. Handler viết tường minh, `internal/admin` chia vertical slice.** Mỗi slice
  (`types/rules/store/pgstore/service`) không import slice khác; thứ cần từ slice khác là interface nhận ở `New`.
  Audit ghi nguyên tử: `Step` đưa entry vào outbox trong transaction ghi, `audit.Drain` chuyển vào chuỗi băm
  (nhất quán cuối cùng, ~500 ms). Hướng dẫn: `docs/guides/02-admin-slice-template.md`.
- **ADR-109. Action khai báo trên entity** (`EntityDefinition.Actions`, đăng ký bằng `action.Registry`); action
  luôn qua `action.Backend` với quyền người gọi và phải khai `Requires`, `Roles` hoặc `AnyMember` — nếu không,
  metadata không compile. Handler dùng `pkg/action` (`action.Custom`, `Entity`, `Record`; `a.Step` = một transaction).
- **ADR-107. Một DSL, một đường đăng ký entity.** `metadata.NewField/EnumField/RefField` + `.Require().Index()…`;
  `metadata.SubmitEntity` trong `init()`; `app.Main` đăng ký và reconcile theo thứ tự phụ thuộc. Sự kiện đi
  qua `pkg/events` (topic và payload có kiểu, version trong payload).

## Xác thực và phân quyền

- **ADR-105. Một nơi cấp token (JWKS), mọi nơi khác chỉ xác minh.** Issuer ký EdDSA và công bố
  `/.well-known/jwks.json`; verifier dùng `JWKS_URL`, không bao giờ ký (`501 not_token_issuer`); xoay khoá không
  cần restart. Service gọi service chuyển tiếp token người gọi, không tự ký thay. RSA tĩnh chỉ là đường chuyển tiếp.
- **ADR-120. RBAC ở router, ABAC khi cần.** Entity deny-by-default cho non-admin; deny thắng allow; field và
  record allow-by-default khi không có policy. Role đọc mới mỗi request (cache 45 s cho role/policy; session
  bị thu hồi, khoá tài khoản, khoá MFA kiểm ngay). Mọi operation quản trị khai mức truy cập ở `operationAccess`
  kèm test từ chối; "admin" định nghĩa một chỗ (`internal/access`).
- **ADR-115. Role theo phạm vi tài nguyên.** `role_assignments` cho role chỉ có hiệu lực trong một scope
  (ví dụ analyst trên zone Z). Quyền = OR của các *nhóm role*; một record truy cập được nếu một nhóm cho phép
  hành động, phủ record, và qua policy record **chỉ với role của nhóm đó** — không gộp role ở mọi scope (rò
  quyền giữa zone). Cùng ADR: API key và service account, TOTP MFA, danh sách session đăng nhập thu hồi được,
  resource quyền ảo `resource:<name>`, audit chuỗi băm có export, SCIM 2.0 người dùng, SSO OIDC, owner tenant,
  support grant. Chưa có: WebAuthn, mã hoá TOTP secret ở trạng thái nghỉ, SAML nhóm/role mapping.
- **ADR-124. Mặc định an toàn.** Cookie `Secure` trừ `COOKIE_SECURE=false`; đếm lần thử mật khẩu *trước* khi
  so mật khẩu; tài khoản khoá không bị so mật khẩu; SAML/OIDC gắn với trình duyệt đã bắt đầu; mọi
  `EntityAction` phải khai quyền. Không đọc `X-Forwarded-For` trực tiếp (`httpx.ClientIP`). Rate limiter quên
  người gọi im 1 phút và theo dõi tối đa 100 000.
- **ADR-108. Bootstrap cộng thêm, không bao giờ ghi đè.** `bootstrap.Bootstrap{Roles, Grants, Users}` khai bằng
  Go, áp bằng `bootstrap.Apply`/`app.BootstrapMain`; chỉ tạo khi chưa có, mật khẩu chỉ từ `SecretRef`
  (không mật khẩu mặc định; production thiếu mật khẩu thì dừng). Không bao giờ đổi thành sync xoá/ghi đè.
- **Credential của tenant:** nhiều credential có tên (`authorization|secret|userpass`), giá trị chỉ ghi, lưu
  ở DB (AES-256-GCM) hoặc kho ngoài (Vault/OpenBao, AWS, GCP), tham chiếu dẫn xuất từ row; credential đang
  dùng không xoá được (409).

- **Trạng thái toàn cục (roadmap 129).** Chỉ hai loại được phép: registry khai từ `init()` (`metadata.SubmitEntity`,
  `permission.DeclareResource`, `bootstrap.Submit`) và cấu hình đặt một lần lúc khởi động (`identity.UseMFASecretSealer`,
  `env.SetFallback`). Không thêm loại khác; thứ cần đổi theo request đi qua tham số.

## Công việc nền

- **ADR-125b. Cron: lượt chạy được claim trước khi chạy** (lease token có hạn, gia hạn khi chạy, mất lease
  thì huỷ, kết quả ghi bởi người giữ lease). At-least-once, không phải exactly-once. Job Direct chạy nền,
  `CRON_DIRECT_CONCURRENCY` (8) cùng lúc. Delivery đang bị giữ thì `Defer`, không ack bỏ.

## Frontend và sản phẩm

- **ADR-FE. metap không có frontend.** `@metap/platform-ui` (`../platform-ui`) và `@metap/ui` (`../design-system`)
  là repo riêng. Phiên là cookie `HttpOnly` + cookie CSRF đọc được (mutation bằng cookie cần `X-CSRF-Token`);
  401 = phiên đã hết. `/metadata/openapi.json` công khai; kiểu metadata của platform-ui sinh từ đó, không sửa tay
  (route `/admin/*` và `/auth/*` không nằm trong OpenAPI, kiểu viết tay cạnh hook). Chuẩn đầy đủ:
  [guides/04-chuan-kien-truc-frontend.md](../../guides/04-chuan-kien-truc-frontend.md).
- **ADR-SIB. Repo anh em (2026-12-05/08):** `../waap` là sản phẩm hạ nguồn thật duy nhất; `../tenant-manager`
  giữ tenancy; `../metap-lowcode` lưu trữ (không port); `metap-demo-crm`, `metap-demo-jira` bỏ.
