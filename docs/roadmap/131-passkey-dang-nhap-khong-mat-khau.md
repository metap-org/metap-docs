# 131. Đăng nhập không mật khẩu bằng passkey

Trạng thái: **backend xong (2026-12-14), chờ phát hành 1.1.0.** PR 1 (lược đồ 0072, metap #173), PR 2 (đăng ký passkey, #174), PR 3 (đăng nhập, #175) đã vào `master`; PR 4 là
tài liệu và CHANGELOG. Còn lại cho người dùng: giao diện platform-ui (đăng ký passkey, nút "đăng nhập bằng passkey", autofill `mediation: conditional`) và thử với thiết bị thật. Đã duyệt theo đề xuất cả tám câu
ở mục 10, giữ lại làm hồ sơ. **Các chỗ làm khác bản thiết kế** nằm ở mục 11.
Nối tiếp roadmap 130 (WebAuthn làm yếu tố thứ hai, đã xong và đã vào `master`): cùng bảng `meta_webauthn_credentials`, cùng gói
`pkg/auth/webauthn`, cùng RP ID và origin.

## 1. Mục tiêu và không mục tiêu

**Mục tiêu (v1.x, bản minor):** một người đã đăng ký passkey đăng nhập **không gõ mật khẩu, và không gõ cả email**: bấm "đăng nhập bằng passkey", thiết bị
hỏi vân tay hoặc PIN, xong. Một passkey có xác minh người dùng (user verification) tự nó là hai yếu tố (có thiết bị + sinh trắc hoặc PIN), nên đường này
không có bước hai.

**Không làm ở đợt này:**
- **Bỏ mật khẩu khỏi tài khoản** (tài khoản chỉ có passkey). Mật khẩu vẫn là đường khôi phục (đặt lại qua email), nên mọi tài khoản passkey vẫn còn mật khẩu.
- Đăng nhập kiểu "gõ email trước rồi mới hỏi khoá" (username-first): nó lộ việc một email có passkey hay không (mục 5).
- Chính sách tenant "chỉ nhận passkey không đồng bộ", danh sách AAGUID, attestation. Xem roadmap 130 mục 9.
- Passkey trong luồng SSO/OAuth2 và HTTP Basic: không đổi.

## 2. Hiện trạng (đọc từ mã, 2026-12-14)

- Khoá đăng ký qua `/me/mfa/webauthn/registration` được tạo với `residentKey: discouraged` và `userVerification: preferred` (`webauthn.New`). Một khoá như vậy
  **không dùng được để đăng nhập không cần biết người dùng** (không chắc lưu trên thiết bị, không chắc đã xác minh người dùng).
- `User.ID` đưa cho authenticator là **id tài khoản** (16 byte), không phải email: đúng thứ một passkey trả lại làm `userHandle`.
- `meta_webauthn_ceremonies.user_id` là `NOT NULL`: một lượt đăng nhập không biết người dùng chưa có chỗ lưu trạng thái.
- Đăng nhập mật khẩu: `Login` → `Authenticate` → `PickMembership` (tenant từ body, `X-Tenant-ID`, tenant dùng gần nhất, hoặc `SelectTenant` để client gửi lại mật khẩu kèm
  `tenantId`) → `proceed` (`RequirePasswordAllowed` chặn tenant SSO enforced trừ owner → `mfaGate` → `Issue`). Mọi đường kết thúc ở `signin.Service.Issue`.
- Tài khoản dùng chung giữa các tenant: một người có nhiều `Membership`, credential gắn với tài khoản, không với tenant.

## 3. Quyết định thiết kế

**D1. Passkey là một loại khoá có cờ riêng.** Cột mới `meta_webauthn_credentials.passwordless boolean NOT NULL DEFAULT false`, đặt `true` chỉ khi khoá được
đăng ký qua đường passkey (D2) **và** authenticator báo đã xác minh người dùng. Khoá cũ giữ `false` và vẫn chỉ là yếu tố thứ hai. Không đoán cho khoá cũ
(chúng có thể không discoverable).

**D2. Đăng ký passkey** dùng cùng endpoint đăng ký khoá, thêm một body tùy chọn `{"passkey": true}` ở bước bắt đầu: tùy chọn tạo khoá đổi thành
`residentKey: required`, `userVerification: required`. Bước xác nhận không đổi (vẫn cần mật khẩu và mã nếu đã có yếu tố thứ hai); nếu authenticator không xác minh
người dùng thì khoá vẫn lưu được nhưng `passwordless=false` và câu trả lời nói rõ. `GET /me/mfa` thêm `passkey` (bool) cho mỗi khoá để giao diện hiển thị.

**D3. Đăng nhập không biết người dùng (discoverable).** Hai bước: `options` (không cần email, không cần phiên) rồi `login`. Thư viện đã có `BeginDiscoverableLogin` và `FinishPasskeyLogin`
(handler nhận `rawID` và `userHandle`, trả người dùng). Handler của metap: tìm credential theo `credential_id`, kiểm `user_id` trùng `userHandle` và `passwordless=true`,
rồi trả `User` kèm các khoá của tài khoản. `userVerification: required` ở tùy chọn **và** kiểm cờ UV trong câu trả lời.

**D4. Trạng thái lượt đăng nhập lưu ở DB, không gắn người dùng.** Migration 0072: `meta_webauthn_ceremonies.user_id` cho phép `NULL` (lượt đăng nhập chưa có người dùng);
client giữ `ceremonyId` (chính `id` của hàng, ngẫu nhiên 128 bit) và gửi lại ở bước hai; lấy ra một lần, hết hạn 5 phút. Chống làm đầy bảng bởi người lạ:
route nằm trong nhóm `guarded` (giới hạn theo IP như `/auth/login`), mỗi lần `options` dọn các hàng hết hạn, và có trần số hàng đang chờ (vượt thì 503 `service_busy`; chọn
trần trong mục 10).

**D5. Chọn tenant.** Sau khi chữ ký đúng, biết tài khoản; dùng đúng `PickMembership` như đăng nhập mật khẩu (tenant trong body, `X-Tenant-ID`, tenant dùng gần nhất). Nếu cần chọn,
trả `{selectTenant: true, tenants, selectToken}` thay vì bắt ký lại: `selectToken` là một challenge mới (`meta_mfa_challenges`, purpose `tenant`, một lần, 5 phút, tối đa
5 lần thử như challenge hiện có); `POST /auth/login/passkey/tenant {selectToken, tenantId}` hoàn tất.

**D6. SSO enforced.** Passkey là đường đăng nhập cục bộ như mật khẩu, nên đi qua cùng cổng `RequirePasswordAllowed` (đổi tên thành `RequireLocalSignInAllowed`, giữ hàm cũ làm
bí danh trong một bản): tenant bật SSO enforced thì chặn (403 `sso_required`) trừ owner. Xem Q2.

**D7. Không có bước hai.** Passkey đăng nhập thành công (đã UV) coi như thoả `auth.requireMfa` của tenant, kể cả khi tài khoản còn TOTP: gọi thẳng `Issue`, bỏ qua `mfaGate`.
Xem Q1. Mật khẩu vẫn đi đường hai bước như cũ.

**D8. Chính sách tenant.** Khoá `auth.passkeyLoginEnabled` (bool, mặc định `true`): tenant tắt thì đường này từ chối đăng nhập vào tenant đó (khoá vẫn dùng làm yếu tố thứ hai theo
`auth.webauthnEnabled`). Phải tắt cả hai thì tenant không dùng WebAuthn nữa. Khoá `auth.webauthnEnabled=false` cũng tắt passkey (passkey là một loại WebAuthn).

**D9. Chống nhân bản.** `sign_count` giữ nguyên cách xử lý ở roadmap 130 (`ErrCloned` thì từ chối). Passkey đồng bộ (iCloud, Google) thường có bộ đếm 0 và thư viện bỏ qua kiểm tra
khi cả hai bên là 0. Cờ `backup_eligible` và `backup_state` đã lưu và hiển thị để người dùng biết khoá nằm ở đám mây của nhà cung cấp.

**D10. Ghi nhận.** `Issue` nhận thêm tên phương thức đăng nhập để ghi vào audit và hàng `meta_sessions` (`password`, `passkey`, `sso`); chỉ ghi, không đổi hành vi. Một phiên mở bằng
passkey vẫn phải xác nhận lại cho thao tác nhạy cảm theo cách roadmap 130 D10.

## 4. Bề mặt API (đều cộng thêm, bản minor)

| Đường dẫn | Truy cập | Việc |
|---|---|---|
| `POST /auth/login/passkey/options` | công khai, `guarded` | `{}` → `{ceremonyId, options}`; `options` cho `navigator.credentials.get` (hỗ trợ `mediation: conditional`) |
| `POST /auth/login/passkey` | công khai, `guarded` | `{ceremonyId, credential, tenantId?}` → phiên như `/auth/login`, hoặc `{selectTenant, tenants, selectToken}` |
| `POST /auth/login/passkey/tenant` | công khai, `guarded` | `{selectToken, tenantId}` → phiên |
| `POST /me/mfa/webauthn/registration` | đã đăng nhập | thêm body tùy chọn `{passkey: true}`; trả `options` như cũ |
| `GET /me/mfa` | đã đăng nhập | mỗi khoá thêm `passkey` |

Mã lỗi: dùng lại `webauthn_invalid`, `webauthn_disabled`, `sso_required`, `no_tenant_access`; mọi thất bại xác minh là **một** câu trả lời `webauthn_invalid` (không lộ khoá nào,
tài khoản nào). Khoá tenant mới `auth.passkeyLoginEnabled`. Migration 0072 (cột `passwordless`, `user_id` nullable), có `.down.sql` (xoá hàng ceremony không có người dùng rồi mới đặt lại `NOT NULL`).
Gói `pkg/auth/webauthn` (tầng 2) thêm `BeginPasskeyLogin`/`FinishPasskeyLogin` vào `Ceremony` và tuỳ chọn `Passkey` khi đăng ký; `webauthntest.Authenticator` thêm `UserHandle`, cờ UV và
`ResidentKey` để test không cần trình duyệt.

## 5. Bảo mật

- **Không lộ người dùng.** `options` không biết ai gọi; câu trả lời đăng nhập thất bại là một mã. Vì thế không làm username-first (gõ email, nhận `allowCredentials`) sẽ cho biết email nào có passkey.
- **Không có thứ để đoán.** Không có mật khẩu nên không có khoá-đếm-thử-sai; tấn công vét cạn không khả thi (chữ ký). Rủi ro còn lại là làm đầy bảng ceremony (D4) và dò `ceremonyId` (128 bit).
- **Origin và RP ID** do thư viện kiểm như roadmap 130; passkey chỉ có tác dụng ở origin đã cấu hình. RP ID là miền cha thì mọi subdomain dùng chung (đã nêu ở 130).
- **Mất thiết bị.** Passkey đồng bộ thì theo tài khoản đám mây; không đồng bộ thì mất cùng thiết bị. Vì tài khoản luôn còn mật khẩu (D2, không mục tiêu), đường khôi phục là đặt lại mật khẩu; khoá mất thì xoá ở `/me/mfa/webauthn/{id}`. Admin vẫn `ResetMfa` được.
- **Tài khoản bị vô hiệu hoá, thành viên bị tạm ngưng:** chọn tenant đi qua `PickMembership` nên chỉ thành viên hoạt động; tài khoản bị khoá/xoá bị từ chối như đăng nhập mật khẩu.
- **Mạo danh qua `userHandle`:** credential phải thuộc đúng `userHandle` (kiểm ở DB), nên một khoá của A không đăng nhập được B dù gửi `userHandle` của B.
- **Audit:** đăng nhập thành công ghi phương thức (D10); thất bại không ghi tài khoản (không biết). Giới hạn tốc độ theo IP như `/auth/login`.

## 6. Kiểm thử

- Đơn vị: `webauthntest` với khoá discoverable và UV; sai `userHandle`, khoá không `passwordless`, thiếu UV, `ErrCloned`, hết hạn, dùng hai lần.
- Tích hợp qua HTTP với Postgres: đăng ký passkey rồi đăng nhập không email; nhiều tenant (chọn tenant qua `selectToken`); tenant SSO enforced (chặn, owner qua); tenant bắt buộc MFA (không cần bước hai);
  tenant tắt `auth.passkeyLoginEnabled`; tài khoản bị xoá; ceremony hết hạn và trần số hàng; khoá cũ (không passkey) bị từ chối.
- Migration lên/xuống, chép dữ liệu cũ (khoá hiện có thành `passwordless=false`).
- **Không kiểm được ở đây:** trình duyệt, autofill (`mediation: conditional`) và khoá thật; giao diện platform-ui bàn giao cho chủ dự án.

## 7. Kế hoạch theo PR (mỗi PR xanh CI và độc lập)

1. **Lược đồ và gói webauthn**: migration 0072, hàm `identity` (credential theo `credential_id`, ceremony không người dùng, trần số hàng), `Ceremony` mở rộng, `webauthntest` hỗ trợ UV và `userHandle`.
2. **Đăng ký passkey**: body `{passkey: true}`, cờ `passwordless`, `GET /me/mfa` thêm `passkey`, audit.
3. **Đăng nhập bằng passkey**: ba endpoint, chọn tenant, cổng SSO, bỏ qua `mfaGate`, khoá tenant, phương thức đăng nhập trong audit và session.
4. **Tài liệu và phát hành** (`06-runtime`, CHANGELOG, `compatibility.md`), kiểu của platform-ui; bản `1.x`.

## 8. Tương thích

Mọi thứ cộng thêm: endpoint mới, trường mới trong phản hồi, body tùy chọn ở một endpoint đã có, khoá tenant mới, một migration chỉ thêm cột và nới `NOT NULL`. Không đổi
chữ ký Go tầng 1; `pkg/auth/webauthn` ở tầng 2 được phép đổi. `RequirePasswordAllowed` giữ làm bí danh. Người dùng chỉ dùng mật khẩu hoặc TOTP không đổi gì.

## 9. Để sau

Tài khoản chỉ có passkey (gỡ mật khẩu) và đường khôi phục cho nó; username-first; chính sách "chỉ passkey không đồng bộ" hoặc "bắt buộc passkey" theo tenant; AAGUID allowlist và attestation;
đăng nhập một chạm giữa nhiều tenant ghi nhớ thiết bị; passkey trong SSO.

Tình trạng 2026-12-15: "chỉ passkey không đồng bộ" và AAGUID allowlist đã làm (metap #185). Còn để sau: gỡ mật khẩu và đường khôi phục, username-first,
"bắt buộc passkey" theo tenant, attestation, một chạm giữa nhiều tenant, passkey trong SSO.

## 10. Câu đã quyết (chủ dự án chọn "theo đề xuất", 2026-12-14; rà lại 2026-12-15)

Cả tám câu đã làm theo đề xuất. Không còn câu nào mở.

- **Q1.** Passkey đã xác minh người dùng thoả `auth.requireMfa`, không có bước hai. Đã làm (metap #175).
- **Q2.** Tenant SSO enforced chặn passkey như mật khẩu, owner là ngoại lệ (`passkeyIssue` gọi `RequirePasswordAllowed`). Đã làm (#175).
- **Q3.** Không làm username-first. Đã giữ: `/auth/login/passkey/options` không nhận email.
- **Q4.** Cho passkey đồng bộ; `backupEligible`/`backupState` lưu và hiển thị. Phần "để sau" đã làm: chính sách tenant `auth.webauthnAllowSyncedKeys` và `auth.webauthnAllowedAaguids` (metap #185, giao diện platform-ui #41).
- **Q5.** Khoá đăng ký theo roadmap 130 không tự thành passkey; đăng ký lại qua `{"passkey": true}`. Đã làm (#174).
- **Q6.** Chưa cho gỡ mật khẩu; vẫn ở mục 9.
- **Q7.** Trạng thái lượt đăng nhập lưu ở DB, trần 10 000 hàng chờ. **Đổi sau audit 132** (metap #190): vượt trần thì bỏ lượt cũ nhất thay vì trả `service_busy`, để một đợt gọi dồn không khoá được passkey của mọi người.
- **Q8.** `auth.passkeyLoginEnabled` mặc định `true`. Đã làm (#175); bật tắt được trong tab Bảo mật của workspace (platform-ui #41).

## 11. Khác với bản thiết kế khi làm (2026-12-14)

- **D5 bỏ.** Không có `selectToken` và `/auth/login/passkey/tenant`: mỗi tài khoản hiện chỉ có một membership (một database một tenant), nên không bao giờ phải chọn tenant, và mã đó sẽ là mã chết. Tài khoản có nhiều
  membership mà không nêu tenant (body `tenantId` hoặc `X-Tenant-ID`) nhận 403 `no_tenant_access`.
- **D2.** Khi đăng ký passkey mà authenticator không xác minh người dùng, thư viện từ chối cả đăng ký (`webauthn_invalid`, không lưu gì) thay vì lưu khoá `passwordless=false`.
- **D10 chưa làm.** Chưa ghi phương thức đăng nhập (`password`, `passkey`, `sso`) vào `meta_sessions` và audit; cần thêm cột, để sau nếu cần hiển thị trong danh sách phiên.
- **D6.** Cổng SSO enforced dùng thẳng `RequirePasswordAllowed` (chưa đổi tên thành `RequireLocalSignInAllowed`).
- Khoá `auth.webauthnEnabled=false` cũng tắt đăng nhập bằng passkey (403 `passkey_disabled`), như D8.
