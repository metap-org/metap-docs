# 127. Entity ảo trên kho dữ liệu ngoài metap: `Repository` (ADR, P0 thiết kế)

Chủ dự án nêu (2026-11-30), sau khi xem cách `waf.security_events` đọc từ ClickHouse: tích hợp một dịch vụ khác (Mongo, ClickHouse) không
nên phải viết tay request, response, phân quyền. Entity ảo, như một DTO, lo phần đó; phần viết tay chỉ là **repository** nói chuyện với kho.
Với dữ liệu ngoài metap, **guard role nhẹ ở router là đủ**, không cần ABAC như metap.

**Trạng thái (2026-11-30): thiết kế (P0), chưa có mã.** Xây trên roadmap 121 (`scope.Scope`, `ScopeFor`) và roadmap 125 (bộ lọc lạ là 400).
Các mục "chờ chủ dự án" ở §8 cần được xác nhận trước P1.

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
5. **Mặc định chỉ-đọc.** Ghi vào kho ngoài là một quyết định riêng về nhất quán (§6), không làm trong P1.
6. **Không đụng planner trong P1.** Đường Postgres giữ nguyên. AST truy vấn trung lập để sau (P4), khi một kho thứ hai thật sự cần.

## 3. Hình dạng API (đề xuất, đủ để viết mã P1)

```go
package virtual // pkg/virtual (tên: chờ chủ dự án, §8)

// Đăng ký: thay cho việc viết một RecordBackend.
func Entity(def metadata.EntityDefinition, repo func(*web.State) (Repository, error), opts ...Option) app.ExternalEntity

// Repository là phần viết tay cho một kho.
type Repository interface {
	Capabilities() Capabilities
	Find(ctx context.Context, q Query) (Page, error)
	FindOne(ctx context.Context, s scope.Scope, id uuid.UUID) (Record, error) // ErrNotFound khi không có
	Aggregate(ctx context.Context, q AggQuery) ([]json.RawMessage, error)     // chỉ gọi khi Capabilities.Aggregate
}

// Writer là tuỳ chọn. Repository không cài nó thì entity là chỉ-đọc (405 `read_only`).
type Writer interface { /* Insert, Update, Delete: thiết kế ở §6, không làm ở P1 */ }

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
	CreatedAt, UpdatedAt time.Time
}
type Page struct {
	Records    []Record
	NextCursor *string
	Total      *int64
}

var ErrNotFound = errors.New("virtual: record not found") // adapter trả 404 `record_not_found`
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

**Không hỗ trợ (cố ý), ghi rõ để không ai tưởng là có:**

- Policy cấp **record** và cấp **field** (điều kiện theo giá trị bản ghi). Với Postgres chúng được dịch sang SQL (`condition_to_sql.go`); với
  Mongo hay ClickHouse không dịch được tổng quát, và lọc sau khi lấy dữ liệu thì sai phân trang và rò qua kích thước trang.
- Hệ quả cần chốt (§8): admin có thể tạo policy record cho một entity ảo và nghĩ nó có hiệu lực. Đề xuất: `virtual.Entity` ghi cảnh báo lúc boot khi
  thấy policy như vậy, và metadata đánh dấu entity là ngoài để role editor ẩn phần đó.

## 5. Kiểm tra đầu vào (đã làm bởi adapter, không phải repository)

- Filter không nằm trong `Filters` của list view đang dùng: 400 `validation_failed` nêu tên field (cùng lỗi với `UnknownFilterError`, roadmap 125).
- `sort` không phải field sắp xếp được: bỏ qua như planner hiện nay (dùng `DefaultSort`), không báo lỗi, để giữ cùng hành vi với entity thường.
- `limit` vượt `MaxLimit` của list view (100 nếu list view không đặt): chặn trần, không báo lỗi, như `PlanList` hiện nay.
- `jql` có giá trị: 400 mã `unsupported_query` (mã mới, khai báo ở `pkg/kit/errcode` trước, theo roadmap 110). Cùng lỗi cho `search`, `withTotal`,
  `offset`, `cursor` khi `Capabilities` không có.
- `aggregate` khi `Capabilities.Aggregate` sai: 400 `unsupported_query`.
- Scope không hợp lệ: không bao giờ tới repository (roadmap 121).

## 6. Ghi vào kho ngoài (để lại, chỉ khoá giao diện)

Giao dịch Postgres (record, outbox, audit) không bao trùm được Mongo hay ClickHouse, nên "ghi và audit atomic" là **không thể**. Hai cách có
thể làm sau này, mỗi cái phải được khai báo rõ trên entity, không có mặc định:

- **Ghi trước vào outbox rồi áp vào kho** (ít nhất một lần; repository phải idempotent theo id của dòng outbox).
- **Ghi vào kho rồi audit** (nếu audit hỏng thì mất đúng một entry, như audit CRUD ở giai đoạn đầu của metap).

P1 chỉ giữ chỗ cho `Writer` và chắc chắn rằng entity không có nó trả 405 `read_only`. Đọc không audit mặc định; audit đọc (nếu cần) là
tuỳ chọn riêng, để sau.

## 7. Chưa làm (có chủ đích)

- **AST truy vấn trung lập và JQL cho kho ngoài** (P4). Cần tách `PlanList` thành "kế hoạch đã kiểm tra" và "sinh SQL"; thay đổi lớn
  trong `pkg/query`, chưa có consumer cần. Đến lúc đó JQL trở thành một `Capability`, repository dịch AST.
- **`Repository[T]` có kiểu và map struct.** Bản ghi giữ là `crud.JsonObject` ở ranh giới. Có thể thêm helper `Typed[T]` sau nếu cần.
- **Repository thật cho Mongo** (P3): chỉ khi có một use case thật, đặt thành package riêng để binary không dùng Mongo thì không link driver
  (cùng nguyên tắc `secrets/backend`).
- **Entity ảo ghi được**, audit đọc, policy record/field: §6 và §4.
- **`a-api` dùng `Repository`.** `a-api` chỉ được import `pkg/kit/*` (ADR-0009), nên giữ planner riêng. Ở phía `m-management`, repository của nó là
  một client HTTP mỏng; phần `ReadTokens` (ký token đọc ngắn hạn) chuyển vào repository đó, còn việc tính scope do adapter làm.

## 8. Cần chủ dự án xác nhận trước P1

1. **Tên và vị trí package:** `pkg/virtual` (đề xuất), hay đặt trong `pkg/crud`?
2. **Consumer đầu tiên là `waf.security_events`** (đề xuất): giữ nguyên các test hiện có (`TestSecurityEventsComeFromAnalytics`,
   `TestSecurityEventsNeedTheReadPermission`, `TestTheReadTokenSaysWhichZonesTheCallerMaySee`) và đo số chỗ phải sửa khi thêm field.
3. **Mặc định phân quyền là `AccessByEntity`** (ma trận RBAC), `AccessByRoles` cho entity nội bộ, `AccessByResource` để giữ hành vi waap.
4. **Policy record/field cho entity ảo bị bỏ qua:** cảnh báo lúc boot và ẩn trong role editor, hay chỉ ghi vào tài liệu?
5. **Thứ tự:** `AccessByResource` trước, `AccessByEntity` (có phần mã mới biến `PlanAccess` thành `Scope`) sau.

## 9. Kế hoạch và kiểm chứng

| Bước | Nội dung | Điều kiện xong |
|---|---|---|
| P0 | Tài liệu này | chủ dự án duyệt §8 |
| P1a | `pkg/virtual`: `Repository`, `Capabilities`, `Query`, adapter, `AccessByRoles`, `AccessByResource`, repository in-memory tham chiếu, bộ test chung `virtualtest.Run` | test chung xanh trên repository in-memory |
| P1b | `AccessByEntity`: `Gated` và biến `PlanAccess` thành `Scope` (đóng khi nhiều loại scope) | test `PlanAccess`→`Scope` cho mọi tổ hợp |
| P2 | Chuyển `waf.security_events` sang `Repository` | test hiện có vẫn xanh; thêm field chỉ còn sửa ở entity, repository và `a-api` |
| P3 | Repository Mongo | khi có use case thật |
| P4 | AST trung lập và JQL | khi một kho thứ hai cần |

Bộ test chung `virtualtest.Run(t, newRepo)` (chạy cho mọi `Repository`, in-memory trước, Mongo hay ClickHouse cắm vào sau) phải kiểm:

- **tenant không rò:** hai tenant, cùng id lọc, mỗi tenant chỉ thấy dữ liệu của mình ở `Find`, `FindOne`, `Aggregate`;
- **scope không rò:** hai zone, scope giới hạn một zone không thấy zone kia ở cả ba đường đọc; scope giới hạn mà tập giá trị rỗng thì không thấy gì;
- scope không hợp lệ (`Scope{}`) không bao giờ tới repository, và nếu tới thì repository từ chối;
- filter lạ là 400, sort ngoài danh sách dùng `DefaultSort`, `limit` bị chặn trần;
- phân trang bằng cursor ổn định: không lặp, không sót, qua nhiều trang;
- `Capabilities` sai thì 400 `unsupported_query`, không phải 500 hay bỏ qua im lặng;
- entity không có `Writer` thì mọi ghi là 405 `read_only`;
- `ErrNotFound` thành 404, và lỗi `*crud.ServiceError` từ repository giữ nguyên mã.

## 10. Phương án đã loại

- **Giữ mỗi kho tự cài `RecordBackend` (hiện trạng):** loại. Mỗi backend phải tự kiểm filter, tự quyết scope, tự map. Một chỗ quên là một lỗ rò (đã có tiền lệ: roadmap 125).
- **Làm planner trung lập ngay (AST) rồi mới viết `Repository`:** hoãn (P4). Rủi ro cao nhất, đụng đường Postgres đã test kỹ, và chưa có consumer.
- **ABAC cấp record cho kho ngoài:** loại. Không dịch được tổng quát; lọc sau khi lấy dữ liệu làm sai phân trang. Chủ dự án chốt guard role nhẹ là đủ.
- **Lọc theo scope sau khi lấy dữ liệu (fetch rồi lọc):** loại. Rò qua phân trang và kích thước, tốn, và sai nếu repository quên.
- **`Scope` là câu `WHERE` dựng sẵn:** đã loại ở roadmap 121.
- **Nhận tenant trần thay vì `Scope`:** loại, cùng lý do roadmap 121 (không có đường đọc nào quên giới hạn).
