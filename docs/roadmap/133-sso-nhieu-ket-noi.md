# 133. SSO nhiều kết nối

Trạng thái: **xong (2026-12-27), phát hành trong metap v1.4.0.** Cả năm PR đã merge: metap #240, #241, #242, platform-ui #59, waap #185. Giao diện chưa thử trên trình duyệt. Chủ dự án nhận cả năm đề xuất ở mục 10.

## 1. Vấn đề

Hôm nay một database (một tenant) có **tối đa một cấu hình OIDC và một cấu hình SAML**, và lúc đăng nhập chỉ một trong hai được dùng.
Mô hình ngầm là "một tenant = một công ty = một IdP". Mô hình này sai ở hai chỗ:

- **Một công ty có nhiều IdP.** Ví dụ sau sáp nhập (Entra cho `acme.com`, Okta cho `beta.io`), hoặc nhân viên dùng một IdP còn nhà thầu
  dùng IdP khác. Hôm nay họ phải chọn một.
- **Sản phẩm một database, nhiều khách hàng.** waap không có tenant: khách hàng là account (`waf.accounts`). Cả hệ thống dùng chung một
  cấu hình SSO, nên chỉ phía vận hành dùng được SSO; khách hàng không thể dùng IdP của mình.

**Mục tiêu:** một database có nhiều **kết nối SSO** (mỗi kết nối là một IdP, OIDC hoặc SAML). Đăng nhập chọn kết nối theo tên miền email
đã xác minh. Tuỳ chọn, một kết nối có thể **gắn với một phạm vi** (một tập tài nguyên, như account của waap): người đăng nhập qua kết nối đó
chỉ nhận role trong phạm vi đó.

**Không làm ở đợt này:**
- **Tự đăng ký IdP qua metadata động**, hoặc đăng nhập do IdP khởi xướng (IdP-initiated SAML): hôm nay chưa có, vẫn chưa có.
- **SCIM theo từng kết nối.** SCIM vẫn là một token cho cả tenant; người được SCIM tạo không gắn với kết nối nào.
- **Chọn kết nối bằng tay** (danh sách nút "Đăng nhập bằng X"): chỉ chọn theo tên miền email (mục 10, Q3).
- **Nhiều tenant cho một tên miền.** Vẫn như cũ: một tên miền đã xác minh chỉ thuộc một nơi.

## 2. Hiện trạng (đọc từ mã metap v1.3.0)

| Chỗ | Hôm nay |
|---|---|
| Lưu cấu hình | `meta_tenant_auth_configs(id, provider_kind, enabled, config jsonb)` với `UNIQUE (provider_kind)`: một dòng `oidc`, một dòng `saml`. Client secret ở `secrets` qua `ClientSecretRef` |
| Tên miền | `meta_sso_domains(domain PK, token, verified_at)`, chỉ một chủ khi đã xác minh. `emailDomains` nằm trong `config` của từng giao thức |
| Chọn IdP | `sso.ProviderOf`: OIDC đang bật thì OIDC, không thì SAML. `SSODiscover`: tên miền email → tenant → `ProviderOf` → URL start |
| Route | OIDC: `GET /auth/sso/start?tenant=`, `GET /auth/sso/callback`. SAML: `/auth/saml/{tenant}/{start,acs,metadata}` |
| State | `meta_sso_states(state, nonce, pkce_verifier, expires_at)`: không ghi giao thức hay kết nối |
| Danh tính ngoài | `meta_users.auth_provider` + `external_subject`, unique `(auth_provider, external_subject)`. Một người chỉ gắn **một** danh tính ngoài; namespace là `"oidc"`/`"saml"` |
| Bắt buộc SSO | `sso.SSOEnforced`: cờ `enforced` của bất kỳ giao thức nào khoá mật khẩu và passkey của **mọi** thành viên trừ chủ workspace (`RequirePasswordAllowed`) |
| Role | `defaultRole` khi tạo lần đầu, `roleClaim`/`roleMap` đồng bộ role **toàn tenant** mỗi lần đăng nhập (`syncSSORoles`; chủ workspace giữ role) |
| Quản trị | `GET/PUT/DELETE /admin/sso` (OIDC), `/admin/sso/saml` (SAML), `POST /admin/sso/domains/{domain}/verify`; tên miền đến từ `emailDomains` của cấu hình. Chỉ admin toàn tenant. platform-ui có hai tab OIDC/SAML |

Ba chỗ chặn nhiều kết nối: ràng buộc `UNIQUE (provider_kind)`, namespace danh tính ngoài `"oidc"`/`"saml"` (hai IdP OIDC có thể trùng
`sub`), và `enforced` áp cho cả tenant.

## 3. Mô hình mới

### 3.1. Kết nối

Bảng mới `meta_sso_connections`:

| Cột | Ý nghĩa |
|---|---|
| `id uuid` | Định danh; nằm trong URL start/ACS/metadata và trong namespace danh tính ngoài |
| `name text` | Tên người quản trị đặt ("Entra của Acme"); hiện ở trang đăng nhập khi chuyển hướng |
| `protocol text` | `oidc` hoặc `saml` |
| `enabled bool`, `enforced bool` | Như hôm nay, nhưng **theo kết nối** (mục 5) |
| `config jsonb` | Phần riêng của giao thức, giữ nguyên hình dạng `sso.OidcConfig` / `sso.SamlConfig` hôm nay |
| `scope_type text`, `scope_id text` | Tuỳ chọn. Cả hai trống: kết nối toàn tenant. Có giá trị: kết nối gắn với phạm vi đó (mục 6) |
| `created_at`, `updated_at` | |

Client secret OIDC: `secrets.TenantCredentialRef`-kiểu, khoá suy ra từ `id` của kết nối (`sso/<connection id>/client-secret`), không gõ tay.

Giới hạn: tối đa **50** kết nối mỗi database (`SSO_MAX_CONNECTIONS`, toán tử đặt). Con số chỉ để chặn lạm dụng, không phải mô hình giá.

### 3.2. Tên miền thuộc về kết nối

`meta_sso_domains` thêm `connection_id uuid` (FK, `ON DELETE CASCADE`). `emailDomains` không còn nằm trong `config`: danh sách tên miền
của một kết nối là các dòng có `connection_id` của nó. Quy tắc:

- Một tên miền **đã xác minh** thuộc đúng **một** kết nối (giữ index `sso_domains_one_owner_idx`).
- Xác minh vẫn bằng bản ghi TXT như hôm nay; token sinh theo dòng.
- Chuyển một tên miền đã xác minh sang kết nối khác trong cùng database: không cần xác minh lại (cùng chủ), là một thao tác quản trị có audit.
- Kết nối có phạm vi chỉ nhận tên miền do người quản trị **của phạm vi đó** thêm (mục 6.3).

### 3.3. Danh tính ngoài nhiều dòng

Bảng mới `meta_user_identities(user_id, connection_id, subject, created_at)`, khoá chính `(connection_id, subject)`, index `user_id`.

- Một người có thể gắn nhiều kết nối (đổi IdP, hoặc hai IdP cùng thuộc công ty).
- Namespace là `connection_id`, nên hai IdP OIDC trùng `sub` không lẫn nhau.
- Tìm thành viên khi đăng nhập: `(connection_id, subject)` trước, rồi tới email (chỉ khi IdP xác nhận email **và** tên miền đã xác minh thuộc
  **chính kết nối này**: chặt hơn hôm nay, nơi chỉ cần tên miền đã xác minh trong tenant).
- `meta_users.auth_provider`/`external_subject` giữ nguyên trong 1.x (lược đồ được hứa), không còn được đọc hay ghi sau migration; xoá ở v2.

## 4. Đăng nhập

```
email ──discover──> tên miền đã xác minh ──> kết nối (enabled) ──> /auth/sso/{connection}/start
                                                             ├─ OIDC: IdP ──> GET /auth/sso/callback (state mang connection_id)
                                                             └─ SAML: IdP ──> POST /auth/saml/c/{connection}/acs
                                                         ──> FinishSSO(connection) ──> signin.Service.Issue
```

- **Discover** (`GET /auth/sso/discover?email=`): tên miền → dòng `meta_sso_domains` đã xác minh → kết nối. Trả thêm `connectionId` và
  `connectionName`. Kết nối tắt: như không có SSO.
- **Start**: `GET /auth/sso/{connection}/start` cho cả hai giao thức (route biết giao thức từ dòng). Có thể kèm `login_hint=<email>`
  cho OIDC.
- **State**: `meta_sso_states` thêm `connection_id`. Callback OIDC giữ **một** URL `/auth/sso/callback` để các IdP đã đăng ký không phải
  sửa; state cho biết kết nối nào. Gắn với trình duyệt như hôm nay (cookie bind).
- **SAML**: mỗi kết nối có entity ID, ACS và metadata riêng (`/auth/saml/c/{connection}/…`), vì IdP đăng ký từng SP.
- **FinishSSO** nhận kết nối thay cho `SSOPolicy.Provider`; mọi kiểm tra hôm nay giữ nguyên (email được phép, email đã xác minh, trạng thái
  thành viên), cộng kiểm tra phạm vi (mục 6).

## 5. Bắt buộc SSO theo tên miền

`enforced` chuyển từ cả tenant sang **từng kết nối**, và áp cho **người có email thuộc tên miền của kết nối đó**:

- Đăng nhập bằng mật khẩu hoặc passkey của một thành viên có email `@acme.com` bị từ chối khi tên miền `acme.com` thuộc một kết nối đang
  bật và `enforced`. Thành viên `@gmail.com` cùng tenant vẫn dùng mật khẩu.
- Chủ workspace vẫn được dùng mật khẩu (đường quay lại khi IdP hỏng), như hôm nay.
- Lý do theo tên miền thay vì theo "người đã từng đăng nhập qua kết nối": tên miền là thứ tổ chức đã chứng minh sở hữu, và nó chặn được cả
  người chưa bao giờ dùng SSO (ví dụ người được mời trước khi bật SSO).
- Hệ quả: tenant có một kết nối `enforced` phủ mọi tên miền của nhân viên thì hành vi y như hôm nay.

## 6. Kết nối có phạm vi

### 6.1. Ý nghĩa

Phạm vi dùng lại khái niệm **role trong một tập tài nguyên** đã có (`ScopedRole{Role, ScopeType, ScopeId}`, `/admin/scope-members`).
Kết nối có `scope_type`/`scope_id` thì:

- `defaultRole` là role **trong phạm vi đó** cho người được tạo lần đầu (không phải role toàn tenant).
- `roleMap` ánh xạ sang role **trong phạm vi đó**; `syncSSORoles` chỉ chạm role trong phạm vi đó, không bao giờ chạm role toàn tenant hay
  role ở phạm vi khác.
- `admin` vẫn bị cấm trong `defaultRole` và `roleMap`, như hôm nay.

### 6.2. Người đã có trong tenant

Kết nối có phạm vi gặp một thành viên đã có (tìm theo email, tên miền đã xác minh thuộc chính kết nối đó): chỉ gắn danh tính khi **mọi**
quyền của người đó đã nằm trong phạm vi này, nghĩa là không có role toàn tenant, không có role ở phạm vi khác, và không phải chủ tenant.
Ngược lại thì đăng nhập bị từ chối (403), không gắn ai, và người đó vẫn đăng nhập theo cách cũ.

Sửa lúc làm PR 3 (2026-12-27): bản đầu của mục này cho gắn cả người có role toàn tenant, với lý do tên miền do người quản trị phạm vi
chứng minh. Chính điều đó là rủi ro: người quản trị một account kiểm soát DNS và IdP của tên miền mình, nên nếu một nhân viên vận hành
(hay ai có role toàn tenant) dùng địa chỉ thuộc tên miền đó, IdP của account sẽ đăng nhập thành người đó và nhận quyền toàn tenant. Với
luật hiện tại, kết nối có phạm vi không bao giờ cho nhiều hơn những gì admin của phạm vi đã làm được.

### 6.3. Ai quản trị kết nối có phạm vi

- Kết nối toàn tenant: admin của tenant (như hôm nay, `/admin/sso*`).
- Kết nối có phạm vi: admin của tenant, **hoặc** người giữ role `admin` trong đúng phạm vi đó. Một admin trong phạm vi không đọc hay sửa được
  kết nối của phạm vi khác hay kết nối toàn tenant.
- Đây là **mức truy cập mới** trong metap: hôm nay mọi thao tác `/admin/*` (kể cả `/admin/scope-members`) chỉ cho admin toàn tenant
  (`access.Admin`, `gate.Admin`). Cần thêm một mức "admin toàn tenant, hoặc `admin` trong phạm vi nêu trong request" vào `internal/access`
  và `kernel.Gate`, chỉ dùng cho các thao tác kết nối có phạm vi. Nó là phần rủi ro nhất của thiết kế, nên tách thành PR riêng (mục 9).
- Kết nối có phạm vi **không được** `enforced` cho tên miền mà một kết nối toàn tenant cũng có (không xảy ra được, vì tên miền chỉ một chủ).
- Như đã làm ở PR 3: mức `access.ScopeAdmin` chỉ mở cửa (admin toàn tenant, hoặc giữ `admin` trong một phạm vi nào đó); thao tác nào cũng
  kiểm lại phạm vi của kết nối bằng `access.AdminOfScope`. Kết nối không thuộc phạm vi người gọi quản trị trả 404, không phải 403, để
  admin một account không biết account khác có kết nối. Phạm vi cố định sau khi tạo. Mỗi phạm vi tối đa 3 kết nối (trong giới hạn 50).
- Kết nối có phạm vi nhận một tên miền đã được gỡ khỏi kết nối khác thì phải chứng minh lại, với token mới: admin của phạm vi không thừa
  hưởng bằng chứng người khác đã làm. Kết nối toàn tenant vẫn nhận lại bằng chứng như PR 2.
- Chỉ chủ tenant bật được `enforced`, kể cả trên kết nối có phạm vi.

### 6.4. waap

- Phạm vi là account: `scope_type = "waf.accounts"`, `scope_id = <account id>`.
- Admin của một account tự cấu hình IdP của công ty mình từ trang Account của portal (không qua trang quản trị của operator).
- Đóng account (`closed`) tắt các kết nối của nó (waap gọi API tắt trong cùng thao tác đóng; metap không biết account là gì).
- Chuyển zone giữa account (ADR-0058) không đụng tới kết nối.
- `waf.domains` (ADR-0057) là chứng minh sở hữu tên miền **của zone**; tên miền SSO là chứng minh riêng của metap. Không gộp ở đợt này
  (mục 10, Q4).

## 7. API quản trị

Typed operation mới, trên token issuer:

| Thao tác | Ghi chú |
|---|---|
| `GET /admin/sso/connections` | Danh sách người gọi được xem (admin tenant: tất cả; admin phạm vi: của phạm vi mình). Không bao giờ trả secret |
| `POST /admin/sso/connections` | Tạo: `name`, `protocol`, `scopeType`/`scopeId` tuỳ chọn, phần cấu hình của giao thức |
| `GET/PUT/DELETE /admin/sso/connections/{id}` | `PUT` giữ secret cũ khi bỏ trống, như hôm nay |
| `POST /admin/sso/connections/{id}/domains`, `DELETE …/domains/{domain}`, `POST …/domains/{domain}/verify` | Tên miền của kết nối |
| `POST /admin/sso/connections/{id}/test` | Kiểm discovery OIDC hoặc metadata SAML, không đăng nhập ai |

Mọi thay đổi đi qua `kernel.Change` (audit trong cùng transaction). Một kết nối bị xoá: các dòng `meta_user_identities` của nó xoá theo;
thành viên giữ nguyên (vẫn đăng nhập được bằng cách khác nếu tenant cho phép).

**Tương thích 1.x** (`compatibility.md`): `/admin/sso`, `/admin/sso/saml`, `/admin/sso/domains/{domain}/verify`, `/auth/sso/start?tenant=` và
`/auth/saml/{tenant}/*` giữ nguyên hành vi, đánh dấu deprecated: chúng đọc và ghi **kết nối toàn tenant đầu tiên** của giao thức tương ứng
(kết nối do migration tạo, mục 8). Xoá ở v2.

platform-ui: tab SSO thành danh sách kết nối (thêm, sửa, tắt, xoá, tên miền), dùng lại hai form OIDC/SAML hiện có làm phần cấu hình.
Thành phần này nhận `scopeType`/`scopeId` tuỳ chọn để waap nhúng vào trang Account.

## 8. Migration

Một migration nền tảng (số kế tiếp, có `.down.sql`):

1. Tạo `meta_sso_connections`, `meta_user_identities`; thêm `connection_id` vào `meta_sso_domains` và `meta_sso_states`.
2. Mỗi dòng `meta_tenant_auth_configs` thành một kết nối toàn tenant (tên "OIDC"/"SAML", giữ `enabled`, `enforced`, `config` trừ
   `emailDomains`). Client secret: chép giá trị từ ref cũ sang ref mới là việc của mã (secret không ở trong DB), làm một lần lúc khởi động
   đầu tiên sau migration; ref cũ vẫn được đọc khi ref mới chưa có.
3. `emailDomains` của mỗi cấu hình gán `connection_id` cho các dòng `meta_sso_domains` tương ứng. Một tên miền có trong cả OIDC lẫn SAML:
   gán cho kết nối của giao thức `ProviderOf` hôm nay chọn (OIDC), để hành vi đăng nhập không đổi.
4. Mỗi `meta_users` có `external_subject` thành một dòng `meta_user_identities` với kết nối của `auth_provider` đó.
5. `meta_tenant_auth_configs` giữ lại, không còn được đọc (lược đồ được hứa); xoá ở v2.

Sau migration, một tenant chỉ có một cấu hình cũ thấy đúng một kết nối và đăng nhập y như trước. Một tenant có cả OIDC lẫn SAML (hôm nay
SAML bị bỏ qua khi OIDC bật) thấy hai kết nối; SAML chỉ có tác dụng với tên miền không thuộc OIDC.

## 9. Kế hoạch PR

| PR | Repo | Nội dung |
|---|---|---|
| 1 | metap | Migration, `pkg/auth/sso` đọc/ghi theo kết nối, `meta_user_identities`, discover/start/callback/ACS theo kết nối, route cũ thành alias. Test: hai kết nối OIDC trùng `sub`, tên miền định tuyến đúng kết nối, migration giữ đăng nhập cũ |
| 2 | metap | API `/admin/sso/connections*`, `enforced` theo tên miền (mật khẩu và passkey), golden OpenAPI |
| 3 | metap | Kết nối có phạm vi: role trong phạm vi khi tạo và đồng bộ. Mức truy cập "admin trong phạm vi" (mục 6.3) cho các thao tác kết nối có phạm vi. Phát hành v1.4.0 |
| 4 | platform-ui | Danh sách kết nối, thành phần nhận phạm vi |
| 5 | waap | Ghim v1.4.0, thẻ SSO trên trang Account, tắt kết nối khi đóng account, ADR và tài liệu UC |

`pkg/auth/sso` ở tầng 2 nên đổi chữ ký được trong bản minor (ghi CHANGELOG).

## 10. Quyết định (chủ dự án nhận đề xuất, 2026-12-27)

- **Q1. Bắt buộc SSO theo tên miền (mục 5) thay cho theo tenant?** Quyết định: Có. Đề xuất: có. Với tenant chỉ một kết nối phủ mọi tên miền thì không
  khác hôm nay; với tenant nhiều nguồn người dùng thì đây là cách duy nhất có nghĩa.
- **Q2. Admin trong phạm vi tự cấu hình kết nối của phạm vi (mục 6.3)?** Quyết định: Có. Đề xuất: có, vì đó là lý do waap cần tính năng này. Rủi ro: một
  admin account cấu hình sai IdP chỉ ảnh hưởng account đó, và không thể giành tên miền người khác đã xác minh.
- **Q3. Có nút chọn kết nối trên trang đăng nhập không?** Quyết định: Không. Đề xuất: không ở đợt này; chọn theo tên miền email đủ cho mọi trường hợp đã biết,
  và danh sách nút lộ ra tên khách hàng của sản phẩm nhiều khách.
- **Q4. waap: dùng `waf.domains` đã xác minh làm chứng minh tên miền SSO cho account?** Quyết định: Chưa. Đề xuất: chưa. Hai thứ có thời gian sống khác nhau
  (zone gỡ đi thì domain được giải phóng, SSO thì không) và metap không biết `waf.domains`. Xem lại khi có người dùng thật phàn nàn phải
  xác minh hai lần.
- **Q5. Giới hạn 50 kết nối mỗi database?** Quyết định: 50. Đủ cho waap ở quy mô demo; sản phẩm nhiều khách thật cần số lớn hơn hoặc theo gói (plan).
