# 128. Tenancy ra khỏi lõi metap: mỗi tenant một DB, quản lý tenant ở repo riêng (ADR, P0 thiết kế)

Chủ dự án nêu (2026-11-30): phần tenancy của metap gần như vô dụng. metap là **base**. Muốn tenancy thật thì tách hẳn **một repo khác** làm
tenancy, **không share DB nữa, mỗi tenant luôn một DB riêng**. Một sản phẩm như waap thì không cần tenant gì cả; nếu bật chế độ tenant thì
chỉ cần đọc tenant id từ header (hay thứ tương tự) để resolve connection tới DB. Phần quản lý tenant và hạ tầng (infra context) nằm ở repo kia.
Thêm: **không ép `tenant_id` vào đầu mọi index của entity nữa.**

**Trạng thái (2026-12-04): P1-P4 xong. metap không còn registry tenant, tầng config trong DB, bảng của tầng khác, sentinel `PlatformTenantID` hay cổng platform-admin; tenant chỉ còn là khoá định tuyến (token, `RequestContext.TenantID`, `Router`, hợp đồng rule-set).**
phụ thuộc vào chúng. Xây trên roadmap 121 (`scope.Scope`) và 127 (entity ảo, `Scope` luôn có tenant).

## 1. Vấn đề (đo từ mã, 2026-11-30)

- **Tenancy ăn vào khắp nơi.** 268 file Go (không tính test) nhắc tới tenant; 40 trong 62 migration có `tenant_id`; 56 chỗ gọi vào
  `tenancy.Router`/`Begin(ctx, tenantID)`; `PLATFORM_TENANT_ID` (tenant giả `Uuid.Nil`) xuất hiện ở 9 chỗ để chứa danh tính platform admin.
- **Chiến lược `Schema` (schema riêng cho mỗi tenant) chưa bao giờ chạy thật** (`CLAUDE.md`: mọi tenant `Schema` đang có đều dùng `public`).
  Chỉ còn `DedicatedDb` là cô lập thật, nhưng nó là ngoại lệ chứ không phải đường chính: lõi vẫn viết cho "nhiều tenant trong một DB".
- **Reconciler ép `tenant_id` vào index** (`pkg/reconciler/compile.go`): mỗi bảng có thêm một index chỉ trên `tenant_id`; `withTenantPrefix`
  đặt `tenant_id` lên đầu index của mọi field và mọi index composite; `unique` mặc định bị scope theo tenant (`uniqueScope`), nên
  `waf.zones.hostname` và `waf.domains.apexDomain` phải khai `uniqueScope: global` để giữ unique toàn nền tảng. Với một DB cho một tenant, toàn
  bộ phần này thừa: index phình, unique mang nghĩa sai.
- **Mọi truy vấn mang `tenant_id = $n`** (`PlanList`, aggregate, record policy), `scope.Scope` bắt buộc có tenant, audit chain tách theo tenant,
  tầng cấu hình có tier `tenant_configs`. Đúng khi dùng chung DB, thừa khi mỗi tenant một DB.
- **Phần quản lý tenant nằm trong lõi** (`pkg/tenancy`: registry, provisioning, `tenant_admin`, hostname, quyền platform admin;
  `/platform/tenants*`, signup, owner recovery, support access) dù chỉ một loại sản phẩm cần.

## 2. Đã chốt (lời chủ dự án)

1. metap là base, **không có tenancy trong lõi** như một khái niệm nhiều-tenant-một-DB.
2. Tenancy thật là **repo riêng**; mỗi tenant **luôn một DB riêng**, không share.
3. Chế độ tenant của một sản phẩm: **đọc tenant id từ header (hay host) để resolve connection** tới DB của tenant. Không có chế độ khác.
4. Quản lý tenant và infra context (tạo, tạm ngưng, xoá, provision DB, DSN, migrate hàng loạt) ở **repo tenancy**.
5. **Index và unique của entity không còn tiền tố `tenant_id`.**
6. Sản phẩm không cần tenant (ví dụ waap, theo lời chủ dự án) chạy **không có khái niệm tenant**.
7. **Người dùng không chuyển tenant được** (chủ dự án, 2026-11-30). Một tài khoản thuộc đúng một DB. Tài khoản ở org nào là việc của từng
   application; DB tenant đã tách riêng. Hệ quả ở §3.4.
8. **waap không có tenant, dùng chung một DB** (chủ dự án, 2026-11-30). waap chạy ở chế độ không tenant; nó không dùng repo tenancy.
   "Khách" của waap, nếu có, là dữ liệu trong DB đó (entity `account` và quyền theo scope `zone`/`account`), không phải một DB riêng. Hệ quả ở §3.5.
9. **Billing của waap làm lại được** (chủ dự án, 2026-11-30: "đập đi xây lại"). Chính waap là thứ làm lộ ra việc kiến trúc tenant của metap chưa phù hợp,
   nên billing không phải ràng buộc cho thiết kế; nó khoá bằng `customerTenantId` và sẽ được xây lại trên `account`.

## 3. Thiết kế

### 3.1 Điểm nối duy nhất

Lõi chỉ biết một interface, nhận request và trả về nơi dữ liệu nằm:

```go
// pkg/db hoặc pkg/web (tên chốt ở P1)
type Connector interface {
	// Pool trả về pool của DB mà request này đọc ghi. Chế độ không tenant: một pool cố định.
	Pool(ctx context.Context, r *http.Request) (*pgxpool.Pool, error)
}
```

- Mặc định `SinglePool(pool)`: không tenant, không header.
- Repo tenancy cung cấp `Connector` khác: đọc header (hay host), tra registry, trả pool của tenant (cache theo DSN, DSN lấy từ secret store).
- `crud.TxBeginner` đã là interface nhỏ ở phía tiêu thụ; `*tenancy.Router` hiện thoả nó. Hướng đi: `TxBeginner` mới không nhận `tenantID`,
  hoặc nhận một khoá không trong suốt do `Connector` định nghĩa (xem §6, điểm 3).

### 3.2 Cái ở lại metap và cái chuyển đi

| Ở lại metap (chạy trong một DB) | Chuyển sang repo tenancy |
|---|---|
| entity, CRUD, workflow, audit chain, outbox | registry tenant, provisioning, trạng thái tenant (active, suspended, xoá có thời gian giữ) |
| user, role, policy, session, MFA, API key, SSO của **DB đó** | `/platform/tenants*`, platform admin, `PLATFORM_TENANT_ID` |
| `Connector` (điểm nối) và `SinglePool` | resolve header, host, `tenant_hostnames`, cache pool, DSN trong secret store |
| `migrate generate/up/down` cho **một** DB | chạy `migrate up` cho cả đội DB (fan-out), theo dõi tenant nào đã tới phiên bản nào |
| `scope.Scope` (chiều `zone`, `account`...) | signup tạo tenant, owner recovery, support access (cần tenant để cấp quyền) |

Hai dòng cuối bảng là **chưa kiểm** theo từng hàm: signup, owner recovery và support access hiện nằm trong `internal/admin`/`internal/signin`
và gọi `tenancy` ở nhiều chỗ. P2 phải liệt kê chính xác trước khi chuyển (§7).

### 3.4 Hệ quả của "không chuyển tenant" (đã chốt)

Các thứ sau chỉ có nghĩa khi một người thuộc nhiều tenant, nên **bỏ khỏi lõi** (không chuyển sang repo tenancy):

- `switch-tenant`, `GET /me/tenants`, và chọn tenant lúc đăng nhập khi một địa chỉ email có nhiều tenant.
- Cơ chế "danh tính dùng chung" (một identity, nhiều member): MFA theo identity, `ResetMfa`/`ResetPassword` có guard danh tính dùng chung,
  email unique toàn cục (`users_email_unique`) thành unique **trong DB**.
- Signup mà "địa chỉ đã có tài khoản thì chỉ thêm tenant thứ hai": signup tạo tenant mới là việc của repo tenancy, và tài khoản đầu tiên nằm trong DB mới.
- Việc đăng nhập một lần cho nhiều tenant: ngoài phạm vi lõi (xem §6.1).

*Chưa kiểm:* danh sách đầy đủ các chỗ trong `internal/signin`, `internal/admin/users`, `internal/admin/mfa` dựa vào danh tính dùng chung; P2 phải liệt kê
và gỡ chúng trước khi chuyển. Phần này là thay đổi hành vi thật cho mọi sản phẩm đang dùng nhiều tenant, nên cần một mục trong ghi chú phát hành.

### 3.5 Hệ quả với waap (đã chốt)

waap là sản phẩm đầu tiên chạy ở chế độ không tenant. Các chỗ phải đổi, đều **chưa kiểm từng chỗ**, P3 liệt kê:

- Token đọc của Analytics (`zoneAccess`, claim `zones`) và `a-api` bắt buộc tenant (`scope.ForTenant`): tenant thành hằng số, quyền theo zone giữ nguyên.
- Ruleset ở edge và khoá Redis đang gắn tenant: khoá không còn thành phần tenant.
- Billing và gói theo tenant (`customerTenantId` trong `Subscriptions` và yêu cầu đổi gói): **xây lại** trên `account` (đã chốt, §2 mục 9), không cần giữ tương thích.
- Dữ liệu đang có trong DB dev của waap nằm dưới nhiều tenant: phải quyết định gộp về một tenant hằng số thế nào (và `unique` trước đây theo tenant,
  như `waf.zones.hostname`, đã `global` nên không đụng).
- `waf-bootstrap` (`BOOTSTRAP_TENANT_IDS`) đổi thành bootstrap cho một DB.

### 3.3 Chế độ không tenant

- `RequestContext.TenantID` vẫn tồn tại nhưng là **hằng số** (`uuid.Nil`) khi không có `Connector` tenant. Nhờ vậy `Scope`, audit, entity ảo
  và mọi code đã viết xong không phải đổi chữ ký ở P1.
- Truy vấn vẫn mang `tenant_id = <hằng số>`: thừa chứ không sai. Bỏ dần ở P3.
- Phân quyền theo scope (`zone`, `account`) **không đổi**: đó là cô lập trong một DB, không phải tenancy.

## 4. Index và unique (điểm riêng)

- Reconciler không thêm index `tenant_id` riêng, không đặt `tenant_id` làm tiền tố index của field hay index composite.
- `unique` chỉ còn nghĩa là unique trong DB. `uniqueScope` và `ResolveUniqueScope` bỏ; `uniqueScope: global` trong waap bỏ theo.
- Cột `tenant_id`: ở chế độ không tenant là **cột trần** (không index, không nằm trong unique, không có trong điều kiện sinh mới), chờ P3 bỏ hẳn.
- **Chuyển DB đang chạy:** index và unique hiện có mang tiền tố `tenant_id`, nên cần xây lại. Đây là migration nặng trên bảng lớn
  (`CREATE INDEX CONCURRENTLY` rồi bỏ index cũ, theo roadmap 126: `migrate generate` sinh SQL, người duyệt rồi chạy). Với waap phải có kịch bản
  riêng; unique đang tenant-scoped sẽ trở thành unique toàn DB, nên **phải kiểm trước** dữ liệu hiện có không trùng giữa các tenant.

## 5. Không làm

- Không giữ lại chiến lược `Schema` (schema riêng một tenant): không có use case, và DB riêng cô lập tốt hơn.
- Không thiết kế tenancy kiểu "nhiều tenant một DB" trong repo tenancy. Nếu cần, đó là sản phẩm khác.
- Không chuyển dữ liệu tenant giữa các DB (di chuyển tenant) ở v1.
- Không đụng `scope.Scope` ở P1 (entity ảo và waap đang dựa vào nó, roadmap 121 và 127).

## 6. Điểm mở (chưa chốt, kèm đề xuất)

1. **Danh tính người dùng nằm ở đâu.** *Đã chốt (§2, mục 7):* user nằm trong DB tenant, không chuyển tenant. Phải biết tenant trước khi đăng nhập
   (header hoặc host). Ai cần một lần đăng nhập cho nhiều tenant thì dùng IdP bên ngoài, việc của từng application, không phải của lõi.
2. **waap có cần "khách" không.** *Đã chốt (§2, mục 8):* không. waap không tenant, chung một DB. Điều đó cũng có nghĩa không có cô lập DB giữa
   các khách của waap; ranh giới giữa họ chỉ là quyền theo scope.
3. **Khoá resolve có kiểu gì.** `Begin(ctx, tenantID uuid.UUID)` có ở 56 chỗ. Bỏ `tenantID` khỏi chữ ký là thay đổi rộng; giữ `uuid.UUID` ở chế độ không
   tenant (hằng số) thì đổi ít. *Đề xuất:* P1 giữ chữ ký (tenant hằng số), P3 mới gỡ.
4. **Dữ liệu và lịch sử hiện có.** Bảng của metap đang chung `public` (tenant `Schema`). Kịch bản chuyển cho mỗi tenant đang có (sao DB, bỏ `tenant_id`
   khỏi index) thuộc repo tenancy hay là bước một lần trong metap? *Đề xuất:* một lệnh một lần trong repo tenancy, vì nó cần danh sách tenant.

## 7. Kế hoạch và kiểm chứng

| Bước | Nội dung | Điều kiện xong |
|---|---|---|
| P0 | Tài liệu này | chủ dự án duyệt; §6 điểm 1 và 2 đã chốt, còn điểm 3 và 4 chờ đề xuất được xác nhận |
| P1 (chia P1-A index, P1-B `Connector`, xem §8) | `Connector` và `SinglePool`; `app.Run` dùng nó thay vì `Router` cứng; chế độ không tenant (tenant hằng số); reconciler **không** thêm index `tenant_id` và không tiền tố, `uniqueScope` bỏ | toàn bộ test hiện có xanh; entity mới sinh index không có `tenant_id`; một service chạy không có `tenancy.Router` |
| P2 | Repo tenancy: lập danh sách chính xác cái chuyển (§3.2), chuyển registry, provisioning, `/platform/tenants*`, signup, platform admin; `Connector` đọc header; fan-out migrate | một sản phẩm thử chạy hai tenant hai DB qua header, cô lập kiểm bằng test; `metap` không import repo tenancy |
| P3 | Gỡ `tenant_id` khỏi truy vấn, `Scope`, audit chain; migration bỏ cột và xây lại index cho DB đang chạy | waap (và sản phẩm khác đang dùng) chạy ổn không tenant; không còn index tiền tố `tenant_id` |
| P4 | Dọn: `PLATFORM_TENANT_ID`, tier `tenant_configs`, `TENANT_SCOPED_TABLES`, tài liệu | không còn ký hiệu tenant trong lõi ngoài `Connector` |

Kiểm riêng cho từng bước:

- P1: test reconciler (`compile_test.go`) đổi: kỳ vọng `"tenant_id", "departmentId"` thành `"departmentId"`; test hồi quy cho index đã tồn tại trên DB cũ
  (reconcile không bỏ và không tạo lại đột ngột, chỉ báo trong `migrate generate`).
- P2: test cô lập hai DB (một tenant không đọc được dòng tenant kia kể cả khi sai header); header lạ hoặc thiếu là 400/404 rõ ràng, không rơi về pool mặc định.
- P3: truy vấn kế hoạch (`PlanList`, aggregate) không còn tham số `tenant_id`; bộ `virtualtest.Run` vẫn xanh với `Scope` không còn tenant.

**Trạng thái thực hiện (2026-11-30):**

- **P1-A xong** (metap#113, waap#101): index và unique không còn `tenant_id`, `uniqueScope` bị bỏ. waap có migration `0004`, chưa chạy `migrate up` trên DB nào.
- **P1-B** (metap#114, đã merge): `tenancy.NewSingleDatabaseRouter`, bật bằng `app.Options.SingleDatabase` hoặc `TENANCY_MODE=single`.
  Khác thiết kế §3.1: không thêm interface `Connector`, vì `Router` với registry của nó đã là điểm nối đó.
- **Repo tenancy là `metap-org/tenant-manager`** (một service metap, một DB riêng). Bước đầu (tenant-manager#1): entity `tm.tenants`,
  `registry` (cắm vào `tenancy.NewRouter`; tenant lạ bị từ chối), `dsn` (DSN của DB tenant suy từ một template và id tenant, không lưu
  secret theo tenant), `provision` (tạo, migrate, xoá DB tenant), action `provision`.
  Khác thiết kế: tên DB suy ra từ id (`tenant_<32 hex>`), không có cột `dsnSecretRef`, nên không bản ghi nào trỏ tenant sang DB của tenant khác.
- **Gộp danh tính xong** (metap#115, #116, platform-ui#30; cả ba đã merge). Mỗi tài khoản (`metadata.users`) tự giữ mật khẩu, bộ đếm khoá,
  mốc thu hồi phiên, MFA và phiên; `metadata.identities` và `users.identity_id` bị xoá. Quyết định kéo theo:
  - Cùng một email ở hai tenant là **hai tài khoản độc lập** (mật khẩu, MFA, phiên riêng). Migration `0062` chép thông tin đăng nhập từ identity sang từng membership
    có sẵn (khoá phiên đang mở vẫn dùng được; link đặt lại mật khẩu chưa dùng và thử thách MFA đang chờ bị xoá, người dùng xin lại); `0063` xoá bảng và đổi cột `identity_id` thành `user_id`. Cả hai có `.down.sql`.
  - Bỏ `POST /auth/switch-tenant`, `GET /me/tenants`, câu trả lời `selectTenant` của `/auth/login`, trường `sharedIdentity` và các guard "người ở nhiều tenant" khi đặt lại mật khẩu hoặc MFA.
  - `identity.Authenticate` nhận tenant: có tenant thì chỉ thử tài khoản của tenant đó; không có thì thử các tài khoản của địa chỉ đó (dùng gần nhất trước), tài khoản nào khớp mật khẩu thì vào.
    Tên Go đã đổi sau đó (metap#120): `identity.Identity` → `Account`, `IdentityID` → `AccountID`, `FindIdentityByID/ByEmail` → `FindAccountByID/ByEmail`, `IdentityTenants` → `AccountTenants`, `IdentityOf` → `AccountOf`. Package vẫn là `identity`; cột DB `identity_id` trong migration cũ giữ nguyên (migration đã áp dụng không sửa).
  - Chưa chạy trên DB thật nào; backup trước khi `migrate up`. Bản down của `0063` chỉ dựng lại identities từ tài khoản mới nhất của mỗi địa chỉ.
  - `platform-ui` bỏ bộ chọn tenant và bước chọn tenant lúc đăng nhập; thanh trên không còn hiện tên tenant (cần thêm tên tenant vào `/auth/me` nếu muốn).
- **Xong (2026-11-30), phần còn lại của bước 4:**
  - waap chạy `SingleDatabase` dưới một tenant id hằng số (`model.SingleTenantID`); khách hàng là `waf.accounts`, billing xây lại trên account, vận hành viên là role `admin` toàn hệ thống, giới hạn gói bật bằng `PLANS_ENFORCED=true`; migration gộp lại thành một `0001_init`; "tenant-wide" đổi thành "global"/"system-wide"; nhãn i18n portal; ẩn mục Platform Tenants (waap#102-#105).
  - tenant-manager: signup tạo workspace (DB riêng, admin đầu tiên), resolve tenant theo `X-Tenant-ID` hoặc Host, `platform/` (support session, owner recovery) chạy trong DB của tenant (tenant-manager#2, #3). metap thêm `workspace.CreateFirstAdmin`, `tenancy.NewRouterForRegistry`, header `X-Tenant-ID` ở `/auth/login` (metap#117).
  - Gỡ khỏi metap: signup (`/auth/signup*`, khoá config, captcha; metap#118), `/platform/tenants*`, `/platform/support-sessions`, `/platform/owner-recovery*` cùng `internal/admin/tenants`, `support.Start` và nửa platform của `owner` (metap#119). Giữ lại vì tenant-manager import: `identity.CreateSignup/...`, bảng `metadata.signups`, `mail.SendSignupVerification`, `pkg/auth/captcha`, `workspace.CreateFirstAdmin`. Giữ phía tenant: `/admin/support-grants*`, `/admin/owner*`, `/platform/config*`.
  - platform-ui: gỡ trang signup, `PlatformTenantsPage`, `platformApi`, hook impersonation chết (platform-ui#30-#32).
- **P3 xong (metap#121, waap#106, tenant-manager#4):** migration `0064` bỏ `tenant_id` khỏi các bảng platform trong `metadata` (trừ `low_code_*`, `lowcode_*`, `reconciler_entity_*`, `control.*`), mọi khoá/index không còn nhắc tenant, mỗi DB một chuỗi audit (tính lại hash theo thời gian). Cột `tenant_id` của bảng entity cũng bỏ (reconciler, CRUD, planner, backfill). Tenant chỉ còn là **khóa định tuyến**: hàng DB không nói được tenant nào, nên đăng nhập, MFA, lời mời, SSO, OAuth2, API key đọc tenant từ request (`tenantctx`: header `X-Tenant-ID`, rồi `DefaultTenant`/`DEFAULT_TENANT_ID`); `cron-scheduler` nhận `DEFAULT_TENANT_ID`. Xoá nhân bản schema theo tenant. waap và tenant-manager sinh lại migration; `0064` lỗi nếu DB còn nhiều tenant (phải tách trước), cần backup.
- **P4, phần Scope xong (metap#122, waap#107):** `scope.All()` thay `ForTenant`, `Plan` không có cột tenant, `ScopeFromPlan`/`Memory.Add` bỏ đối số tenant, ClickHouse `security_events` bỏ `tenant_id`; token đọc của a-api vẫn mang claim `tenantId` (hằng số của triển khai).
- **Xác minh chạy thật (2026-12-01):** waap `management-service` chạy trên DB trống (`migrate up` 0..64 + `0001_init`, `waf-bootstrap`, đăng nhập bằng tenant mặc định, `/me`, `/api/waf.zones`, `/admin/users`, `/admin/roles`, tạo `waf.accounts` rồi `POST /admin/audit/verify` = `ok`, một chuỗi audit cho cả DB); tenant-manager `migrate up` + test integration xanh.
- **Xác minh chạy thật, nối tenant-manager (2026-12-01):** `POST /signup/request` rồi `/signup/verify` (SMTP giả nhận thư) tạo tenant, DB `tenant_<id>` riêng, chủ workspace có role `admin` và không còn cột `tenant_id`; `GET /tenant/resolve` trả đúng tenant. Chưa chạy: một dịch vụ sản phẩm thật định tuyến qua registry của tenant-manager (waap một DB nên không dùng); phần này chỉ có test tích hợp của tenant-manager (`TestEachTenantIsServedFromItsOwnDatabase`).
- **Migration sinh ra không lặp lệnh (2026-12-01):** `Diff` coi 9 cột khung là đã có khi bảng mới (CREATE TABLE đã chứa), nên `0001_init` của waap 936 -> 630 dòng, 301 -> 126 `ALTER`; DB dev của waap và tenant-manager phải drop rồi `migrate up` lại. Mỗi cột còn lại vẫn một `ALTER` riêng (chưa gộp vào `CREATE TABLE`).
- **Tách DB nhiều tenant (2026-12-01):** `dev-tools list-tenants` / `keep-tenant`, hướng dẫn `docs/guides/03-tach-db-nhieu-tenant.md`.
- **Bỏ schema `metadata`/`control`, bảng nền tảng là `meta_<tên>` (2026-12-01, migration 0065):** mọi bảng nền tảng thành `public.meta_<tên>`, tên không kèm schema trong code (tìm qua `search_path`), hàm `meta_audit_entry_hash`/`meta_ensure_audit_partitions`, sổ migration sản phẩm `metap_product_migrations`. Lý do: một DB giữ được cả "mỗi tenant một DB" lẫn "mỗi tenant một schema" (mỗi schema có bộ `meta_*` riêng); MySQL không có schema lồng trong DB nên bỏ schema cũng là điều kiện cần cho nó (nhưng MySQL cần lớp dialect riêng, chưa làm: `jsonb`, partial index, `RETURNING`, `ON CONFLICT`...). Đã kiểm chứng đường nâng cấp trên DB waap thật (sổ migration sản phẩm giữ nguyên, không áp lại, schema cũ bị bỏ).
- **Mỗi tenant một schema (2026-12-01):** `tenancy.ProvisionSchema` dựng bảng nền tảng của tenant từ `migrations/baseline/baseline.sql` (sinh bằng `dev-tools gen-baseline`, `pg_dump`), một transaction, chạy lại an toàn; test `TestTheBaselineHoldsWhatTheMigrationsBuild` so cột/chỉ mục/ràng buộc/hàm với DB đã migrate và fail khi baseline lỗi thời; test cách ly: hai schema không thấy hàng của nhau qua `Begin` lẫn `PoolFor`, connection trong pool không mang schema sang người gọi sau. **Chưa làm:** bảng entity của sản phẩm trong schema tenant (`table_name` hiện là `"waf"."waf_zones"`, một schema cố định nên các tenant sẽ dùng chung; `reconciler.Compile`/`Generate` cần tên không kèm schema trước), vòng migrate cho từng schema, và tenant-manager chọn strategy (pooled = schema, dedicated = database).
- **Tên bảng không kèm schema (2026-12-01):** `table_name` được phép không có schema (`waf_zones`), nghĩa là bảng nằm trong `current_schema()`; migration sinh ra khi đó không có `CREATE SCHEMA`. waap đã chuyển hết bảng nghiệp vụ sang dạng này (`public.waf_*`, bỏ schema `waf`, sinh lại `0001_init`). Test: hai schema có hai bộ bảng riêng, khoá ngoại ở trong cùng schema. Gỡ một phần mục "chưa làm" ở trên; **còn lại:** field `searchable` cần opclass của pg_trgm trên `search_path` mà `Router` chỉ đặt schema của tenant, vòng migrate cho từng schema, và tenant-manager chọn strategy.
- **Còn lại của P4, quyết định:** (1) `tenancy.Router`/`RequestContext.TenantID`/claim token **giữ** như khóa định tuyến (thiết kế §3.3: tenant chỉ là khóa chọn DB, không lưu trong hàng); bỏ hẳn cần đổi điểm nối header → pool, chạm ~1100 chỗ, chỉ làm khi có `Connector` thật. (2) Hợp đồng rule-set control→edge (`tenantId`, khóa Redis, golden `contracts/ruleset/`) và claim `tenantId` của a-api **giữ**: đổi là đổi hợp đồng giữa ba mô-đun deploy riêng, không đem lại gì khi waap một tenant. (3) Chưa làm, có chủ ý: `PLATFORM_TENANT_ID` + `/platform/config*`, tier `tenant_configs`, bảng `low_code_*`/`lowcode_*`/`reconciler_entity_*`/`control.*` (còn `tenant_id`; low-code không dùng), bảng `attachments`/quarantine dedicated cũ còn `tenant_id NOT NULL` cần migration riêng ở nơi nào đang dùng.
- **Việc còn lại, không bắt buộc:** chưa chạy `migrate up` (metap 0062-0063, waap `0001_init` mới) trên DB thật nào, cần backup trước và dựng lại DB dev của waap; `/auth/me` chưa trả tên tenant nên thanh trên không hiện.

## 8. Phạm vi đo được (2026-11-30)

Grep thô, đủ để ước lượng, chưa phải danh sách từng hàm.

**metap:** khoảng 250 file Go không phải test nhắc tới tenant (`internal/admin` 70, `internal/httpapi` 24, `pkg/permission` 16, `pkg/crud` 16,
`pkg/auth/identity` 12, `pkg/reconciler` 11, `internal/signin` 10) và 159 file test; `.TenantID` 120 chỗ, `ScopedTenant(...)` 52, `scope.ForTenant`/`.Tenant()` 18;
khoảng 120 chỗ mở transaction theo tenant (`Router`/`Begin`/`PoolFor`/`TxBeginner`, nhiều nhất `httpapi` 36, `crud` 18, `policypg` 10, `app` 8, `authctx` 8);
40/62 migration có `tenant_id`, khoảng 38 bảng.

| Bước | Phạm vi | Mức |
|---|---|---|
| P1-A index | `pkg/reconciler` (11 file), `pkg/metadata` (`uniqueScope`, 5 file), 2 entity waap, test; một migration xây lại index cho waap | nhỏ |
| P1-B `Connector` | `pkg/app`, `pkg/web`, `internal/authctx` (tenant lấy từ claim), `policypg`; giữ chữ ký nên ~120 chỗ gọi chủ yếu không đổi | vừa |
| P2 gỡ danh tính dùng chung | gộp `identities` và membership `users` (migration 0040) trong mỗi DB; `pkg/auth/identity` (`mfa.go` 19 chỗ), `internal/signin`, `internal/admin/users`/`account`/`mfa`/`sessions`; bỏ `switch-tenant`, `/me/tenants` | **lớn nhất**: migration dữ liệu và nhiều luồng bảo mật |
| P2 sang repo tenancy | `pkg/tenancy` (9 file), `internal/admin/tenants`/`support`/`owner`, signup, platform admin, hostname, fan-out migrate; bảng `control.tenants`, `tenant_hostnames`, `support_*`, `owner_recoveries`, `deletion_cancel_tokens`, `tenant_credentials` | lớn, chủ yếu di chuyển |
| P3 gỡ tenant khỏi lõi | 120 chỗ `.TenantID`, 52 `ScopedTenant`, `Scope`, audit chain, ~38 bảng bỏ cột, kế hoạch truy vấn | lớn, cơ học |

**waap:** khoảng 60 file Go (`zones` 27, `billing` 5, `alerting` 4, control-plane ~9, `a-api` 6, `analytics` 2, bootstrap 2), 23 file test, frontend `m-web`
(~8 file) và cấu hình `m-deploy`. waap đã có entity `waf.accounts` và scope `account`.

**Đã kiểm sau đó (2026-12-05): `metap-lowcode`** (module `go/`, 3,3k dòng không tính test) không còn build với metap hiện tại: nó import `pkg/httpserver`, `pkg/control`, `pkg/infra`, `pkg/peripherals`, `pkg/runtime` (đã xoá hoặc đổi tên), dùng `chi`, và dựng quanh tenant (`/platform/tenants`, impersonation, rollout wave nhiều tenant), phần mà roadmap này giao cho tenant-manager. **Chưa kiểm:** các chỗ đọc `tenant_id` bằng SQL thô trong `pgstore.go`.

## 9. Phương án đã loại

- **Giữ tenancy trong lõi, chỉ thêm tuỳ chọn DB riêng:** đúng với `DedicatedDb` hiện có, nhưng giữ nguyên chi phí ở khắp nơi (index, unique, truy vấn) cho
  sản phẩm không cần tenant, trái với ý "metap là base".
- **Row-level security của Postgres thay cho `tenant_id` tường minh:** vẫn là một DB chung, vẫn cần tenant ở khoá, và chủ dự án đã nói rõ muốn DB riêng.
- **Schema riêng cho mỗi tenant:** đã có, chưa từng chạy thật, không cô lập bằng DB riêng.
- **Dọn bảng của tầng khác (2026-12-03/04, metap#128, #129, tenant-manager#7):** 0066 bỏ `meta_low_code_*`, `meta_lowcode_impersonation_sessions`, `meta_reconciler_entity_deployments` (thuộc `../metap-lowcode`, không dùng; có `.down.sql`, baseline sinh lại). 0067 bỏ `meta_signups`: signup chờ xác nhận nằm trong `tm.tm_signups` của tenant-manager (migration 0002 viết tay; signup đang chờ lúc áp 0067 mất, hạn 24 giờ). Các hàm `identity.CreateSignup/ConsumeSignup/RestoreSignup/PurgeSignups` đã xoá. Đã kiểm: test integration metap (trừ RabbitMQ/Redis/Vault, cần dịch vụ ngoài) và waap xanh trên master; chạy waap bằng compose chưa làm được (môi trường không có Docker daemon).
- **metap không còn registry tenant (2026-12-04, migration 0068, hướng A):** bỏ `meta_tenants`/`meta_tenant_hostnames`, `PostgresTenantRegistry`, `ProvisionDedicatedDbTenant`, `SetTenantHostname`, quét purge tenant của cron-scheduler, `dev-tools provision-tenant`/`set-tenant-hostname`. Thay bằng hai điểm cắm của sản phẩm: `app.Options.Registry` (`tenancy.TenantRegistry`, thêm `TenantLister` nếu muốn drain audit/bootstrap duyệt mọi tenant; không có thì mọi tenant id về một DB) và `app.Options.Lifecycle` (`tenancy.WorkspaceLifecycle`: `RequestDeletion`, `CancelDeletion`, `Name`, `TenantForHostname`; nil = `NoLifecycle`: xoá workspace trả 501 `not_supported`, `/public/config` trả mặc định). Test dùng `tenancy.MemoryRegistry`/`MemoryLifecycle`. **tenant-manager đã cài `WorkspaceLifecycle` (2026-12-04, tenant-manager#8):** gói `lifecycle` (`Service`, `Handler` ở `/lifecycle/*` xác thực bằng `LIFECYCLE_SECRET` dùng chung giữa các backend của người vận hành, `Client` để cắm vào `app.Options.Lifecycle`), hai trường hệ thống `deletionRequestedAt`/`deletionEffectiveAt` trên `tm.tenants` (migration 0003) và vòng quét `TENANT_PURGE_INTERVAL_SECONDS` đánh dấu `deleted` tenant quá hạn (không drop DB: `provision.Drop` là bước riêng). Chưa có test khởi động binary đầy đủ cho mount `/lifecycle`.
- **Không còn tầng config toàn hệ thống trong DB (2026-12-04, migration 0069):** bỏ `meta_platform_configs` và `/platform/config*` (list/set/reset). Một DB chỉ một tenant nên tầng "platform" lưu trong DB chỉ là tầng tenant thứ hai. Giá trị chung cho mọi tenant là của người vận hành, đọc từ môi trường lúc khởi động (`config.SnapshotFromEnv`, `KeyDef.Env`): `RATE_LIMIT_PER_MS`, `RATE_LIMIT_BURST`, `AUTH_RATE_LIMIT_PER_MS`, `AUTH_RATE_LIMIT_BURST`, `AUTH_SESSION_ABSOLUTE_MAX_SECONDS`; giá trị sai làm dừng khởi động và nêu tên biến. Các khoá này là `LevelOperator` (admin tenant ghi vào `/admin/config/{key}` nhận 403 `config_key_not_writable`); khoá tenant có mặc định là giá trị khai báo, override của tenant nằm ở `meta_tenant_configs` (giữ tên). Mất: sửa nóng qua API (các khoá này vốn chỉ đọc một lần lúc dựng router, nên thực tế đã cần khởi động lại); mặc định toàn hệ thống cho khoá tenant do platform admin đặt (nếu cần, đó là việc của tenant-manager). `access.PlatformAdmin` không còn thao tác typed nào dùng. `platform-ui`'s `generated-types.ts` còn kiểu của ba route cũ cho tới lần `pnpm generate:types` kế tiếp.
- **Bỏ `PlatformTenantID` và cổng platform-admin (2026-12-04):** gỡ `access.PlatformAdmin`, `AccessGroups().PlatformAdmin`, `web.PlatformAdmin`/`RequirePlatformAdmin`, `kernel.Deps.PlatformAdmin`, `tenancy.PlatformTenantID` và `dev-tools bootstrap-platform-admin`: từ khi `/platform/*` rời metap không còn route hay dịch vụ nào dùng cổng này (đã kiểm waap và tenant-manager). `platform_admin` chỉ còn là tên role mà dịch vụ tenancy tự kiểm trên action của nó (tenant-manager dùng `Roles: [platform_admin]`); `access.RolePlatformAdmin` giữ lại để nhóm IdP không bao giờ ánh xạ được vào role này, và `rolestore` vẫn tạo role built-in đó ở tenant nil cho tenant-manager. Test `TestThePlatformRoleDoesNotOpenTheTenantAdminGate` chốt rằng role này không mở route admin của tenant, ở tenant nil hay tenant khác. Mất: cách tạo platform admin đầu tiên bằng CLI của metap; với tenant-manager dùng `bootstrap` của nó (role + tài khoản qua `BOOTSTRAP_FILE`).

## 10. Các repo anh em còn lại (2026-12-05)

Quyết định của chủ dự án khi dọn dẹp sau P4:

- **`metap-lowcode`: lưu trữ, chưa port.** Không đụng code. Port lại (nếu có) nên chỉ lấy phần định nghĩa entity qua API (draft/publish, import/export, audit,
  impact, migrator) viết trên `pkg/web`/`pkg/action`/`pkg/metadata` hiện tại; tenants, impersonation và rollout wave thuộc tenant-manager.
- **`metap-demo-crm`: bỏ.** Không phát triển, không dùng làm ví dụ.
- **`metap-demo-jira`: để sau.** Chưa quyết port sang Go; phiên làm việc này không có quyền truy cập repo đó (`add_repo` báo no access), nên chưa khảo sát được
  khối lượng. Cần cấp quyền repo hoặc mở phiên có sẵn repo trước khi ước lượng.

