# 5.4 Data model

**Bảng entity** do metadata sinh: 9 cột framework (`id`, `code`, `status`, `version` cho khoá lạc quan, `deleted` xoá mềm, `created_at`, `updated_at`, `created_by`, `updated_by`) cộng một cột có kiểu cho mỗi field. Không có `data jsonb` (ADR-106) và không có `tenant_id` (ADR-128). Field `unique` là partial unique index (`WHERE deleted = false`).

**Bảng nền tảng** `meta_*` và `users`/`roles` nằm ở `migrations/` (baseline + file đánh số). Sơ đồ các bảng chính:

```mermaid
erDiagram
  meta_users ||--o{ meta_sessions : "đăng nhập"
  meta_users ||--o{ meta_role_assignments : "được gán"
  meta_roles ||--o{ meta_role_assignments : "role"
  meta_cron_jobs ||--o{ meta_cron_job_runs : "lượt chạy"
  meta_cron_jobs ||--o{ meta_workflow_runs : "chạy workflow"
  meta_users {
    uuid id PK
    text email
    text status
    bool is_owner
    text auth_provider
    int failed_logins
    timestamptz locked_until
  }
  meta_roles {
    uuid id PK
    text name
    bool builtin
  }
  meta_role_assignments {
    uuid id PK
    uuid user_id
    text role
    text scope_type
    text scope_id
  }
  meta_policies {
    uuid id PK
    text entity
    text action
    text field
    text effect
    jsonb condition
  }
  meta_sessions {
    uuid id PK
    uuid user_id
    timestamptz expires_at
    timestamptz revoked_at
  }
  meta_outbox_events {
    uuid id PK
    text topic
    jsonb payload
    timestamptz published_at
    int attempts
  }
  meta_audit_trail_entries {
    uuid id PK
    text entity
    uuid record_id
    text action
    bigint seq
    text prev_hash
    text hash
  }
  meta_cron_jobs {
    uuid id PK
    text cron_expr
    text target_type
    timestamptz next_run_at
  }
  meta_cron_job_runs {
    uuid id PK
    uuid job_id
    text status
    text lease_token
    timestamptz lease_expires_at
  }
  meta_workflow_runs {
    uuid id PK
    uuid job_id
    text status
    int current_step_index
  }
  meta_workflow_events {
    uuid id PK
    text entity
    uuid record_id
    text from_state
    text to_state
  }
```

Bảng khác cùng nhóm: `meta_oauth_*` (client, code, token, consent), `meta_mfa_*`, `meta_invitations`, `meta_password_resets`, `meta_sso_*`, `meta_support_*`, `meta_tenant_credentials`/`meta_tenant_secrets`, `meta_tenant_configs`, `meta_attachments`, `meta_dashboard_configs`, `meta_user_preferences`, `meta_reconciler_*`, `meta_metadata_versions`. Tên bảng lấy từ `migrations/baseline/baseline.sql`; cột có thể đổi theo migration về sau.
