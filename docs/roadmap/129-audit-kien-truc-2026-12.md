# 129. Audit kiến trúc trước v1 (kế hoạch, 2026-12)

**Trạng thái: kế hoạch, chưa bắt đầu.**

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

## 4. Kết quả

Chưa có.

## 5. Quyết định phạm vi (2026-12-10, chủ dự án giao cho người làm audit tự quyết)

- **Phạm vi:** metap toàn bộ; waap và tenant-manager ở mức cách dùng metap và hợp đồng giữa các repo (mục I, K); platform-ui chỉ hợp đồng.
- **Không chạy song song nhiều agent:** một người đọc hết để các phán đoán nhất quán; số liệu lấy bằng công cụ.
- **Bề mặt phải ổn định cho v1** (thay đổi sau v1 cần chính sách tương thích): REST `/api/{entity}` và route action, dạng lỗi
  `{"error":{code,message}}` và các mã trong `errcode`, metadata DSL (`metadata.*`), API viết handler (`pkg/action`), `app.Options`, tên khoá
  cấu hình và biến môi trường, chuỗi migration nền tảng. Mọi thứ khác trong `pkg/` được coi là chưa ổn định; `internal/` không cam kết gì.
- Phân mức: lỗi hoặc lệch làm vỡ hay khoá cứng bề mặt trên là P0; lệch khỏi ADR/quy ước mà sửa sau v1 tốn hơn là P1; còn lại P2.
