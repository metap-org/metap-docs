# 129. Audit kiến trúc trước v1 (kế hoạch, 2026-12)

**Trạng thái: đợt 1 xong (2026-12-10), xem mục 4.**

Roadmap 123 đã audit quy ước, bảo mật bề mặt và tính đúng đắn của từng đoạn mã. Đợt này hỏi câu hỏi khác: kiến trúc hiện tại có
đúng như ADR nói không, và cái gì phải chốt hoặc bỏ trước khi gọi là v1. Không sửa trong lúc audit; mỗi phát hiện ghi lại, rồi sửa theo
lô ở các PR riêng.

## 1. Phạm vi

| Repo | Quy mô (2026-12-10) | Trong phạm vi |
|---|---|---|
| `metap` | 89 package Go, ~2 700 tên export trong `pkg/`, 70 migration, 5 binary trong `cmd/` | toàn bộ |
| `waap` | 52 package (m-/c-, e-edge, a-api) | cách dùng metap, ranh giới 4 plane |
| `tenant-manager` | 12 package | cách dùng metap, hợp đồng `/lifecycle` |
| `platform-ui` | | chỉ hợp đồng với backend (OpenAPI, cookie/CSRF, kiểu sinh tự động) |

Ngoài phạm vi: `design-system`, `metap-themes`, `metap-lowcode` (archive), soát lỗi từng dòng (đã có 123/124).

## 2. Hạng mục

Mỗi hạng mục: câu hỏi, cách kiểm, đầu ra.

### A. Ranh giới và phụ thuộc (ADR-005, ADR-118, ADR-119)
- Đồ thị import thật có đúng một chiều transport → service → lõi → Postgres không; có package lõi nào import `web`, có chu trình không.
- `internal/admin/<slice>` có slice nào import slice khác; `rules.go` có import pgx hay `net/http`.
- Có package `pkg/` nào biết entity nghiệp vụ; `pkg/kit` còn chỉ stdlib.
- Luật depguard có phủ hết các ranh giới ADR nêu không, hay chỉ một phần.
- Cách kiểm: `go list -deps -f` dựng đồ thị, so với bảng ranh giới; đọc `.golangci.yml`.

### B. Bề mặt API công khai cho v1 (ADR-116, ADR-109)
- Tên export nào trong `pkg/` không ai dùng (metap, waap, tenant-manager): ứng viên bỏ hoặc chuyển vào `internal/`.
- Thứ còn treo: `expand` (khoá nhận nhưng bỏ qua), `EntityField.RefersTo`, tham số `tenantID` không dùng sau roadmap 128.
- REST: tên route, mã lỗi, phân trang có nhất quán giữa CRUD, action và operation huma; OpenAPI hai nguồn (`/metadata/openapi.json`,
  `/metadata/api.json`).
- Cách kiểm: `deadcode`/`staticcheck` chạy trên cả ba repo cùng lúc; đối chiếu OpenAPI với `routes.golden`.

### C. Mô hình dữ liệu và migration (ADR-106, ADR-126, ADR-128)
- Bảng và cột còn sót sau roadmap 128: `control.*`, `tenant_id` còn lại, tên `metadata.*` cũ so với `meta_*`.
- 70 migration: baseline có khớp chuỗi migration không; mọi migration sau 0061 có `.down.sql`.
- Index: index thừa, thiếu index cho khoá ngoại và các truy vấn nóng (session, audit, outbox, cron).
- Cách kiểm: dựng DB từ migration, đọc `pg_catalog`, so với baseline; `EXPLAIN` vài truy vấn nóng.

### D. Tenancy (ADR-128)
- Khoá định tuyến còn ở đâu (token, `RequestContext.TenantID`, `tenantctx`, `DEFAULT_TENANT_ID`): thứ nào vẫn cần, thứ nào chỉ là đuôi.
- Đường nhiều tenant: `tenancy.Router`, `TenantRegistry`, `WorkspaceLifecycle` với tenant-manager. Chưa sản phẩm nhiều tenant nào chạy
  end-to-end.
- Cách kiểm: grep và đọc mã; một test end-to-end nhỏ metap + tenant-manager hai tenant.

### E. Nhất quán và giao dịch (ADR-002, ADR-122, ADR-127)
- Chỗ nào ghi ra ngoài transaction nghiệp vụ: audit cũ chưa qua outbox (`ResendInvitation`, `VerifyDomain` ở roadmap 123), entity ảo
  (không atomic, có chủ đích), cache attribute.
- Consumer nào chưa idempotent theo `MessageID`.
- Cách kiểm: liệt kê mọi `Begin`/`Step`/`Emit`/`audit.Enqueue` và đường gọi ra mạng.

### F. Bảo mật ở mức kiến trúc (ADR-120, ADR-124, ADR-115)
- Số đường xác thực (JWT session, API key, OAuth2 client, SCIM, SSO OIDC/SAML, service token): mỗi đường kết thúc ở đâu, có đi qua
  cùng một chỗ kiểm role không.
- Trạng thái toàn cục: 16 biến package được ghi lúc chạy (registry `DeclareResource`, `SubmitEntity`, `UseMFASecretSealer`...): cái nào
  chấp nhận được, cái nào nên truyền qua tham số.
- Secret: mọi nơi giữ giá trị bí mật (credential, TOTP, OIDC client secret, khoá JWKS) và cách xoay khoá.
- Cách kiểm: vẽ luồng xác thực; grep biến package; đối chiếu bảng `operationAccess`.

### G. Vận hành
- Ba nguồn cấu hình (env, YAML, DB): khoá nào ở đâu, thứ tự ưu tiên có nhất quán.
- Thứ tự khởi động, health/readiness, graceful shutdown của 5 binary; `notification-worker` còn ai dùng không.
- Quan sát: metrics, log, trace có đủ để vận hành (outbox tồn đọng, audit drain trễ, cron lease mất).
- Cách kiểm: đọc `cmd/*`, `pkg/app`, docker compose của waap.

### H. Test và chất lượng
- Mật độ test theo package (ví dụ `internal/oauth2routes`, `cronroutes`, `attachmentroutes` không có test trong package, chỉ được test
  của `pkg/web` phủ gián tiếp).
- Tỉ lệ unit và integration, thời gian CI, test nào phụ thuộc mạng ngoài.
- Cách kiểm: `go test -cover` từng package; đọc workflow CI.

### I. Hạ nguồn
- waap: tuân thủ ADR (một service, 4 plane, `model/`, guard); chỗ nào làm lại thứ metap đã có.
- tenant-manager: dùng hàm nội bộ nào của metap; hợp đồng `/lifecycle` có test hai phía.
- platform-ui: kiểu sinh từ OpenAPI có lệch backend không; frontend còn gửi tham số backend bỏ qua (`expand`).

### K. API nội bộ có tuân thủ cách viết của metap không
Theo bảng "Which way to write an HTTP operation" của metap: record qua entity, thao tác khác qua declared action (`pkg/action`), route
viết tay chỉ khi action không diễn đạt được, mọi listener qua `pkg/kit/httpx` và `router`, lỗi là `*action.Error` với mã từ `errcode`
(hoặc `model/` ở waap), truy cập khai một lần mỗi nhóm route.
- Liệt kê mọi route viết tay ở metap, waap, tenant-manager; mỗi route: vì sao không là action, đi qua gate nào.
- Tìm `http.NewServeMux`, `http.Error`, `json.NewDecoder(r.Body)`, `json.NewEncoder(w)` ngoài `httpx`, mã lỗi gõ bằng chuỗi.
- Kiểm `.golangci.yml` của từng repo có cùng luật depguard với metap không.
- Khảo sát sơ bộ (2026-12-10), sẽ kiểm lại khi audit:
  - waap: 108 chỗ dùng `pkg/action`, 0 `CallHandler` tự đăng ký; route viết tay chỉ `ingest` và `/health` của control, qua `httpx`.
    `spike/adr-0031` dùng `http.Error` (mã thử nghiệm, nên xoá hoặc loại khỏi lint).
  - tenant-manager: action viết bằng `action.OnRecord`; `lifecycle.Handler` dựng `http.NewServeMux` trần, trái luật "một router"
    của metap, và `.golangci.yml` của repo không có luật depguard đó.
  - metap: mã lỗi gõ bằng chuỗi ở `cronroutes` (`cron_job_not_found`), `pkg/web/errors.go` và `pkg/action/helpers.go` (`tenant_unavailable`,
    `tenant_not_found`, lặp ở hai nơi), `pkg/action/list.go` (`unknown_list_view`), `transition.go` (`no_workflow`), `router.go` (`not_found`).

### J. Tài liệu so với mã
- Mỗi ADR còn đúng không; `CLAUDE.md` (~70 KB) ghi gì sai hoặc đã cũ; arc42 05 có khớp package thật.

## 3. Cách làm

1. **Thu thập số liệu (máy làm):** đồ thị import, deadcode ba repo, độ phủ test, danh sách biến toàn cục, so DB với baseline.
2. **Đọc theo hạng mục:** A, B, K, E, F trước (ảnh hưởng v1 nhiều nhất), rồi C, D, G, H, I, J.
3. **Ghi phát hiện:** mỗi phát hiện có mức (P0 chặn v1, P1 nên sửa trước v1, P2 sau v1), bằng chứng (`file:line` hoặc lệnh), đề xuất,
   và hạng mục ADR liên quan. Không sửa trong lúc audit.
4. **Báo cáo:** điền mục 4 của file này; mục nào là quyết định (không phải lỗi) thì liệt kê riêng để chủ dự án chọn.
5. **Sửa theo lô:** mỗi lô một PR, P0 trước.

Có thể chạy song song A–B–K, C–D, E–F, G–J nếu chủ dự án đồng ý dùng nhiều agent.

## 4. Kết quả (đợt 1, 2026-12-10)

Số liệu lấy bằng `go list` (đồ thị import), `deadcode` chạy từ mọi binary của metap, waap và tenant-manager, một DB dựng từ 70 migration,
và grep. Danh sách hàm không binary nào gọi: `129-deadcode-2026-12-10.txt` (125 hàm, 17 trong đó là bản giả cho test).

### Tóm tắt

Không có P0: không lệch nào khoá cứng hay làm vỡ bề mặt v1. Kiến trúc tầng giữ đúng (một chiều, slice admin không import nhau, kit chỉ
stdlib). Phần lớn phát hiện là **hai cách làm cùng một việc** và **mã chết còn lại sau các đợt bỏ tính năng**, cần chốt trước v1 vì sau
v1 mỗi thứ export là một cam kết.

### P1: nên sửa trước v1

| # | Hạng mục | Phát hiện | Bằng chứng | Đề xuất |
|---|---|---|---|---|
| 1 | K, B | **Hai cách phục vụ declared action.** tenant-manager đăng ký qua `app.Options.Actions` + `action.Registry` (`action.OnRecord`); waap tự gắn từng route `POST /api/<entity>/.../actions/<name>` bằng `web.RecordRoutes` + `web.CanRunAction` + `web.Record/Collection` trong `routes.go` của từng domain. Bảng "Which way to write an HTTP operation" trong CLAUDE.md chỉ nói cách thứ nhất. `web.Record` và `action.Record` trùng tên, khác nghĩa. | `m-management/zones/zone/routes.go:57-90`; `tenant-manager/actions.go:59`; `pkg/web/entityroutes.go:44,95` | Chọn một cách cho v1 (gợi ý: giữ cả hai nhưng ghi rõ khi nào dùng cách nào, đổi tên `web.Record*` để không trùng `action.Record`), cập nhật CLAUDE.md. **Đã xong (lô 3, metap #158, waap #128):** giữ cả hai cách, bảng "Which way to write an HTTP operation" trong CLAUDE.md nói khi nào dùng cách nào; `web.Record*`/`Collection*` đổi thành `RecordAction*`/`CollectionAction*`. |
| 2 | B | **Cả hệ con không binary nào dùng**, vẫn export: `pkg/permission/cache` (MemoryCache, RedisCache, `NewPermissionServiceWithCache`), `eventbus.HandlerRegistry`, `sso` đăng nhập OAuth2 và `tenantauth` provider (`OAuth2Login*`, `FindOidcUser`, `JitProvisionOidcUser`, `LocalPasswordProvider`), `action.Gated`, `tenancy.ProvisionSchema` (schema-per-tenant đã bỏ ở roadmap 128), `reconciler` migration/quarantine (`RunMigration`, `Preflight`, `QuarantineBadRows`), `db/migrate.Run`. | `129-deadcode-2026-12-10.txt` | Xoá, hoặc chuyển vào `internal/` nếu còn test cần; mỗi thứ giữ lại phải có người dùng thật. **Đã xong (lô 1, 2026-12-11, metap #156, tenant-manager #15).** |
| 3 | E | **Hai đường ghi audit ở admin.** `kernel.run` dùng `Sink` (nguyên tử, qua outbox) khi có, `Fallback` (ghi thẳng, bỏ lỗi `_ = store.Record`) khi không; production có Sink (`pkg/web/state.go:297`) nhưng `WriteAudit` vẫn được gọi trực tiếp ở `kernel.go:252` và `deps.go:253`. Hai mục mở của roadmap 123 (`ResendInvitation`, `VerifyDomain`) vẫn ghi sau khi đổi dữ liệu. | `internal/admin/kernel/kernel.go:275-285`, `change.go:150` | Rà mọi chỗ gọi `WriteAudit`/`Auditor().Record`; đưa về Sink hoặc ghi rõ vì sao không. Bỏ `Fallback` khỏi đường production. **Xử lý (lô 2, metap #157):** `ResendInvitation` và `VerifyDomain` đã ghi qua `Change` (cùng transaction), mọi slice production có Sink; `Fallback` chỉ còn cho dịch vụ không có Sink và test, giờ ghi log khi mất entry thay vì nuốt lỗi. |
| 4 | G | **Partition audit chỉ được tạo bởi `cron-scheduler`.** Migration tạo sẵn đến 2027-12; sau đó nếu không chạy cron-scheduler, mọi entry rơi vào partition `default`. waap không chạy cron-scheduler. | `pkg/jobs/scheduler/auditpartitions.go`, `cmd/cron-scheduler/main.go:225`; waap `m-deploy` không có cron-scheduler | Cho `app.Run` (hoặc audit drain) gọi `audit.EnsurePartitions`, hoặc ghi vào checklist vận hành. **Đã xong (lô 2, metap #157):** `audit.RunPartitionMaintenance` chạy từ `app.Run` và `outbox-publisher`, có advisory lock; `AUDIT_PARTITION_INTERVAL_SECONDS=0` để tắt. |
| 5 | K, A | **tenant-manager dùng `http.NewServeMux` trần** cho `/lifecycle`, trái luật "một router"; `.golangci.yml` của tenant-manager không có depguard của metap, và depguard cũng không chặn được `http.NewServeMux` (chỉ chặn `chi`). | `tenant-manager/lifecycle/handler.go:34` | Đổi sang `pkg/kit/httpx/router`; thêm `forbidigo` cho `http.NewServeMux` ở cả hai repo; đồng bộ `.golangci.yml`. **Đã xong (lô 1, 2026-12-11, metap #156, tenant-manager #15).** |
| 6 | K, J | **Mã lỗi gõ bằng chuỗi trong chính metap**, có cặp bị lặp: `tenant_unavailable`/`tenant_not_found` ở cả `pkg/web/errors.go:32-38` và `pkg/action/helpers.go:195-199`; `cron_job_not_found` (`cronroutes/routes.go:31`), `unknown_list_view` (`action/list.go:166`), `no_workflow` (`action/transition.go:130`), `not_found` (`kit/httpx/router/router.go:152`). Mã lỗi là bề mặt v1. | như cột trước | Đưa vào `errcode`, bỏ bản lặp ở `web/errors.go`. **Đã xong (lô 1, 2026-12-11, metap #156, tenant-manager #15).** |
| 7 | K | **Quản trị cron và dashboard viết tay**, còn mọi quản trị khác là typed operation (`adminOp` + `operationAccess`): `/admin/cron-jobs*`, `PUT /dashboards/tenant-default`. Không có trong OpenAPI `/metadata/api.json`. | `pkg/web/testdata/routes.golden` | Chuyển sang typed operation, hoặc ghi lý do ngoại lệ. |
| 8 | J | **CLAUDE.md của metap còn nhiều câu sai so với mã:** `control.*` "vẫn còn `tenant_id`" (DB không có schema `control`), "`PLATFORM_TENANT_ID`/`/platform/config*` stay", 7 tên field "gateway" GraphQL, `switch-tenant`, `pkg/identity/mfa.go`, `peripherals.VerifyCredentials`, "reconcile `Entities` in order" lúc boot, "HTTP and gRPC use the same verifier", `httpapi/scim.go`, `../metap-demo-jira/web`. | grep trên `CLAUDE.md` | Viết lại CLAUDE.md (đã nằm trong roadmap), lấy bảng này làm danh sách sửa. **Đã sửa (lô 3, metap #158):** bỏ tên field gateway, `switch-tenant`, `control.*`/`peripherals`/`httpapi` lỗi thời, đường dẫn mfa/scim, câu về gRPC và boot reconcile. CLAUDE.md vẫn dài (~72 KB); rút gọn là việc riêng. |

### P2: sau v1 cũng được

| # | Hạng mục | Phát hiện | Đề xuất |
|---|---|---|---|
| 9 | A | Luật depguard chỉ phủ một phần ranh giới ADR: không có luật "slice admin không import slice khác", "lõi không import `pkg/web`" cho `pkg/query`, `pkg/metadata`, `pkg/jobs`... Hiện mã vẫn đúng (đồ thị import không có cạnh sai), nhưng không gì giữ nó. `pkg/jobs/scheduler` import `pkg/action` (worker ở tầng service, không phải lỗi). | Thêm luật depguard tương ứng. |
| 10 | C | 6 khoá ngoại không có index đứng đầu: `meta_invitations(user_id)`, `meta_mfa_challenges(user_id)`, `meta_oauth_authorization_codes(client_id)`, `meta_oauth_clients(service_user_id)`, `meta_oauth_pending_authorizations(client_id)`, `meta_oauth_refresh_tokens(replaced_by)`. | Thêm index khi bảng lớn lên (xoá user/client quét cả bảng). |
| 11 | C, D | `meta_reconciler_entity_status` còn cột `tenant_id` (bảng duy nhất), `pkg/reconciler/status.go` vẫn lọc theo nó. | Bỏ cột ở migration tiếp theo. |
| 12 | F | Trạng thái toàn cục ghi lúc chạy: `metadata.SubmitEntity`, `permission.DeclareResource`, `bootstrap.Submit` (registry từ `init()`, chấp nhận được), `identity.UseMFASecretSealer`, `env.SetFallback`. Hai cái sau là cấu hình đặt lúc khởi động qua biến toàn cục. | Chấp nhận, ghi vào ADR; không thêm biến toàn cục mới. |
| 13 | G | `cmd/notification-worker` chỉ log mọi workflow transition, không deploy nào chạy nó. | Xoá hoặc ghi là ví dụ. |
| 14 | B | `web.WriteJSON = httpx.WriteJSON` là biến forward, trái quy tắc "không thêm hàm chỉ gọi hàm khác". | Bỏ, gọi thẳng `httpx`. |
| 15 | K | ~~waap: `spike/adr-0031` dùng `http.Error`.~~ Không phải lỗi: là mã đo có chủ đích (module Go riêng, ADR-0031 dẫn tới để chạy lại), như `devtools/`. | Giữ. |
| 16 | I | platform-ui vẫn gửi `expand`, backend bỏ qua. | Quyết bỏ `expand` (cả FE) hay làm lại. |

### Đã sửa (P2, 2026-12-11, metap #154, tenant-manager #14)
- **9:** luật `forbidigo` chặn `http.NewServeMux` (trừ router và SCIM, bỏ qua test); depguard `core-below-transport` và `slice-isolation`.
- **10, 11:** migration 0070: index dưới 6 khoá ngoại; `meta_reconciler_entity_status` bỏ `tenant_id`, khoá theo tên entity.
- **12:** giữ, ghi vào ADR (mục "Trạng thái toàn cục").
- **13:** xoá `cmd/notification-worker` và `pkg/messaging/notify`.
- **14:** bỏ `web.WriteJSON`; tenant-manager cũng dùng nó, đã đổi sang `httpx.WriteJSON`.
- **H:** test thêm cho `rolestore` (18% → 63%) và `auth/sso` (31% → 56%).
- **16 (`expand`):** làm lại trong service (metap #155): tối đa 5 field tham chiếu, đọc theo lô với quyền người gọi, `null` khi mất hoặc không đọc được.

### Đã kiểm, không phải lỗi
- Đồ thị import một chiều; `pkg/web` chỉ giữ `pgxpool` làm handle, không import `pgconn`/`pgtype`/AMQP; slice admin không import nhau; `kit` chỉ stdlib.
- DB dựng từ migration: chỉ còn một bảng có `tenant_id` (mục 11); không còn schema `control`; tên bảng thống nhất `meta_*`.
- waap: 108 chỗ dùng `pkg/action`, route viết tay của control plane qua `httpx`; không có `CallHandler` tự đăng ký.

### H. Độ phủ (integration, chỉ có Postgres, 2026-12-10)
- Ba package cần dịch vụ ngoài thì fail vì máy audit không có: `messaging/eventbus` (RabbitMQ), `permission/cache` (Redis), `secrets/backend`
  (OpenBao). CI có các dịch vụ này.
- Thấp nhất (độ phủ do test trong chính package): `internal/admin/kernel` 7,5%, `permission/rolestore` 18,3%, `auth/sso` 31,4%,
  `db/migrate` 38,2%, `auth/identity` 40,2%, `messaging/outbox` 40,3%, `internal/signin` 41,8%, `jobs/scheduler` 46,7%. Một phần được
  test của package khác phủ (ví dụ `kernel` qua test của `internal/admin`), con số này không tính phần đó.
- Không có test trong package: 4 nhóm `internal/*routes` (được `pkg/web` phủ gián tiếp), `kit/shutdown`, các `cmd/*`.
- Đề xuất (P2): ưu tiên `rolestore` (quyền) và `auth/sso` (đăng nhập), vì là đường bảo mật.

### Chưa làm trong đợt này
D (đường nhiều tenant end-to-end), F chi tiết (vẽ luồng xác thực), G (thứ tự khởi động, health của từng binary), I
(hợp đồng `/lifecycle` hai phía), và đọc từng tham số `tenantID` còn thừa.


## 5. Quyết định phạm vi (2026-12-10, chủ dự án giao cho người làm audit tự quyết)

- **Phạm vi:** metap toàn bộ; waap và tenant-manager ở mức cách dùng metap và hợp đồng giữa các repo (mục I, K); platform-ui chỉ hợp đồng.
- **Không chạy song song nhiều agent:** một người đọc hết để các phán đoán nhất quán; số liệu lấy bằng công cụ.
- **Bề mặt phải ổn định cho v1** (thay đổi sau v1 cần chính sách tương thích): REST `/api/{entity}` và route action, dạng lỗi
  `{"error":{code,message}}` và các mã trong `errcode`, metadata DSL (`metadata.*`), API viết handler (`pkg/action`), `app.Options`, tên khoá
  cấu hình và biến môi trường, chuỗi migration nền tảng. Mọi thứ khác trong `pkg/` được coi là chưa ổn định; `internal/` không cam kết gì.
- Phân mức: lỗi hoặc lệch làm vỡ hay khoá cứng bề mặt trên là P0; lệch khỏi ADR/quy ước mà sửa sau v1 tốn hơn là P1; còn lại P2.

## Đã làm thêm (lô 4, 2026-12-11)

- **Hợp đồng `/lifecycle`** (metap #159, tenant-manager #16): `tenancy.ErrWrongState` là lỗi duy nhất của `WorkspaceLifecycle` cho
  "workspace không ở trạng thái áp dụng"; xoá workspace chỉ trả 409 cho đúng lỗi đó (trước đây lifecycle sập cũng bị báo
  "đã có lịch xoá"). Thêm `TestTheLifecycleWireContract` (mã trạng thái, body, validation, sentinel qua client).
- **E2E nhiều tenant** (metap #159): `TestTwoTenantsOnTheirOwnDatabasesNeverSeeEachOther` — hai tenant, mỗi tenant một DB, một service
  và một router; dữ liệu, outbox không rò sang tenant kia, tenant bị suspend bị từ chối.
- **Tài liệu**: luồng xác thực mỗi request, đăng nhập (chọn tenant, SSO enforced, MFA) ở `06-runtime`; thứ tự khởi động từng
  tiến trình ở `07-deployment`. Phát hiện và sửa: `app.Run` không chạy publisher outbox (chỉ audit drain).
- **#7 (route cron/dashboard viết tay) — quyết định: chưa chuyển sang typed operation.** 11 route (~850 dòng), đều đã nằm đúng một
  nhóm truy cập, có test và có trong `routes.golden`; chuyển sẽ đổi `api.golden.json`, buộc sinh lại kiểu của platform-ui và
  chạm API mà UI đang dùng, mà lợi ích chỉ là mô tả OpenAPI. Làm khi platform-ui thật sự cần client có kiểu cho cron/dashboard;
  lúc đó chuyển cả hai nhóm cùng lúc để không có nửa này nửa kia.

