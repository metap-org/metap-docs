# 3. Context

```
 người dùng / UI ──HTTP──▶ service (viết trên metap, vd waap management)
 service khác ────REST (recordclient, chuyển tiếp token)──▶ │
                                                         ├─▶ PostgreSQL  (1 tenant / DB)
                                                         ├─▶ RabbitMQ    (qua outbox)
                                                         ├─▶ Redis       (cache, rate limit)
                                                         └─▶ kho ngoài   (pkg/virtual: Mongo, ClickHouse…)
 tenant-manager ──▶ chọn DB của tenant (tenancy.Registry), vòng đời workspace
 IdP (OIDC/SAML), SCIM client, kho secret (Vault/OpenBao, AWS, GCP), SMTP
```

metap là thư viện + binary phụ trợ (`cmd/`: `db-migrate`, `outbox-publisher`, `cron-scheduler`, `dev-tools`);
sản phẩm dựng service riêng bằng `app.Main`. Hạ nguồn: `../waap` (một management service + control/edge/analytics),
`../tenant-manager`; UI: `../platform-ui`, `../design-system`.
