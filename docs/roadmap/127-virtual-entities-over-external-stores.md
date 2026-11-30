# 127. Entity ảo trên kho dữ liệu ngoài metap: `Repository` (ADR, P0 thiết kế)

Chủ dự án nêu (2026-11-30), sau khi xem cách `waf.security_events` đọc từ ClickHouse: tích hợp một dịch vụ khác (Mongo, ClickHouse) không
nên phải viết tay request, response, phân quyền. Entity ảo, như một DTO, lo phần đó; phần viết tay chỉ là **repository** nói chuyện với kho.
Với dữ liệu ngoài metap, **guard role nhẹ ở router là đủ**, không cần ABAC như metap.

**Trạng thái (2026-11-30): thiết kế (P0), chưa có mã.** Xây trên roadmap 121 (`scope.Scope`, `ScopeFor`) và roadmap 125 (bộ lọc lạ là 400).
Chủ dự án đã chốt (§8): entity nạp từ code, quyền vẫn lưu DB như mọi entity, **không thêm trường metadata ở v1**; phân quyền mặc định là
ma trận RBAC; entity ghi được theo **chế độ A** (§6). §8 đã chốt hết, không còn mục nào chặn P1a.

## 1. Vấn đề (đo từ mã)

- `app.Options.ExternalEntities` đã cho khai báo một entity mà bản ghi sống ngoài Postgres. Nó nhận `{Definition, Backend}`, và
  `crud.RouteBackends` (`pkg/app/app.go`) chỉ **chuyển tiếp** từng call tới backend đó. Không có kiểm quyền, kiểm đầu vào hay map
  record nào chen vào giữa: backend phải tự làm tất cả.
- Giao diện mà backend phải cài là `crud.RecordBackend` (8 method), nhận đầu vào **thô**: `query.ListInput` với `Filters [][2]string`,
  `JQL *string`, `Sort *string`, `Cursor`, `Offset`, `Search`.
- Việc kiểm "filter nào được lọc, sort nào được sắp xếp" nằm trong `query.PlanList`, và nó **sinh luôn SQL** (`PlannedListQuery`,
  `ParamBuilder`, `ParseAndCompileJQL` trả `whereSQL`). JQL có AST (`jqlExpr`) nhưng biên dịch thẳng ra SQL. Nên không có chỗ nào
  để một kho khác dùng lại phần "đã kiểm tra".
- Hệ quả đo được ở `m-management/analytics` (waap): `Backend` tự từ chối JQL ("jql is not supported"), chuyển filter thô sang `a-api`
  (bị kiểm lần hai ở đó), tự map từng field (`ToRecord`), tự từ chối ghi (`readOnly`), và tự quyết định "xem được mọi zone hay chỉ vài zone"
  (`ReadTokens.ForCaller`). Khai báo field lặp ở `analytics.Event`, `SecurityEventEntity`, `model/fields.go`, và phía `a-api`
  (struct `Event`, bảng `columns`, cột ClickHouse): thêm một field là khoảng 8 đến 10 chỗ sửa trên hai module.
- Quyền hôm nay có hai đường tách rời: entity (`CanReadEntity`, ma trận RBAC) và resource (`ScopeFor`, `CheckResource`, roadmap 115 M6/121). Waap
  dùng **resource** `waf.security_events:read` để giới hạn theo zone, không dùng scope khai báo trên entity (`PlanAccess`).
- Entity là **khai báo trong mã**, nạp vào registry lúc boot (`/metadata/entities` trả từ registry, không lưu DB). Quyền thì **lưu DB** như
  thường: policy RBAC khoá theo tên entity, và theo **từng tenant** (mọi hàm của `PolicyStore` nhận `tenantID`). Hôm nay `EntityDefinition` không có
  trường nào đánh dấu entity là ngoài hay chỉ-đọc: entity ngoài tránh kiểm schema lúc boot nhờ thứ tự đăng ký (`requireSchema` chạy trước khi
  đăng ký `ExternalEntities`), và vẫn phải khai báo `TableName` danh nghĩa dù không có bảng.

## 2. Quyết định

1. **Entity ảo = `EntityDefinition` + `Repository`, khai báo một lần.** `EntityDefinition` vẫn là nguồn của metadata, OpenAPI, danh sách filter,
   list view, scope; `Repository` là phần duy nhất viết tay cho một kho. Đăng ký qua `app.Options.ExternalEntities`, nên entity ảo
   đi chung đường REST, portal và OpenAPI với entity thường.
2. **Một adapter chung cài `crud.RecordBackend` trên `Repository`.** Adapter làm: kiểm đầu vào theo `EntityDefinition`, dựng `Scope`,
   quyền cấp entity, map `Record` sang `crud.RecordDto`, ánh xạ lỗi sang `*crud.ServiceError`, từ chối ghi khi kho chỉ-đọc.
3. **Repository chỉ nhận truy vấn đã kiểm tra.** Nó không bao giờ thấy `ListInput` thô, nên không phải tự kiểm lại filter hay sort.
4. **Bảo mật gọn, theo quy tắc của chủ dự án:**
   - *Ai được gọi:* RBAC ở router (§4). Không ABAC.
   - *Tenant:* `Query.Scope` là trường **bắt buộc** (roadmap 121). Repository từ chối `Scope` không hợp lệ.
   - *Scope zone/account:* chỉ khi cần (entity khai báo `Scopes`, hoặc chọn đường resource). Không khai báo thì không có gì phải làm.
5. **Mặc định chỉ-đọc; ghi được khi repository cài `Writer`.** Việc ghi theo **chế độ A** (§6): ghi kho trước, audit và event vào outbox sau.
   Đọc làm trước (P1a, P1b), ghi làm sau (P1c).
6. **Không đụng planner trong P1.** Đường Postgres giữ nguyên. AST truy vấn trung lập để sau (P4), khi một kho thứ hai thật sự cần.
7. **Không thêm trường nào vào `EntityDefinition` ở v1.** Entity ảo là một `EntityDefinition` thường; quyền ở DB như mọi entity. Ba chế độ `Access` (§4)
   chỉ chọn hàng nào trong DB để hỏi. Một khối `Source` đánh dấu entity là ngoài để sau (§7).
8. **`virtual.Entity` tự kiểm khai báo lúc dựng** (không cần sửa compiler): từ chối `Workflow`, `UniqueConstraints` và `Audit` trong
   `EntityDefinition` (cần transaction của Postgres), và field `Reference` có khoá ngoại (kho ngoài không có khoá ngoại; dùng `RefersTo`,
   một cột thường). P1a xác nhận từng quy tắc này trên `waf.security_events`. Nó cũng điền `TableName` danh nghĩa khi để trống (§8).

## 3. Hình dạng API (đề xuất, đủ để viết mã P1)

```go
package virtual // pkg/virtual

// Đăng ký: thay cho việc viết một RecordBackend.
func Entity(def metadata.EntityDefinition, repo func(*web.State) (Repository, error), opts ...Option) app.ExternalEntity

// Repository là phần viết tay cho một kho.
type Repository interface {
	Capabilities() Capabilities
	Find(ctx context.Context, q Query) (Page, error)
	FindOne(ctx context.Context, s scope.Scope, id uuid.UUID) (Record, error) // ErrNotFound khi không có
	Aggregate(ctx context.Context, q AggQuery) ([]json.RawMessage, error)     // chỉ gọi khi Capabilities.Aggregate
}

// Writer là tuỳ chọn (P1c). Repository không cài nó thì entity là chỉ-đọc (405 `read_only`).
// Mọi hàm nhận Scope và PHẢI ràng buộc theo nó, kể cả Update và Delete: một tenant hay scope khác không được sửa hay xoá bản ghi này.
type Writer interface {
	Insert(ctx context.Context, s scope.Scope, rec Record) (Record, error) // adapter đã đặt ID, Version = 1 và các field của scope
	Update(ctx context.Context, s scope.Scope, id uuid.UUID, expectedVersion int32, patch crud.JsonObject) (Record, error)
	Delete(ctx context.Context, s scope.Scope, id uuid.UUID, expectedVersion int32) (Record, error)
}

type Capabilities struct {
	Search, Aggregate, Total, Offset, Cursor bool
	// JQL luôn false ở v1: xem §7.
}

// Query là một truy vấn đã kiểm tra. Repository chỉ dịch nó sang ngôn ngữ của kho.
type Query struct {
	Scope     scope.Scope // bắt buộc; adapter từ chối Scope không hợp lệ trước khi gọi repository
	Filters   []Filter    // chỉ field nằm trong Filters của list view (lạ là 400, roadmap 125); so sánh bằng
	Sort      *Sort       // chỉ field sắp xếp được; mặc định lấy DefaultSort của list view
	Limit     int         // đã chặn trần theo MaxLimit của list view
	Cursor    string      // mờ đục, repository tự sinh và tự đọc
	Offset    int64       // đã chặn theo query.MaxListOffset
	Search    string      // chỉ khi Capabilities.Search
	WithTotal bool        // chỉ khi Capabilities.Total
}
type Filter struct{ Field, Value string }
type Sort struct{ Field string; Desc bool }

type AggQuery struct {
	Scope   scope.Scope
	Input   query.AggregateInput // đã parse bởi AggregateSpec.IntoInput; filter đã kiểm theo list view
}

type Record struct {
	ID                   uuid.UUID
	Data                 crud.JsonObject
	Version              int32 // khoá lạc quan; repository chỉ-đọc không phải điền (adapter dùng 1)
	CreatedAt, UpdatedAt time.Time
}
type Page struct {
	Records    []Record
	NextCursor *string
	Total      *int64
}

var (
	ErrNotFound        = errors.New("virtual: record not found")   // adapter trả 404 `record_not_found`
	ErrVersionConflict = errors.New("virtual: version conflict")   // adapter trả 409 `version_conflict`
)
```

Tuỳ chọn đăng ký:

```go
virtual.AccessByEntity()                             // mặc định: ma trận RBAC của entity (crud.Gated)
virtual.AccessByRoles("security_analyst", "viewer")  // danh sách role cố định trong mã, cho entity nội bộ
virtual.AccessByResource("waf.security_events", "read") // quyền và scope theo resource (đường waap đang dùng)
```

Ví dụ dành cho waap (P2):

```go
ExternalEntities: []app.ExternalEntity{
	virtual.Entity(analytics.SecurityEventEntity(),
		func(st *web.State) (virtual.Repository, error) { return analytics.NewRepository(client, st.TokenSigner), nil },
		virtual.AccessByResource(analytics.EventsResource, "read")),
}
```

## 4. Phân quyền

Một adapter, ba chế độ truy cập. Cả ba chạy **trước** khi gọi repository, và repository không có cách bỏ qua chúng.

| Chế độ | Quyết định ai được xem | Scope trả về |
|---|---|---|
| `AccessByEntity` (mặc định) | `crud.Gated`: ma trận RBAC của entity (đọc, tạo, sửa, xoá). Admin chỉnh được trong role editor | `ForTenant`; nếu entity khai báo `Scopes` thì xem thêm dưới |
| `AccessByRoles(...)` | role người gọi nằm trong danh sách khai báo | `ForTenant` |
| `AccessByResource(name, action)` | `PermissionService.ScopeFor` (đã có, roadmap 121) | do `ScopeFor` trả: cả tenant, hoặc chỉ các zone mà `ScopedRole` được cấp, hoặc từ chối |

**Entity khai báo `Scopes` (chế độ `AccessByEntity`).** Adapter biến `PlanAccess` thành `scope.Scope`: `Wide` thì không giới hạn; ngược lại
hợp các scope của những nhóm role được phép, theo từng loại scope. `scope.Scope` là **AND giữa các chiều, hợp trong một chiều**, nên nó không
biểu diễn được "zone Z **hoặc** account A". Khi các nhóm role được phép trải trên hơn một loại scope, adapter **từ chối (403, đóng)** và ghi
log, không đoán. Đây là giới hạn đã biết của v1.

**Thứ tự triển khai.** `AccessByResource` làm trước vì nó dùng lại `ScopeFor` đã được test và đã chạy ở waap, không viết thêm mã phân quyền
mới. `AccessByEntity` có phần biến `PlanAccess` thành `Scope` là mã mới, cần test riêng (P1b).

**Ghi trong scope.** Với entity khai báo `Scopes` và người gọi bị giới hạn, adapter kiểm giá trị trường scope của bản ghi bằng `Scope.Allows`
khi tạo và khi sửa (không cho tạo, hay chuyển một bản ghi sang zone nằm ngoài scope của họ). Repository vẫn phải ràng buộc theo scope ở `Update` và
`Delete`; bộ test chung kiểm cả hai (§9).

**Không hỗ trợ (cố ý), ghi rõ để không ai tưởng là có:**

- Policy cấp **record** và cấp **field** (điều kiện theo giá trị bản ghi). Với Postgres chúng được dịch sang SQL (`condition_to_sql.go`); với
  Mongo hay ClickHouse không dịch được tổng quát, và lọc sau khi lấy dữ liệu thì sai phân trang và rò qua kích thước trang.
- Hệ quả: admin vẫn lưu được policy record hoặc field cho một entity ảo (policy ở DB như mọi entity) và có thể tưởng nó có hiệu lực. v1 xử lý bằng
  (a) tài liệu này, và (b) một cảnh báo log **lúc chạy**, một lần cho mỗi cặp (tenant, entity), khi adapter thấy policy record hoặc field trong
  snapshot của tenant mà nó đã tải để kiểm quyền entity. **Không cảnh báo lúc boot:** policy là theo tenant (mọi hàm của `PolicyStore` nhận
  `tenantID`) và boot không có danh sách tenant. Adapter có lấy được snapshot hay không **chưa kiểm**: P1a xác nhận, nếu không được thì chỉ giữ (a).
  Từ chối policy như vậy **lúc ghi policy** là cách đúng nhưng cần marker trong metadata (§7).

## 5. Kiểm tra đầu vào (đã làm bởi adapter, không phải repository)

- Filter không nằm trong `Filters` của list view đang dùng: 400 `validation_failed` nêu tên field (cùng lỗi với `UnknownFilterError`, roadmap 125).
- `sort` không phải field sắp xếp được: bỏ qua như planner hiện nay (dùng `DefaultSort`), không báo lỗi, để giữ cùng hành vi với entity thường.
- `limit` vượt `MaxLimit` của list view (100 nếu list view không đặt): chặn trần, không báo lỗi, như `PlanList` hiện nay.
- `jql` có giá trị: 400 mã `unsupported_query` (mã mới, khai báo ở `pkg/kit/errcode` trước, theo roadmap 110). Cùng lỗi cho `search`, `withTotal`,
  `offset`, `cursor` khi `Capabilities` không có.
- `aggregate` khi `Capabilities.Aggregate` sai: 400 `unsupported_query`.
- Scope không hợp lệ: không bao giờ tới repository (roadmap 121).
- Khi ghi: `crud.ValidatePayload(entity, data)` (đã exported) kiểm kiểu, bắt buộc và enum trước khi tới repository; lỗi là 400 `validation_failed`
  kèm `fieldErrors`, như entity thường.
- `ErrVersionConflict` từ repository thành 409 `version_conflict`; `ErrNotFound` thành 404.

## 6. Ghi vào kho ngoài (chế độ A, đã chốt)

Giao dịch Postgres (record, outbox, audit) không bao trùm được Mongo hay ClickHouse, nên "ghi và audit atomic" là **không thể**. Chủ dự án chốt
**chế độ A** làm mặc định cho entity ghi được:

1. Adapter kiểm quyền và `ValidatePayload`, rồi gọi `Writer` để **ghi vào kho trước**.
2. Ghi xong, adapter ghi **audit entry và event** (`<entity>.record.created|updated|deleted`, để `on_record_event` của cron vẫn chạy) vào outbox trong
   **một transaction Postgres riêng**.
3. Nếu bước 2 hỏng: ghi log và đếm metric, **không** hoàn tác kho. Kho đã đổi; mất tối đa một audit hoặc event (cửa sổ sập giữa hai bước), không mất dữ liệu.

`events.Emit` từ chối topic vòng đời của nền tảng ("not a platform lifecycle topic"), nên cách adapter phát `<entity>.record.*` từ ngoài
`CrudService` **chưa kiểm**: P1c xác nhận (có thể cần một hàm nội bộ dùng chung với `CrudService`).

Hệ quả cần biết (khác "CRUD thường"):

- **Audit và event không atomic với bản ghi.** Giống audit CRUD ở giai đoạn đầu của metap (chủ dự án đã chấp nhận khi đó).
- **Unique do kho giữ.** `UniqueConstraints` không áp cho entity ảo, nên repository dịch lỗi trùng khoá thành `*crud.ServiceError` 409
  `unique_violation` kèm `FieldErrors`; bộ test chung kiểm điều này.
- **Không chặn xoá khi còn tham chiếu** (`record_referenced`): một entity Postgres tham chiếu bản ghi ảo không biết nó bị xoá; quan hệ chéo kho là
  cột thường (`RefersTo`), không có khoá ngoại.
- **Không có workflow (chuyển trạng thái)**: `virtual.Entity` từ chối khai báo có `Workflow` (§2.8).
- **Xoá là việc của repository** (xoá thật hay đánh dấu); adapter chỉ coi bản ghi đã mất.

**Chế độ B** (ghi ý định vào outbox trước rồi áp vào kho; ít nhất một lần, repository phải idempotent theo id của dòng outbox) cho "audit tồn tại
khi và chỉ khi việc ghi xảy ra", đổi lại là phức tạp và có độ trễ. **Chưa làm**; chỉ làm khi một entity ảo cần bằng chứng audit chặt hơn.

Đọc không audit mặc định; audit đọc (nếu cần) là tuỳ chọn riêng, để sau.

## 7. Chưa làm (có chủ đích)

- **AST truy vấn trung lập và JQL cho kho ngoài** (P4). Cần tách `PlanList` thành "kế hoạch đã kiểm tra" và "sinh SQL"; thay đổi lớn
  trong `pkg/query`, chưa có consumer cần. Đến lúc đó JQL trở thành một `Capability`, repository dịch AST.
- **`Repository[T]` có kiểu và map struct.** Bản ghi giữ là `crud.JsonObject` ở ranh giới. Có thể thêm helper `Typed[T]` sau nếu cần.
- **Repository thật cho Mongo** (P3): chỉ khi có một use case thật, đặt thành package riêng để binary không dùng Mongo thì không link driver
  (cùng nguyên tắc `secrets/backend`).
- **Chế độ B khi ghi** (§6), audit đọc, policy record/field (§4).
- **Khối `Source` trên `EntityDefinition`** (đánh dấu entity là ngoài hay chỉ-đọc, kèm capabilities khai báo ở metadata): để sau. Kích hoạt khi
  (a) portal cần ẩn nút tạo, sửa, xoá hay ô tìm kiếm cho entity ảo, hoặc (b) một sản phẩm nhiều service cần **từ chối policy record/field lúc ghi
  policy** (marker phải đi theo `/metadata/entities` qua gateway sang service cấp policy). Chi phí: JSON Schema của `EntitySummary` trong
  `pkg/metadata/openapi.go`, chạy lại `pnpm generate:types` ở `../platform-ui`, hash `Version`, và bỏ được `TableName` danh nghĩa.
- **Truy vấn riêng của kho** (ví dụ aggregation pipeline Mongo mà `AggregateSpec` không biểu diễn được): chưa có đường chính thức. Hướng mở:
  `Repository` có thêm method tuỳ chọn và adapter cung cấp scope của người gọi cho handler.
- **Lưu ý khi viết thao tác tuỳ chỉnh trên entity ảo:** viết bằng action (`action.Entity`, `action.Custom`) và đọc qua `a.Records`, nên quyền, tenant,
  scope tự áp. Với entity phân quyền theo resource, `Requires: "read"` kiểm quyền cấp **entity** mà một analyst chỉ có quyền resource có thể không
  qua; dùng `AnyMember` và để adapter làm cổng. **Chưa kiểm**: P1a hoặc P2 xác nhận.
- **`a-api` dùng `Repository`.** `a-api` chỉ được import `pkg/kit/*` (ADR-0009), nên giữ planner riêng. Ở phía `m-management`, repository của nó là
  một client HTTP mỏng; phần `ReadTokens` (ký token đọc ngắn hạn) chuyển vào repository đó, còn việc tính scope do adapter làm.

## 8. Đã chốt

**Đã chốt (chủ dự án, 2026-11-30):**

- Phân quyền mặc định là `AccessByEntity` (ma trận RBAC); `AccessByRoles` cho entity nội bộ; `AccessByResource` để giữ hành vi waap.
- Entity nạp từ code, quyền ở DB như thường; **không thêm trường metadata ở v1** (§2.7).
- Policy record/field cho entity ảo bị bỏ qua: tài liệu và cảnh báo lúc chạy (§4), không cảnh báo lúc boot.
- Entity ghi được theo **chế độ A** (§6).
- **Package là `pkg/virtual`.** Đặt trong `pkg/crud` sẽ tạo vòng import: `virtual.Entity` trả `app.ExternalEntity` mà `pkg/app` import `pkg/crud`.
- **Consumer đầu tiên là `waf.security_events`** (P2): giữ nguyên các test hiện có (`TestSecurityEventsComeFromAnalytics`,
  `TestSecurityEventsNeedTheReadPermission`, `TestTheReadTokenSaysWhichZonesTheCallerMaySee`) và đo số chỗ phải sửa khi thêm field.
- **Thứ tự:** `AccessByResource` trước (P1a), `AccessByEntity` (có phần mã mới biến `PlanAccess` thành `Scope`) sau (P1b).
- **`virtual.Entity` tự điền `TableName` danh nghĩa khi để trống:** `external.` cộng tên entity với `.` đổi thành `_`
  (ví dụ `external.waf_security_events`). Kết quả không khớp mẫu `^[a-z][a-z0-9_]*\.[a-z][a-z0-9_]*$` thì lỗi lúc dựng, yêu cầu khai báo
  tường minh. Đã kiểm: compiler chỉ kiểm hình dạng tên bảng, không kiểm trùng giữa các entity, và entity ngoài được đăng ký sau `requireSchema`
  nên không bị kiểm bảng.

**Không còn mục mở chặn P1a.** Các điều "chưa kiểm" (§4: adapter lấy snapshot policy; §6: phát event vòng đời từ ngoài `CrudService`; §7: `Requires` với
entity phân quyền theo resource) được xác nhận bên trong P1, không cần quyết định thêm.

## 9. Kế hoạch và kiểm chứng

| Bước | Nội dung | Điều kiện xong |
|---|---|---|
| P0 | Tài liệu này | chủ dự án duyệt tài liệu này (§8 đã chốt hết) |
| P1a | `pkg/virtual` (đọc): `Repository`, `Capabilities`, `Query`, adapter, `AccessByRoles`, `AccessByResource`, kiểm khai báo và điền `TableName` danh nghĩa (§2.8), cảnh báo policy record/field lúc chạy nếu lấy được snapshot (§4), repository in-memory tham chiếu, bộ test chung `virtualtest.Run` | test chung xanh trên repository in-memory |
| P1b | `AccessByEntity`: `Gated` và biến `PlanAccess` thành `Scope` (đóng khi nhiều loại scope) | test `PlanAccess`→`Scope` cho mọi tổ hợp |
| P1c | Entity ghi được: `Writer`, `Record.Version`, chế độ A (ghi kho, rồi audit và event vào outbox), repository in-memory ghi được | phần test ghi của bộ chung xanh |
| P2 | Chuyển `waf.security_events` sang `Repository` | test hiện có vẫn xanh; thêm field chỉ còn sửa ở entity, repository và `a-api` |
| P3 | Repository Mongo | khi có use case thật |
| P4 | AST trung lập và JQL | khi một kho thứ hai cần |

**Trạng thái (2026-11-30): P1a, P1b, P1c, P2 đã làm** (nhánh `claude/metap-docs-features-g1zjqn` của `metap` và `waap`, chưa merge). Khác với bản thiết kế:

- `AccessByResource` chỉ đọc. Một repository có `Writer` mà đi kèm access chỉ-đọc bị `Declare` từ chối.
- Thêm `AccessAny(...)`: dùng option đầu tiên cho người gọi vào. `waf.security_events` dùng `AccessAny(AccessByEntity(), AccessByResource(EventsResource, "read"))`,
  đúng hành vi cũ (grant entity thì mọi zone, không thì các zone được cấp resource).
- `AggQuery` mang cả `Spec` (dạng wire) lẫn `Input` đã parse, để kho chuyển tiếp yêu cầu nguyên dạng.
- `Record.Data` là `map[string]any` (adapter marshal), `Writer.Update` nhận `patch map[string]any`.
- Ghi: `Journal` (`PgJournal` dùng `crud.TxBeginner`) ghi audit entry và `<entity>.record.*` bằng `events.EmitRecord` trong một transaction riêng.
  Câu hỏi "phát event vòng đời từ ngoài `CrudService`" đã trả lời: `EmitRecord` là hàm công khai của `pkg/messaging/events`. Journal hỏng thì log lỗi, kho không hoàn tác.
- Chưa làm: cảnh báo lúc chạy khi tenant có policy record/field cho entity ảo (snapshot lấy được qua `LoadSnapshot` nhưng chưa nối), `Requires: "read"` với entity phân quyền theo resource.
- P2: `analytics.Backend` viết tay bị xoá; `analytics.NewBackend` dựng `virtual.Backend` trên `analytics.Repository`. Token đọc nay ký từ `Scope`
  (`ReadTokens.ForScope`, không còn user id trong token; `a-api` không dùng claim này). `ReadTokens.Grants` và `ForCaller` bỏ.
  Test cũ giữ nguyên ý, chỉ đổi cách dựng backend; hai ca "unwired"/"no tokens" không còn tồn tại.

Bộ test chung `virtualtest.Run(t, newRepo)` (chạy cho mọi `Repository`, in-memory trước, Mongo hay ClickHouse cắm vào sau) phải kiểm:

- **tenant không rò:** hai tenant, cùng id lọc, mỗi tenant chỉ thấy dữ liệu của mình ở `Find`, `FindOne`, `Aggregate`;
- **scope không rò:** hai zone, scope giới hạn một zone không thấy zone kia ở cả ba đường đọc; scope giới hạn mà tập giá trị rỗng thì không thấy gì;
- scope không hợp lệ (`Scope{}`) không bao giờ tới repository, và nếu tới thì repository từ chối;
- filter lạ là 400, sort ngoài danh sách dùng `DefaultSort`, `limit` bị chặn trần;
- phân trang bằng cursor ổn định: không lặp, không sót, qua nhiều trang;
- `Capabilities` sai thì 400 `unsupported_query`, không phải 500 hay bỏ qua im lặng;
- entity không có `Writer` thì mọi ghi là 405 `read_only`;
- `ErrNotFound` thành 404, và lỗi `*crud.ServiceError` từ repository giữ nguyên mã;
- quyền: entity ảo không có quyền trong DB thì 403; policy record trên entity ảo không làm đổi kết quả (ghi nhận hành vi "bị bỏ qua");
- `TableName` để trống được điền một tên hợp lệ; tên entity không dựng được tên hợp lệ thì lỗi lúc dựng, yêu cầu khai báo tường minh.

Phần ghi (P1c) kiểm thêm:

- `ValidatePayload` lỗi là 400 kèm `fieldErrors`; xung đột phiên bản là 409 `version_conflict`; trùng khoá là 409 `unique_violation` kèm `fieldErrors`;
- **sửa và xoá bị ràng buộc theo scope:** một tenant hay zone khác không sửa, không xoá được bản ghi của bạn; tạo hay chuyển bản ghi ra ngoài scope của
  người gọi bị từ chối;
- ghi xong thì có audit entry và event trong outbox; audit hỏng thì kho vẫn đổi và có log (chế độ A);
- khai báo có `Workflow`, `UniqueConstraints` hay `Audit` bị `virtual.Entity` từ chối lúc dựng.

## 10. Phương án đã loại

- **Giữ mỗi kho tự cài `RecordBackend` (hiện trạng):** loại. Mỗi backend phải tự kiểm filter, tự quyết scope, tự map. Một chỗ quên là một lỗ rò (đã có tiền lệ: roadmap 125).
- **Làm planner trung lập ngay (AST) rồi mới viết `Repository`:** hoãn (P4). Rủi ro cao nhất, đụng đường Postgres đã test kỹ, và chưa có consumer.
- **ABAC cấp record cho kho ngoài:** loại. Không dịch được tổng quát; lọc sau khi lấy dữ liệu làm sai phân trang. Chủ dự án chốt guard role nhẹ là đủ.
- **Lọc theo scope sau khi lấy dữ liệu (fetch rồi lọc):** loại. Rò qua phân trang và kích thước, tốn, và sai nếu repository quên.
- **Cảnh báo policy record/field lúc boot:** loại. Policy là theo tenant (`PolicyStore` mọi hàm nhận `tenantID`) và boot không có danh sách tenant.
- **Thêm khối `Source` vào `EntityDefinition` ngay ở v1:** hoãn (§7). Chưa cần, và đổi `EntitySummary` kéo theo schema OpenAPI, type của portal và hash.
- **Ghi vào kho trong cùng transaction Postgres với audit:** không thể, hai hệ lưu trữ khác nhau.
- **Chế độ B làm mặc định khi ghi:** hoãn. Phức tạp và có độ trễ; làm khi một entity cần bằng chứng audit chặt hơn.
- **`Scope` là câu `WHERE` dựng sẵn:** đã loại ở roadmap 121.
- **Nhận tenant trần thay vì `Scope`:** loại, cùng lý do roadmap 121 (không có đường đọc nào quên giới hạn).
