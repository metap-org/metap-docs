# Ghi chú nền tảng metap (lưu từ CLAUDE.md, 2026-12-11)

Các ghi chú theo tính năng dưới đây từng nằm trong `CLAUDE.md` của repo `metap`. Chúng mô tả hành vi và lịch sử
từng tính năng (có ngày, roadmap, migration); chỉ những **bất biến** cần nhớ khi viết mã còn ở `CLAUDE.md`. Nội dung giữ
nguyên văn tiếng Anh, đúng thời điểm ghi trong từng mục: tên đã đổi sau đó (xem mục "Package layout" trong `CLAUDE.md`)
có thể còn là tên cũ. Nguồn sự thật là mã và test.

- **Tenant credentials: many named ones, two homes (2026-11-21).** A tenant keeps any number of credentials
  (`metadata.tenant_credentials`: id, name, kind `authorization`|`secret`, where it lives; no value) and other features link to one
  by id — a cron webhook's `targetConfig.credentialId` (validated on create/update; `cron.ReferencedCredentials` also feeds the
  tab's "used by", and a credential in use cannot be removed: 409 `record_referenced`). The value lives under
  `secrets.TenantCredentialRef(tenant, id)` — derived from the row, never typed, so a job can only ever reach its own tenant's
  credential. `secrets.Manager` is the deployment's `secrets.SecretStore`: reads look in the metap database first
  (`metadata.tenant_secrets`, AES-256-GCM, the reference as authenticated data; keys from
  `SECRETS_ENCRYPTION_KEYS="id:base64[,old...]"`, first is active, so rotation = new key first) and then in the external manager
  (Vault/AWS/GCP, else the read-only environment). The Credentials tab (`/admin/credentials*`, `admin.CredentialsService`)
  chooses a home per credential (`database` or `external`), keeps one copy, values are write-only (moving needs the value again),
  and the audit trail never holds one. The legacy `authorizationFromSecret` flag (config key `cron.webhookAuthorization`) still
  works for existing jobs. Kinds: `authorization` (a header value), `secret` (opaque) and `userpass` (username shown from the row,
  password write-only; both are stored as one value `secrets.EncodeUserPass` — a reserved `userpass:` prefix no other kind may use —
  and a webhook sends it as HTTP Basic via `secrets.AuthorizationFromCredential`; a new username keeps the password). Every binary that reads tenant secrets (cron-scheduler too) builds the Manager, or it would not see the
  database copy.
- A service calling a sibling uses `pkg/recordclient` (a `action.Backend` + `action.Invoker` over REST, forwarding
  the caller's token); `cmd/cron-scheduler` reaches its target the same way (`CRON_TARGET_URL`).
- An entity whose records live elsewhere (a read model) is `app.Options.ExternalEntities`: registered and served like the
  rest, never reconciled, every call going to its own backend (`action.RouteBackends`).
- `GET /api/{entity}` takes `limit`, `sort` (one field), `cursor`/`offset`, `withTotal`, `search`, `listView`, `field=value`
  (list-view filters), `jql` (anything nested/ranged: AND/OR/NOT, comparisons, IN, IS EMPTY, ORDER BY), `ids`, `fields` (trim
  `data`; unknown name = 400) and `expand` (2026-12-11: up to 5 reference fields, `RefField` or `RefersTo`, of an entity this
  service serves; each resolved in batches of 200 through `GetMany` with the caller's own rights into `record.expanded`, null when
  gone or unreadable, an entity the caller may not read at all included; another field = 400; `pkg/web/records_expand.go`). The generic
  routes are in `/metadata/openapi.json` (`pkg/metadata/openapi_entity.go`). Conventions: `docs/architectures/08-cross-cutting`
  "Quy ước REST" in `../metap-docs`.

- **Roles scoped to a resource set (2026-11-18, roadmap 115 M1).** `user_roles` stays the tenant-wide role; a row in
  `metadata.role_assignments` (migration 0045) gives a role only inside one scope — "analyst on zone Z". An entity declares
  which scopes its records belong to with `EntityDefinition.Scopes` (`metadata.Scope("zone", "zoneId")`, `ScopeIn` for a list
  field, `ScopeSelf` when the entity IS the scope); an entity with no binding for a type is never reached by a role scoped to
  that type. `RequestContext.ScopedRoles` is loaded with the roles on every request (never cached); `Roles` and `IsAdmin()`
  still mean tenant-wide only, so a scoped `admin` is not a tenant admin. **The rule that keeps it safe** (`pkg/permission/scope.go`):
  access is the OR of *role groups* — the tenant-wide group plus one per distinct role set scoped assignments produce — and a
  record is reachable iff some group allows the action on the entity, covers the record, and passes the record-level policies
  under THAT group's roles alone. Never evaluate policies with the union of every role a user holds anywhere: a role granted on
  zone A would leak onto zone B (`TestScopedRoleDoesNotLeakAcrossScopes`). Use `snapshot.CanAccessRecord` (not
  `CanPerformRecordCondition`) for any per-record check, `PlanAccess` + `query.WithAccessPlan` for lists and aggregates,
  `CanCreateInScope` for create; each falls back to the old behaviour when the caller has no scoped roles. Admin API:
  `AssignRole`/`RevokeRole` with `scope_type`+`scope_id`, `ListScopeMembers`. Limitation: deny policies are evaluated per group, so a deny gated to a role the user holds on scope A does
  not apply on scope B.

- **API keys and service accounts (2026-11-19, roadmap 115 M5).** A service account is a password-less member
  (`identity.ServiceAccountProvider`, hidden from `ListMembers`, listed by `ListServiceAccounts`); an API key
  (`metadata.api_keys`, migration 0046, only the SHA-256 hash stored, `mk_` prefix) authenticates AS its member, so it
  has exactly that member's roles. `web.authenticate` branches on
  `identity.IsAPIKey(token)` to `authctx's API-key resolution`, which treats the key as a session issued at its
  creation: disabling the member or "revoke sessions" kills its keys at once, revoke/expiry are checked in SQL. A key
  carries no OAuth scope. Admin API on `UserAdminService`: `CreateServiceAccount`, `ListServiceAccounts`,
  `CreateApiKey` (token returned once), `ListApiKeys`, `RevokeApiKey`. A tenant caps key lifetime with `auth.apiKeyMaxLifetimeDays` (Tenant tier, 0 = no cap; with a cap a key must expire within it, checked in `CreateApiKey`). Not built yet:
  per-key scopes.

- **Two-factor authentication, TOTP (2026-11-19, roadmap 115 M3).** One factor per *identity* (a person in several tenants has one),
  `metadata.mfa_factors`/`mfa_recovery_codes`/`mfa_challenges` (migration 0047, `pkg/auth/identity/mfa.go`, RFC 6238 over stdlib, ±1 step,
  a matched step is recorded so a code is single use; 10 recovery codes stored hashed, one use each). `/auth/login` calls `mfaGate`
  after the password and tenant are settled: an enrolled person gets `{mfaRequired, mfaToken}` and posts the code to `/auth/login/mfa`
  (5 wrong tries kill the 5-minute challenge); a tenant with `auth.requireMfa` (Tenant-tier bool) and a person without a factor gets
  `{mfaSetupRequired, mfaToken}` and enrols through `/auth/mfa/setup` + `/auth/mfa/setup/confirm`, which also finishes the sign-in and
  returns the recovery codes once. **Any password-only path must refuse an enrolled identity** — `identity.VerifyCredentials` (HTTP Basic and
  what is built on it) returns nil for one; a script uses an API key. Account API on `AccountService` (`GetMfaStatus`, `BeginMfaEnrollment`,
  `ConfirmMfaEnrollment`, `DisableMfa`/`RegenerateRecoveryCodes` need a current or recovery code) and `UserAdminService.ResetMfa` (same
  shared-identity guard as `ResetPassword`). **The TOTP secret is sealed at rest (2026-12-10):** with `SECRETS_ENCRYPTION_KEYS` set, `app.Run` calls `identity.UseMFASecretSealer` and the `meta_mfa_factors.secret` column holds `v1:<keyId>:<base64>` (AES-256-GCM, bound to `mfa:<account id>`); a plain secret stored earlier keeps working and is sealed at the account's next verified code; a sealed secret with no key refuses to open (the sign-in fails, nothing falls back to plain). WebAuthn is built (2026-12-14, roadmap 130: keys as a second factor, `pkg/auth/webauthn`, tier 2). Not built: MFA for the OIDC/OAuth2
  provider logins (the IdP is the second factor there), a per-tenant enrolment grace period.

- **`tenant_id` is gone from the database (2026-11-30, roadmap 128 P3, migration 0064).** A database holds one tenant, so the platform tables in
  `metadata` (users, roles, policies, sessions, audit, cron, oauth, ... except `low_code_*`, `lowcode_*`, `reconciler_entity_*` and `control.*`) and every entity
  table have no `tenant_id` column, and no key or index names one: users are unique by `lower(email)`, `user_roles` by `(user_id, role)`, `tenant_configs`
  by `(key)`, and there is **one audit chain per database** (`audit_chain_heads` is a singleton row; `metadata.audit_entry_hash` no longer takes a tenant, and
  0064 re-chains existing rows in time order). 0064 fails on a database that still holds several tenants (a unique key would repeat): split it first.
  The tenant is still a **routing key**, never stored: `RequestContext.TenantID` (the token's claim) picks the database through `tenancy.Router`, and Go
  functions keep their `tenantID` parameters (often unused now). What a row cannot tell you comes from the request: `tenantctx.From(ctx)` is the
  `X-Tenant-ID` header, else `State.DefaultTenant` (`app.Options.DefaultTenant` or `DEFAULT_TENANT_ID`); sign-in, MFA, invitations, SSO, OAuth2 and API-key
  resolution read it, and `cron-scheduler` takes `DEFAULT_TENANT_ID` for a job's webhook credentials. A single-database product sets `DefaultTenant` to its one
  constant (waap: `model.SingleTenantID`). Removed with it: schema-per-tenant cloning (`CreateTenantSchema`, `ProvisionSchemaTenant`, `dev-tools
  provision-tenant ... schema`). **`scope.Scope` carries no tenant (roadmap 128 P4):** `scope.All()` is the one valid starting scope (the zero Scope is still refused), `Plan(columns)` adds no tenant clause, `ScopeFromPlan(plan, bindings)` and `virtual.Memory.Add(dims, rec)` lost their tenant argument, and waap's ClickHouse `security_events` has no `tenant_id` (a-api's read token still carries a `tenantId` claim, set from `ReadTokens.Tenant`). **Not done (as of that date; later removed or still open as noted in the 2026-12-03/04 entry below):** the token claim, `RequestContext.TenantID` and the rule-set contract still carry the routing key.

- **Splitting a shared database for 0064 (2026-12-01).** A pre-0064 database holding several tenants fails 0064 on purpose (a key that was
  per tenant is now database-wide). `dev-tools list-tenants` shows the tenant ids in `DATABASE_URL`'s database; on a COPY of it,
  `dev-tools keep-tenant <tenantId> [--apply]` (`pkg/tenancy/split`) deletes every other tenant's rows from each table with a `tenant_id`
  (foreign-key order worked out by retrying, one transaction, no `--apply` = counted then rolled back; nil-tenant rows go too; `control.*`,
  `low_code_*`, `lowcode_*`, `reconciler_entity_*` untouched). Guide: `docs/guides/03-tach-db-nhieu-tenant.md` in `../metap-docs`.

- **A tenant's database holds no other layer's tables (2026-12-03/04, migrations 0066-0068, roadmap 128 P4).** **No fleet-wide config tier in the database (0069, 2026-12-04):** `meta_platform_configs` and `/platform/config*` are gone. A database holds one tenant, so a stored "platform" tier was only a second per-database tier. What every tenant shares is the operator's, read from the environment at start (`config.SnapshotFromEnv`, `KeyDef.Env`): `RATE_LIMIT_PER_MS`, `RATE_LIMIT_BURST`, `AUTH_RATE_LIMIT_PER_MS`, `AUTH_RATE_LIMIT_BURST`, `AUTH_SESSION_ABSOLUTE_MAX_SECONDS` (an invalid value stops the start, naming the variable; no hot update). `config.LevelPlatformGlobal` is gone, those keys are `LevelOperator`; a Tenant key's fleet default is its declared one, and the tenant's own override is in `meta_tenant_configs` (name kept). A tenant admin gets 403 `config_key_not_writable` on an operator key. **metap keeps no tenant registry (0068, hướng A):** `meta_tenants` and `meta_tenant_hostnames` are gone. Which database a tenant lives in is `app.Options.Registry` (a `tenancy.TenantRegistry`, optionally also `tenancy.TenantLister` so the audit drain and `BOOTSTRAP_TENANT_IDS=all` visit every tenant); with none, every tenant id resolves to the one database. What a service asks its tenancy service about its own workspace is `app.Options.Lifecycle` (`tenancy.WorkspaceLifecycle`: `RequestDeletion`, `CancelDeletion`, `Name`, `TenantForHostname`); nil is `tenancy.NoLifecycle`, so `/admin/owner/delete` answers 501 `not_supported` and `/public/config` serves the fleet defaults. `tenancy.PostgresTenantRegistry`, `ProvisionDedicatedDbTenant`, `SetTenantHostname`, the cron-scheduler's tenant purge sweep and `dev-tools provision-tenant`/`set-tenant-hostname` were removed (tenant-manager's job); `tenancy.MemoryRegistry`/`MemoryLifecycle` are the in-memory doubles for tests. `../tenant-manager` implements it: `lifecycle.Handler` (`/lifecycle`, shared `LIFECYCLE_SECRET`) and `lifecycle.Client`, the `tenancy.WorkspaceLifecycle` a product plugs into `app.Options.Lifecycle`; a single-database product (waap) wires none. Pending signups (`meta_signups`, migration 0067) are tenant-manager's own table `tm.tm_signups`; `identity.CreateSignup/ConsumeSignup/RestoreSignup/PurgeSignups` are gone (`identity.NormalizeEmail` stays). The low-code tables (`meta_low_code_*`,
  `meta_lowcode_impersonation_sessions`) and the reconciler's fleet queue (`meta_reconciler_entity_deployments`) are dropped: nothing in this repo
  reads them, they belong to `../metap-lowcode` (archived, still on the old schema names), which must ship its own tables when
  it comes back. `migrations/baseline/baseline.sql` was regenerated. **`PlatformTenantID` and the platform-admin gate are gone (2026-12-04):** `access.PlatformAdmin`, `web.AccessGroups().PlatformAdmin`, `web.PlatformAdmin`/`RequirePlatformAdmin`, `kernel.Deps.PlatformAdmin`, `LabelPlatformAdmin`, `tenancy.PlatformTenantID` and `dev-tools bootstrap-platform-admin` were removed: nothing in metap or a downstream repo used the gate once `/platform/*` left. `platform_admin` is only a role name a tenancy service checks on its own actions (`access.RolePlatformAdmin` stays so an IdP group can never map to it, and `rolestore` still creates it as a built-in in the nil tenant for tenant-manager); it opens no route here (`TestThePlatformRoleDoesNotOpenTheTenantAdminGate`). Nothing is left in every database that is not the tenant's own.

- **Login sessions (2026-11-19, roadmap 115 M4).** Every sign-in (`startSessionWith`: login, MFA step, signup, invitation, password change)
  inserts a row in `metadata.sessions` (migration 0049: identity, member, tenant, created/last-seen/expires, `RemoteAddr` ip, user agent) and mints a
  token carrying its id as the `sid` claim (`MintSessionJWT`, `jwks.MintSessionWithSigner`, `State.MintSessionToken`; `AccessClaims.SessionID`).
  `authctx's `ApplySessionClaim`` runs in `web.authenticate`: a revoked **or missing** session row is
  `ErrSessionRevoked` (401 `session_revoked`) whatever the token's `exp`, and `RequestContext.SessionID` is set; last-seen is written at most once a
  minute. A token with no `sid` (API key, OAuth2, service token, `dev-tools mint-token`) is not a session and is untouched. `/auth/me` renewal and
  `/auth/token` re-mint with the same sid (renewal also moves `expires_at`); `/auth/logout` now revokes the session server-side, so a copied token
  dies. API on `AccountService`: `ListMySessions` (all tenants, current one flagged), `RevokeMySession` (own only; another person's id is a 404),
  `RevokeOtherSessions`. The older "revoke all" (`sessions_revoked_at`, used on
  password change/disable) still applies on top. **Concurrent sessions are capped per tenant (2026-12-10):** `auth.maxConcurrentSessions` (Tenant tier, 0 = no cap, max 1000); `identity.CreateSession` revokes the account's oldest live sessions beyond it in the same call (`NewSession.MaxActive`, read by `signin.Issue`), the new one never the one revoked, so the cap can briefly be exceeded by two sign-ins racing. Not built: an admin view of a member's sessions, geo-IP/device
  names, notifying the person of a new sign-in.

- **Permissions that belong to no entity (2026-11-20, roadmap 115 M6).** A product declares a virtual resource from an `init()`
  (`permission.DeclareResource(Resource{Name: "waf.requestdata", Actions: [...]})`; panics on a bad or duplicate name) with its
  own free-form action names. Policies for it live in the same table under the entity key `resource:<name>` (`ResourceKey`), so
  they never collide with an entity; `SetRolePermissions` accepts such a grant only when `ValidResourceGrant(key, action)` (declared
  resource, declared action), and `ListPermissionResources` (`GET /admin/permission-resources`) tells an admin UI what can be granted.
  Enforce with `PermissionService.CheckResource(ctx, rc, name, action)` (`CheckResourceIn` adds a `ScopeRef` for roles scoped to a
  resource set). Same order as entity checks: OAuth scope first (`resource:*`, `resource:<name>:*`, `resource:<name>:<action>`
  tokens — an empty scope grants nothing), then the admin bypass, then policies; deny by default; an undeclared resource/action is
  an error, not a quiet deny. Not built: record-level conditions on a resource.

- **Tamper-evident audit, search and export (2026-11-20, roadmap 115 M9).** Every entry of `metadata.audit_trail_entries` carries `seq`
  (per tenant, from 1), `prev_hash` and `hash`; `audit.PostgresStore.Record` writes in its own transaction under a `FOR UPDATE` lock on the
  tenant's row in `metadata.audit_chain_heads`, so one tenant's chain is strictly sequential and tenants never wait for each other.
  `metadata.audit_entry_hash(...)` (migration 0050) is the single definition of the hash — writer and `VerifyChain` both call it, never
  recompute it in Go (jsonb text, UTC microseconds). Rows from before the chain have `seq` NULL and are outside it. `VerifyChain` reports
  the first bad position (`gap`, `prev_hash`, `hash`, `head`); it is tamper-*evident* only — whoever owns the database can rewrite chain and
  head, so keep `headHash` somewhere they cannot. Read side: `Store.Search` (tenant-wide, by actor/entity/record/actions/time),
  `AuditAdminService.SearchAudit`/`VerifyAuditChain` (admin), REST `GET /admin/audit/export`
  (csv|json, same filters, streams every page). Never add pruning to this table.

- **SCIM 2.0 user provisioning (2026-11-20, roadmap 115 M12).** `/scim/v2` (`web.SCIMHandler`, `pkg/web/scim.go`, mounted on the token issuer) is a
  REST skin over `UserAdminService`, called in-process with the caller authenticated by the same `web.authenticate` every route uses — so authentication (an API
  key of an admin service account), the admin check, last-admin guards, invitations and audit are the admin API's own; never reimplement a
  rule in the SCIM layer. Users only: list (`filter=userName eq "..."`), get, create (= invite by email), PUT/PATCH (`active` bool or "True"/"False",
  `displayName`, `name.formatted`; `userName` immutable), delete; plus ServiceProviderConfig/ResourceTypes/Schemas. **Groups (2026-12-12):** `/scim/v2/Groups` are the tenant-wide roles (id = the role's id, `displayName` = its name and immutable, members = holders; `GET`/`POST`/`PUT`/`PATCH`/`DELETE`; membership through `users.AssignRole/RevokeRole`, create/delete through `roles.Create/Delete`; roles scoped to a resource set are not groups). Not built: bulk,
  other filters.

- **Support access (2026-11-20, roadmap 115 M10).** A tenant admin grants the vendor time-boxed access (`GrantSupportAccess{reason, role, hours}`;
  reason required, role must exist in the tenant, 1-168 h, default 24; `metadata.support_grants`, migration 0051). A platform admin then calls
  `StartSupportSession{tenantId}` under the tenant's newest active grant: it creates a service account `Support: <email>` in the tenant holding exactly the
  granted role plus an API key that expires with the grant and at most 8 h after issue (`identity.SupportSessionMaxHours`) — no new auth path, so
  everything support does is attributed to that member in the audit trail and the tenant sees it in its service-account list. `RevokeSupportGrant` revokes
  every key and removes every session member at once; `ListSupportGrants` also sweeps members of lapsed grants. Grant, revoke and session start are audited
  under `metadata.support_grants` (the start under the support person's id). API: `SupportAccessService`. Not built: tenant-side approval before each session, notifying the tenant by email, per-session reason.

- **Tenant owner and recovery (2026-11-20, roadmap 115 M8).** `metadata.users.is_owner` (migration 0052, one per tenant by partial unique index) marks the
  owner, assigned lazily to the oldest active admin the first time anything asks (`identityDeps.ensureOwner`; no backfill). Other admins cannot disable, remove,
  demote, reset the password or MFA of the owner (`guardOwner`, 403 `owner_protected`; the last-admin check still comes first). `OwnerService`: `GetOwnerStatus`,
  `TransferOwnership` (owner only, to an active admin), `CancelOwnerRecovery` (any admin), and for platform admins `RequestOwnerRecovery{tenantId,
  newOwnerMemberId, reason}` / `CompleteOwnerRecovery`: a recovery emails every tenant admin, waits `identity.OwnerRecoveryWait` (72 h) and only then can complete,
  making the new owner an admin; one pending recovery per tenant. Owner changes are audited under `metadata.tenant_owner`.isOwner`. The owner is also what M7's "SSO enforced" keeps a
  password-login escape hatch for.

- **Single sign-on over OIDC (2026-11-20, roadmap 115 M7).** The Go port had the OIDC library (`pkg/tenantauth`) but no login routes; now: `GET /auth/sso/discover?email=`
  (routes an address to a tenant only when exactly one tenant claims its domain — domains are not verified, so the callback's `EmailAllowed` check is the real safeguard),
  `GET /auth/sso/start?tenant=` (PKCE + nonce, state in `metadata.sso_states`, migration 0053, single use, 10 min) and `GET /auth/sso/callback` (verifies the id_token,
  finds the member by IdP subject, else ties an existing member with that address to the subject, else provisions one with the config's `DefaultRole`, then
  `issueSession` + redirect to `PostLoginRedirect`, which must be on the service's own origin — enforced at save time and again at the callback via `SameOrigin`; redirects go through `redirectTo`, not `http.Redirect`, because every target is server-validated and Semgrep's open-redirect rule fires on any request-passing redirect). No MFA step after SSO: the IdP is the second factor. Needs `PublicAppURL` (the callback is
  `PublicAppURL + /auth/sso/callback`); `startSessionWith` was split into `issueSession` (cookies) so the redirect flow reuses it. A tenant's settings are the `oidc` row of
  `tenant_auth_configs` (`OidcConfig` gained `EmailDomains`, `DefaultRole`, `Enforced`); the client secret lives in the SecretStore under
  `secrets.TenantSecretRef(tenant, "sso.clientSecret")` and is never returned (`has_client_secret` only). `SsoAdminService` (tenant admin): `GetSsoConfig`, `SetSsoConfig`
  (https issuer, reachable OIDC discovery checked at save time, default role never admin), `DeleteSsoConfig`.
  **Enforced SSO** (`Enforced` — only the tenant owner may switch it on) makes `/auth/login` answers 403 `sso_required` for every member but the
  owner, who keeps password sign-in as the way back (M8); deleting the config restores passwords. Not built: SAML, signing the IdP's `email_verified` claim into the
  check, group/role mapping from IdP claims, enforcing SSO on invitation acceptance and password reset, domain verification. `secrets.MemoryStore` is the in-process
  SecretStore for tests and single-process development.

- **Virtual entities over a store metap does not own (2026-11-30, roadmap 127).** An entity whose records live in Mongo, ClickHouse or
  another service is declared in code and served by `pkg/virtual`: `virtual.Declare(def, repo, access)` then `virtual.New(perms, entities...)`
  gives a `action.Backend` (register it as an `app.ExternalEntity`). You write only a `virtual.Repository` (`Find`/`FindOne`/`Aggregate`,
  each given a mandatory `scope.Scope`) and optionally a `virtual.Writer`; `virtualtest.Run` is the conformance suite every store passes.
  The adapter does what `PlanList` does for Postgres (unknown filter 400, limit cap, sort fallback, capability not supported 400
  `unsupported_query`) and refuses a scope that is not valid. Access is explicit: `AccessByEntity` (the RBAC matrix, scoped roles through
  `ScopeFromPlan`, closed when roles span several scope types), `AccessByRoles`, `AccessByResource` (read only), `AccessAny`. No record- or
  field-level policy applies. Writes go to the store first, then audit and `<entity>.record.*` to the outbox in a separate transaction
  (`Journal`, `PgJournal`): not atomic, a journal failure is logged and the write stands. `Declare` refuses a workflow, unique constraints,
  audit and reference fields. First consumer: `waf.security_events` in waap.

- **One account per tenant (2026-11-30, roadmap 128 P2, 2-3 of 3, migrations 0062-0063).** `metadata.users` is the account: it keeps `password_hash`, `failed_logins`, `locked_until`, `sessions_revoked_at`; `metadata.identities` and `users.identity_id` are gone (0063); the dependent tables' `identity_id` column is `user_id` (it still holds the account id), and the Go names that said "identity" for the account are renamed (2026-11-30): `identity.Identity` -> `identity.Account`, `IdentityID` -> `AccountID`, `FindIdentityByID/ByEmail` -> `FindAccountByID/ByEmail`, `IdentityTenants` -> `AccountTenants`, `IdentityOf` -> `AccountOf` (the package stays `identity`, and `IdentityDB`/`IdentityConfig`/SAML `IdentityProvider` are unrelated names). The same address in two tenants is two accounts with independent passwords, second factors and sessions; 0062 gave each existing membership a copy of the credential. In `pkg/auth/identity` an "identity id" IS the account id (`users.id`): `mfa_*`, `sessions`, `invitations` and `password_resets` reference `users(id)` through `user_id`. `Authenticate(ctx, db, email, password, tenant, now)` takes the tenant (login passes the request's, an invitation its own): with it only that tenant's account is tried, without it the accounts of that address are tried most recently used first and the one whose password fits wins. `Memberships` is the account itself; the "shared identity" guards on resetting a password or MFA and `User.sharedIdentity` are removed. Uniqueness is `(tenant_id, lower(email))` among live rows, `lower(email)` alone once `tenant_id` goes.

- **What a tenancy service uses from metap (2026-11-30, roadmap 128 step 4).** `workspace.CreateFirstAdmin(ctx, db, tenant, identity.NewMember{...})` (`pkg/auth/workspace`) is the one definition of "first account of a workspace" (member, built-in roles, admin role, owner): a tenancy service provisioning a tenant's own database calls it (pass a transaction to make it atomic). `tenancy.NewRouterForRegistry(shared, registry, secrets)` builds a `Router` over any `TenantRegistry`. `/auth/login` takes the tenant from the body's `tenantId`, else from an `X-Tenant-ID` header a front proxy set after resolving the host; the header grants nothing the body could not.

## Backend history, in one paragraph

metap's backend was TypeScript (Fastify + Zod + Drizzle), then Rust (axum + sqlx, 2026-08-07 to 2026-10-30), and is **Go only** since
2026-10-30. The Go module is `github.com/metap-org/metap` at the repo root (since 2026-11-07): library packages in `pkg/`, binaries in
`cmd/`, private code in `internal/`, SQL migrations embedded from `migrations/` (`migrations.FS`). Every `crates/`, `Cargo.toml`, `cargo`,
`go/...`, `metap-*` crate, GraphQL or gRPC mention in `../metap-docs` is history; read a crate name through the package map below. The full
account is in the `metap-docs` git history.
Commands, from the repo root: `go build ./...`, `go vet ./...`, `go test ./...` (unit), `go test -tags integration ./...` (needs
Postgres/Redis, see "Go conventions"), `gofmt -l .`, `golangci-lint run ./...`. Sibling repos that were built on the Rust crates (decided 2026-12-05):
`../metap-lowcode` is archived (its Go code imports packages that no longer exist and is built around tenants; not ported), `../metap-demo-crm`
and `../metap-demo-jira` are dropped (jira decided 2026-12-08). Use `../waap` as the one real downstream app.

- **Package groups after the 2026-11-23 merge.** Everything that runs work on a schedule or an event is under `pkg/jobs/`: `jobs/cron` (job and run records, schedule math, claims, retries, Steps runs — formerly `pkg/cron`) and `jobs/scheduler` (ticker, executor, trigger listener, webhook/email/workflow targets, housekeeping loops — formerly `pkg/cronscheduler`; imports `cron`, never the reverse); the binary stays `cmd/cron-scheduler`. The YAML configuration file loader is `pkg/config`'s `file.go` (`config.LoadFileFromEnv`, `ParseFile`, `LoadFile`, `FilePathVar`; formerly `pkg/configfile`, same behavior); the tiered database-backed configuration is the rest of that package. Any older `pkg/cron`, `pkg/cronscheduler` or `pkg/configfile` path in this file or in `../metap-docs` is history.

- **Dead code removed (2026-12-11, audit 129 batch 1):** the policy cache (`pkg/permission/cache`, `NewPermissionServiceWithCache`), `eventbus.HandlerRegistry`, `action.Gated`, the `sso` OAuth2 login helpers, and `reconciler.RunMigration`/quarantine had no caller outside tests and are gone; permissions are read live on every request. `errcode.RouterUnavailable`-style mapping of a tenant that cannot be resolved lives only in `action.RouterUnavailable`. A new error code is a constant in `pkg/kit/errcode`, never a literal.
