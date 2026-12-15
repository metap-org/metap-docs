# 130. WebAuthn (khoá bảo mật và passkey) làm yếu tố thứ hai

Trạng thái: **đã làm xong phía backend (2026-12-14), chờ phát hành 1.1.0.** PR 1 (lược đồ 0071, metap #165), PR 2 (`pkg/auth/webauthn`, #166),
PR 3 (quản lý khoá, #167), PR 4 (đăng nhập bằng khoá, #168), PR 5 (`mfaSetupRequired` bằng khoá, #170) đã vào `master`; PR 6 là tài liệu và bản phát hành.
Còn lại cho người dùng: giao diện trong platform-ui (đăng ký, danh sách khoá, bước hai bằng `navigator.credentials`) và thử với khoá thật. Mục 10 giữ lại làm hồ sơ các quyết định.

## 1. Mục tiêu và không mục tiêu

**Mục tiêu (v1.x, bản minor):** một tài khoản có thể đăng ký một hay nhiều khoá bảo mật hoặc passkey (WebAuthn) và dùng chúng làm
**bước thứ hai** sau mật khẩu, thay hoặc cùng với TOTP. Chống lừa đảo (credential gắn với origin) là lý do chính.

**Không làm ở đợt này:**
- Đăng nhập **không mật khẩu** (passkey làm bước đầu). Nó cần credential "discoverable", chọn tài khoản khi một người ở nhiều tenant,
  và tương tác với SSO enforced; để pha sau (mục 9).
- Đưa passkey vào luồng SSO/OAuth2: ở đó IdP vẫn là yếu tố thứ hai.
- Danh sách cho phép loại thiết bị (AAGUID allowlist) và chứng thực thiết bị (attestation): dùng `attestation: "none"`.
- API key và tài khoản dịch vụ: không đổi (chúng không có mật khẩu và không đi qua bước hai).

## 2. Hiện trạng (đọc từ mã, 2026-12-12)

- Một tài khoản có **tối đa một** yếu tố TOTP: `meta_mfa_factors` có khoá chính `user_id`, kèm `failed_attempts` và `locked_until`
  (khoá sau `MaxMFAFailures` mã sai). Mã khôi phục ở `meta_mfa_recovery_codes`; chúng chỉ kiểm được khi có hàng TOTP đã xác nhận
  (`VerifyMFA` trả `ErrMFANotEnrolled` nếu không).
- "Có yếu tố thứ hai" là một hàm duy nhất, `identity.MFAEnabled`, được năm nơi dùng: cổng đăng nhập `signin.mfaGate`, `VerifyCredentials`
  (HTTP Basic phải từ chối tài khoản có MFA), `BeginMFAEnrollment`/`replaceRecoveryCodes`, bước xác nhận lại của chủ workspace khi xoá
  workspace (`owner.stepUp`: mật khẩu + `mfaCode`), và dịch vụ `internal/admin/mfa`.
- Hai bước đăng nhập đi qua một **challenge** (`meta_mfa_challenges`: băm token, `user_id`, `purpose` `signin` hoặc `setup`, đếm lần thử, hạn
  5 phút, tối đa 5 lần). `/auth/login` trả `{mfaRequired, mfaToken}` hoặc `{mfaSetupRequired, mfaToken}`; bước hai là `/auth/login/mfa`.
  Mọi đường kết thúc ở `signin.Service.Issue`.
- Tenant bắt buộc MFA bằng khoá `auth.requireMfa`. Reset do admin: `UserAdminService.ResetMfa` (chủ workspace được bảo vệ).
- `PublicAppURL` đã có trong cấu hình (nguồn của RP ID, mục 5).

## 3. Quyết định thiết kế

**D1. Yếu tố thứ hai, không phải đăng nhập không mật khẩu.** Mật khẩu → (TOTP hoặc khoá WebAuthn hoặc mã khôi phục) → phiên. Lý do: chạm
ít chỗ nhất, giữ nguyên mô hình "một người một tài khoản trong một tenant".

**D2. Thư viện `github.com/go-webauthn/webauthn`** (BSD-3, bản mới nhất `v0.18.2`, 2026-09), đặt sau một giao diện nhỏ của ta
(`Ceremony`: bắt đầu/hoàn tất đăng ký, bắt đầu/hoàn tất xác thực) trong gói mới `pkg/auth/webauthn` để thay được. Không tự viết CBOR/COSE/xác
minh chữ ký: đó là mã bảo mật khó và dễ sai. **Rủi ro:** thư viện còn `v0.x` (API có thể đổi giữa các minor); ghim phiên bản, bọc sau giao
diện, và gói mới ở **tầng 2** của `compatibility.md` (thử nghiệm) cho tới khi yên. Kéo theo `fxamacker/cbor`, `go-webauthn/x`, `go-tpm`.

**D3. Mô hình dữ liệu (migration mới, có `.down.sql`):**
- `meta_webauthn_credentials`: `id uuid`, `user_id`, `credential_id bytea` (**unique toàn bảng**), `public_key bytea`, `sign_count bigint`,
  `transports text[]`, `aaguid bytea`, `backup_eligible bool`, `backup_state bool` (cho biết passkey đồng bộ), `name text` (người dùng đặt),
  `created_at`, `last_used_at`. Tối đa 10 khoá mỗi tài khoản.
- `meta_webauthn_ceremonies`: trạng thái một lượt đăng ký hoặc xác thực đang chờ (`id`, `user_id`, `kind` `register|login`, `session_data jsonb`,
  `expires_at` 5 phút, dùng một lần). Dọn như `PurgeChallenges`.
- **Khoá thử sai** (`failed_attempts`, `locked_until`) hiện nằm trên hàng TOTP. Một tài khoản chỉ có WebAuthn cần chỗ khoá cho mã khôi phục.
  Đề xuất: bảng nhỏ `meta_mfa_guard(user_id pk, failed_attempts, locked_until)` dùng chung cho mọi cách kiểm yếu tố thứ hai, migration chép
  giá trị cũ rồi bỏ hai cột khỏi `meta_mfa_factors` (bảng đó chỉ còn nghĩa TOTP). Xem Q4.
- Mã khôi phục tách khỏi hàng TOTP: sinh khi tài khoản có yếu tố đầu tiên **bất kỳ loại nào**, xoá khi yếu tố cuối cùng bị gỡ.

**D4. `MFAEnabled` đổi nghĩa thành "có TOTP đã xác nhận hoặc ít nhất một khoá WebAuthn"**, và thêm `identity.SecondFactors(ctx, db, id)` trả
`{TOTP bool, WebAuthn int}`. Cả năm nơi gọi ở mục 2 giữ nguyên ý định và tự thừa hưởng hành vi đúng (HTTP Basic vẫn từ chối tài khoản có khoá).

**D5. Đăng nhập (cộng thêm, tương thích):**
1. `/auth/login` giữ `{mfaRequired, mfaToken}` và **thêm** `mfaMethods: ["totp","webauthn","recovery"]` (chỉ những cái tài khoản có).
2. `POST /auth/login/webauthn/options` `{mfaToken}` → `PublicKeyCredentialRequestOptions` (`allowCredentials` = khoá của tài khoản). Cần `mfaToken`
   hợp lệ nên không dò được tài khoản nào có khoá.
3. `POST /auth/login/webauthn` `{mfaToken, credential}` → kiểm chữ ký, challenge, origin, RP ID, `sign_count`, rồi `Issue` (cùng cookie, CSRF, giới
   hạn phiên như mọi đường khác). Sai thì tăng đếm lần thử của challenge (5 lần giết challenge, như TOTP).
4. `/auth/login/mfa` (TOTP/mã khôi phục) giữ nguyên.

**D6. Đăng ký và quản lý (người đã đăng nhập), kiểu thao tác có kiểu trong `/me/mfa/*`:** `GET /me/mfa` (thêm `webauthn: [{id,name,createdAt,
lastUsedAt,transports,backupEligible}]`), `POST /me/mfa/webauthn/registration` (bắt đầu), `POST /me/mfa/webauthn/registration/confirm`
`{name, credential}`, `PATCH /me/mfa/webauthn/{id}` (đổi tên), `DELETE /me/mfa/webauthn/{id}`. Thêm hoặc gỡ khoá cần **mật khẩu hiện tại**, cộng một
yếu tố thứ hai nếu tài khoản đã có (như `DisableMfa` đang đòi mã). Mọi thay đổi đi qua `kernel.Change`, có audit; xoá khoá cuối cùng thì xoá cả mã khôi phục
nếu cũng không còn TOTP.

**D7. Tenant bắt buộc MFA mà người dùng chưa có yếu tố nào** (`mfaSetupRequired`): thêm
`POST /auth/mfa/webauthn/setup/options` và `/confirm` dùng challenge `setup` hiện có, hoàn tất đăng nhập và trả mã khôi phục một lần, song song với
đường TOTP.

**D8. RP ID và origin.** Khoá gắn với RP ID; đổi RP ID là mất mọi khoá. Hai khoá cấu hình mới: `WEBAUTHN_RP_ID` (mặc định: host của
`PublicAppURL`) và `WEBAUTHN_ORIGINS` (danh sách origin chấp nhận, mặc định: origin của `PublicAppURL`), cấp **người vận hành** (đọc từ môi trường
lúc khởi động, như các khoá `LevelOperator`). Sản phẩm có tên miền riêng theo tenant đặt RP ID là miền cha (mọi subdomain dùng chung) và liệt kê origin.
Xem Q3.

**D9. Chính sách tenant:** khoá tenant `auth.webauthnEnabled` (bool, mặc định `true`) để một tenant tắt được. Ở pha này **không** có "bắt buộc phishing-resistant".

**D10. Xác nhận lại cho thao tác nhạy cảm** (xoá workspace, tắt MFA, tạo lại mã khôi phục, gỡ khoá): hiện là mật khẩu + `mfaCode`. Người chỉ có
WebAuthn không gõ được mã. Pha 1: ô `mfaCode` nhận **mã khôi phục**; pha 2: thao tác xác nhận lại bằng WebAuthn (`/me/mfa/webauthn/assertion` cấp
token dùng một lần kèm theo yêu cầu). Xem Q5.

**D11. Admin.** `ResetMfa` xoá cả khoá WebAuthn (giữ bảo vệ chủ workspace). Hiển thị số khoá ở `GET /me/mfa`; admin không xem được khoá của người khác.

## 4. Bề mặt API (đều là cộng thêm, bản `1.x` minor)

| Đường dẫn | Truy cập | Việc |
|---|---|---|
| `POST /auth/login/webauthn/options`, `/auth/login/webauthn` | công khai (cần `mfaToken`) | bước hai bằng khoá |
| `POST /auth/mfa/webauthn/setup/options`, `/confirm` | công khai (cần `mfaToken` loại setup) | đăng ký khi tenant bắt buộc |
| `GET /me/mfa` (thêm trường), `POST /me/mfa/webauthn/registration[/confirm]`, `PATCH`/`DELETE /me/mfa/webauthn/{id}` | đã đăng nhập | quản lý khoá |

Trường mới trong response cũ (`mfaMethods`, `webauthn`) là tương thích theo `compatibility.md` mục 3; golden `api.golden.json` và `routes.golden` cập nhật cùng PR.
Mã lỗi mới trong `errcode`: `webauthn_invalid`, `webauthn_not_enrolled`, `webauthn_limit`, `webauthn_disabled`.

## 5. Bảo mật

- **Challenge** ngẫu nhiên 32 byte, dùng một lần, hạn 5 phút; xoá khi dùng (chống phát lại). **Origin và RP ID** do thư viện kiểm với cấu hình, không lấy từ client.
- **User verification:** `preferred` cho yếu tố thứ hai (đã có mật khẩu); `required` khi sau này làm không mật khẩu.
- **Nhân bản thiết bị:** từ chối khi `sign_count` đã khác 0 mà không tăng; passkey đồng bộ thường giữ 0 nên không áp luật này khi cả hai bằng 0. Ghi log và audit.
- **`credential_id` duy nhất toàn bảng** để một khoá không thuộc hai tài khoản; tối đa 10 khoá/tài khoản; giới hạn tần suất của `/auth/login/*` áp dụng như hiện nay.
- **Liệt kê tài khoản:** các endpoint công khai đều cần `mfaToken` hợp lệ, trả cùng lỗi cho mọi thất bại.
- **Audit** cho thêm, đổi tên, gỡ khoá và đăng nhập bằng khoá (qua `kernel.Change`); không bao giờ ghi khoá công khai thô.
- **Khôi phục khi mất khoá:** mã khôi phục, hoặc admin `ResetMfa`. Khuyến nghị giao diện bắt đăng ký ít nhất hai khoá hoặc một khoá cộng mã khôi phục.

## 6. Kiểm thử

- Một **authenticator phần mềm** trong test (tạo cặp khoá ES256, dựng `attestationObject` loại `none` và `authenticatorData` ký bằng CBOR) để chạy cả vòng
  đăng ký, đăng nhập, sai challenge, sai origin, sai RP ID, sign count lùi, phát lại, hết hạn, quá 5 lần, khoá của người khác. Không cần trình duyệt.
- Test tích hợp qua HTTP với Postgres (đăng nhập hai bước với khoá, tenant bắt buộc MFA, `ResetMfa`, HTTP Basic vẫn bị từ chối, xác nhận lại bằng mã khôi phục).
- Test migration (lên, xuống, chép khoá thử sai).
- **Không thể kiểm trong môi trường này:** trình duyệt và khoá thật. Phần giao diện (platform-ui: đăng ký, danh sách khoá, bước hai khi đăng nhập bằng
  `navigator.credentials`) bàn giao cho bạn thử trên trình duyệt, theo quy ước kiểm giao diện của dự án.

## 7. Kế hoạch theo PR (mỗi PR xanh CI và độc lập)

1. **Lược đồ và `identity`**: migration (2 bảng ceremony/credential, `meta_mfa_guard`), `SecondFactors`, `MFAEnabled` mới, mã khôi phục tách khỏi TOTP, test.
2. **`pkg/auth/webauthn`**: giao diện `Ceremony`, bản bọc thư viện, authenticator phần mềm cho test, cấu hình RP ID và origin.
3. **Quản lý khoá** (`/me/mfa/webauthn/*`, `GET /me/mfa`), audit, golden.
4. **Đăng nhập bằng khoá** (`/auth/login/webauthn*`, `mfaMethods`), `ResetMfa`, HTTP Basic.
5. **Đường `mfaSetupRequired` bằng khoá** và mã khôi phục nhận ở bước xác nhận lại.
6. Tài liệu (`06-runtime`, `compatibility.md` thêm gói tầng 2, `CHANGELOG`), cập nhật kiểu của platform-ui; bản phát hành `1.x`. **Đã làm** (tài liệu và CHANGELOG
   1.1.0); kiểu của platform-ui sinh bằng `pnpm generate:types` khi chạy backend, do chủ dự án làm theo quy ước giao diện.

Ghi chú khi làm khác bản thiết kế: khoá tenant `auth.webauthnEnabled` vào PR 4; HTTP Basic không đổi (nó đã từ chối tài khoản có yếu tố thứ hai qua
`MFAEnabled`, nay tính cả khoá); `ResetMfa` xoá cả khoá nhờ `DisableMFA`; xác nhận lại của người chỉ có khoá dùng mã khôi phục (pha 1), pha 2 (xác nhận
bằng WebAuthn) làm sau đó (2026-12-14): `/me/mfa/webauthn/assertion[/options]` cấp token `wap_…` dùng một lần, 2 phút, được `VerifyMFA` nhận ở mọi chỗ đòi mã.

## 8. Tương thích

Mọi thứ cộng thêm: không đổi chữ ký Go tầng 1 (hàm mới ở `identity`; `MFAEnabled` giữ chữ ký, mở rộng nghĩa), không đổi trường cũ. Migration chỉ thêm
bảng và chuyển cột khoá thử sai (có đường xuống). Gói `pkg/auth/webauthn` mới ở tầng 2. Người dùng đang dùng TOTP không đổi gì.

## 9. Để sau (ngoài đợt này)

Đăng nhập không mật khẩu bằng passkey; xác nhận lại bằng WebAuthn cho mọi thao tác nhạy cảm; chính sách tenant "bắt buộc yếu tố chống lừa đảo"; danh sách
cho phép AAGUID và attestation; quản lý khoá của người khác bởi admin.

Tình trạng 2026-12-15: đăng nhập không mật khẩu (roadmap 131), xác nhận lại bằng khoá (metap #172) và danh sách cho phép AAGUID (#185) đã làm. Còn để sau:
chính sách "bắt buộc yếu tố chống lừa đảo", attestation, admin quản lý khoá của người khác.

## 10. Câu hỏi cần quyết

| # | Câu hỏi | Đề xuất |
|---|---|---|
| Q1 | Đợt này chỉ làm yếu tố thứ hai (D1), hay làm luôn đăng nhập không mật khẩu? | Chỉ yếu tố thứ hai; không mật khẩu để sau. |
| Q2 | Chấp nhận phụ thuộc `go-webauthn/webauthn` còn `v0.x`, bọc sau giao diện, gói ở tầng 2? | Chấp nhận. Tự viết xác minh là rủi ro lớn hơn. |
| Q3 | RP ID mặc định là host của `PublicAppURL`; sản phẩm nhiều tenant theo tên miền riêng đặt miền cha. Đủ cho các sản phẩm hiện tại? | Đủ; ghi rõ "đổi RP ID là mất khoá" trong tài liệu triển khai. |
| Q4 | Khoá thử sai: bảng chung `meta_mfa_guard` (migration chép cột cũ) hay giữ hàng TOTP và thêm khoá riêng cho WebAuthn? | Bảng chung: một chỗ khoá cho mọi yếu tố, bảng TOTP chỉ còn TOTP. |
| Q5 | Xác nhận lại cho người chỉ có WebAuthn: pha 1 nhận mã khôi phục (không cần thêm API), pha 2 xác nhận bằng khoá? | Đúng như vậy; pha 2 làm sau. |
| Q6 | `userVerification = preferred` cho bước hai? | `preferred`. |
| Q7 | Cho tenant admin tắt (`auth.webauthnEnabled`) nhưng chưa cho "bắt buộc chống lừa đảo"? | Đúng; bắt buộc để pha sau. |
