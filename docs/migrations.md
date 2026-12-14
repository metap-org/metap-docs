# Migration DB: chạy tay, theo file SQL đã review, rollback được

Áp dụng cho `metap` và mọi service dựng trên `pkg/app` (từ roadmap 126, 2026-11-28).

## 1. Nguyên tắc

- **Service boot không bao giờ đổi schema.** Nó chỉ đọc. DB thiếu gì thì service **không khởi động** và in ra danh sách
  thiếu kèm lệnh cần chạy.
- Mọi thay đổi schema là **file SQL** được commit và review trước. `migrate up` chạy đúng nội dung file.
- Mỗi migration của service có cặp `.up.sql` / `.down.sql`.
- File đã áp dụng ở bất kỳ đâu thì **không được sửa** (kiểm bằng checksum). Cần sửa thì thêm migration mới.

## 2. Ba bộ migration

| Bộ | Gồm gì | File | Lệnh | Sổ ghi |
|---|---|---|---|---|
| Nền (`metap`) | users, policies, cron, audit... | `metap/migrations/NNNN_x.sql` + `.down.sql` (hiện là 0100-0103, đã gộp từ 0000-0073), viết tay | `db-migrate`, hoặc `<service> migrate up` | `metap_go_migrations` |
| Entity của service | bảng, cột, index, khoá ngoại | trong repo service, **sinh ra** bằng `migrate generate` | `<service> migrate ...` | `metadata.metap_product_migrations` (khoá theo tên service) |
| ClickHouse (`a-api`) | `security_events` | `waap/a-api/migrations/`, viết tay | `analytics-api migrate ...` | `<database>.schema_migrations` |

Tên service (`app.Options.Name`) là khoá trong sổ ghi. **Đổi tên service** thì sổ coi như chưa áp gì.

## 3. Lệnh

`<service>` là chính binary của service: `go run ./m-management/cmd/management-service migrate ...`, hoặc trong image
`management-service migrate ...`. Các lệnh cần DB đọc `DATABASE_URL` (hoặc `CONFIG_FILE`).

| Lệnh | Cần DB | Ghi gì | Việc làm |
|---|---|---|---|
| `migrate status` | có | không | migration nền và của service còn chờ, bảng/cột/index còn thiếu hoặc thừa. Exit khác 0 nếu chưa sẵn sàng |
| `migrate generate <tên>` | **không** | file trong repo | so entity trong code với `schema.snapshot.json`, ghi `NNNN_<tên>.up.sql`, `.down.sql`, cập nhật snapshot |
| `migrate generate --check` | không | không | fail nếu entity đã đổi mà chưa sinh migration (dùng cho CI) |
| `migrate new <tên>` | không | file trong repo | cặp file trống để viết tay (migration dữ liệu...) |
| `migrate up --dry-run` | có | không | in SQL sẽ chạy |
| `migrate up` | có | DB | áp migration **nền** trước, rồi của service |
| `migrate down --to <version>` | có | không | **chỉ in**: tên database, SQL rollback, và dữ liệu sẽ mất |
| `migrate down --to <version> --yes` | có | DB | đưa service về version đó: gỡ các migration mới hơn (`0` là gỡ hết). Chạy lại **không làm gì thêm** |
| `migrate down --platform --to <version> […]` | có | DB | như trên cho migration nền |
| `migrate baseline` | có | không | kiểm DB đã có đủ mọi thứ để "nhận" |
| `migrate baseline --yes` | có | sổ ghi | ghi nhận mọi migration của service là đã áp, **không chạy SQL nào** |

Cờ của `generate`: `--rename <schema.bảng>:<cũ>=<mới>` (lặp được), `--allow-type-change`, `--dir <thư mục>`.

`db-migrate` (chỉ phần nền): `db-migrate [up]`, `db-migrate status`, `db-migrate down --to <version> [--yes] [--allow-data-loss]`.

ClickHouse: `analytics-api migrate status | up [--dry-run] | down [--steps N] [--yes] | retention [--yes]`.

## 4. Thứ tự chạy

### 4.1 Cài mới (DB trống)

1. Postgres chạy.
2. `<service> migrate up` (gồm cả phần nền).
3. ClickHouse: `analytics-api migrate up`.
4. Tạo key, tenant, user (README của sản phẩm).
5. Khởi động service.

### 4.2 DB đã có từ trước (bảng do service cũ tự tạo lúc boot): làm **một lần**

1. Backup DB.
2. `db-migrate up` (cho phần nền đủ).
3. `<service> migrate baseline` (chỉ kiểm). Đạt thì `<service> migrate baseline --yes`.
4. `<service> migrate status` phải báo `up to date`.
5. ClickHouse: `analytics-api migrate up` (câu lệnh `IF NOT EXISTS`, bảng cũ giữ nguyên, chỉ ghi sổ). Nếu TTL khác
   `ANALYTICS_RETENTION_DAYS` thì chạy thêm `migrate retention`.

Nếu `baseline` báo **thiếu** (DB cũ hơn code): **đừng** chạy `migrate up`, vì file `0001` giả định DB trống, và sẽ
fail ở khoá ngoại đã tồn tại. Hãy chạy bản service **cũ** (còn tự reconcile) một lần cho DB đuổi kịp đúng phiên bản
entity của `0001`, rồi `baseline`.

`baseline` chỉ dùng được khi sổ của service chưa có dòng nào.

### 4.3 Đổi entity (dev)

1. Sửa định nghĩa entity.
2. `<service> migrate generate <tên>`.
3. **Review** file up và down (mục 5). Commit cả `.up.sql`, `.down.sql`, `schema.snapshot.json`.
4. Build lại, `migrate up`, khởi động service.

### 4.4 Deploy

1. Backup DB nếu migration có `DESTRUCTIVE`, đổi kiểu hoặc đổi tên.
2. Chạy bằng **bản mới**: `migrate up --dry-run`, xem lại, rồi `migrate up`.
3. Deploy / restart service bản mới.

**Bản cũ có chạy được trên DB đã migrate không?** Service chỉ chặn khi **thiếu** thứ nó cần. DB có thêm đối tượng
(cột, index mới) hoặc có migration nó không biết thì chỉ cảnh báo. Vì vậy:

| Loại thay đổi | Bản cũ restart sau khi migrate | Cách deploy |
|---|---|---|
| Thêm bảng, cột, index | chạy được (cảnh báo) | rolling được |
| Đổi tên cột, đổi kiểu, bỏ unique/khoá ngoại/index mà bản cũ khai | **không khởi động** nếu thiếu thứ nó cần | dừng bản cũ trước, hoặc tách thành nhiều bước |

Cột thêm mới mang unique, khoá ngoại: bản cũ không ghi cột đó, cần tự đánh giá ràng buộc.

### 4.5 Rollback

1. Dừng service.
2. Dùng binary **bản mới** (nó mới có file down của migration đó): `migrate down --to <version muốn về>` để xem SQL và
   phần **DATA THAT WILL BE LOST**. Chạy `down` không có `--to` sẽ liệt kê các version đang áp.
3. Backup, rồi chạy lại cùng lệnh, thêm `--yes` và các cờ nó đòi.
4. Deploy bản cũ.

**Rào chắn.** Lệnh nêu **version đích**, không đếm số bước, nên gõ lại không gỡ thêm. (Bản đếm bước từng xoá toàn bộ
bảng của management trên một database dev.)

| Cờ | Cần khi |
|---|---|
| `--yes` | luôn luôn |
| `--allow-data-loss` | có dòng dữ liệu sẽ mất, hoặc có câu lệnh **không đếm được** (`CASCADE`, `DROP SCHEMA`, `UPDATE`, khối `DO` có ghi) |
| `--include-first` | gỡ cả migration đầu tiên, cái tạo ra mọi thứ các migration sau dựa vào |

Báo cáo thiệt hại **đọc từ câu SQL** (`DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, `DELETE`) rồi đếm dòng ngay trước khi chạy.
File viết tay vẫn có thể phá dữ liệu theo cách nó không nhận ra, ví dụ gọi một hàm, hoặc đổi kiểu cột làm tròn giá trị.
Lệnh **không tự backup**. `analytics-api migrate down` (ClickHouse) **chưa** có các rào chắn này.

**Production:** ưu tiên sửa bằng một migration mới; dữ liệu đã mất thì khôi phục từ backup.

**Rollback không khôi phục dữ liệu.** `down` xoá cột và bảng mà migration đã tạo, cùng dữ liệu trong đó (file ghi
`DELETES DATA`). Đổi kiểu ngược lại có thể fail, hoặc giữ giá trị đã bị đổi dạng (ví dụ `7` thành `7.0000`).

Mọi migration nền đều có file down (bản cũ 0061 trở về trước không có, đã gộp đi: ADR-131). Quay lại `0` là gỡ hết bảng nền.

### 4.3 DB đã migrate bằng bộ cũ (trước khi gộp 0000-0073 thành 0100-0103): làm **một lần**

`db-migrate up`, `<service> migrate up|status` và `down --platform` từ chối DB này (`ErrLegacyHistory`). Backup rồi chạy:

```
db-migrate adopt            # hoặc: <service> migrate adopt
```

Lệnh chỉ nhận sổ `metap_go_migrations` đúng là 0000-0070 (v1.0.0) hoặc 0000-0073 với đúng checksum đã phát hành; nếu từ v1.0.0 nó chạy
thêm phần 0071-0073; rồi thay sổ bằng 0100-0103 **không chạy lại schema**, trong một transaction. Chạy lại không làm gì. DB cũ hơn v1.0.0: nâng lên
v1.0.0 (bản cũ) trước. Sổ của service (`metap_product_migrations`) không đổi.

## 5. Review file sinh ra

| Dấu hiệu | Ý nghĩa |
|---|---|
| `-- DESTRUCTIVE` | bỏ ràng buộc hoặc đảm bảo unique |
| `-- DELETES DATA` (file down) | rollback sẽ mất dữ liệu |
| `-- migrate:no-transaction` | chạy từng câu ngoài transaction (có `CONCURRENTLY` trên bảng đang dùng) |
| `ALTER COLUMN ... TYPE` | viết lại cả bảng dưới khoá độc quyền; fail nếu có giá trị không đổi được |
| `VALIDATE CONSTRAINT` | fail nếu dữ liệu đang có vi phạm khoá ngoại |
| `CREATE UNIQUE INDEX` trên bảng có dữ liệu | fail nếu đang có trùng |

Generator **không bao giờ xoá cột hay bảng** khi bạn bỏ field hoặc entity: dữ liệu được giữ. Muốn xoá thì viết tay
bằng `migrate new`.

- **Đổi tên field:** không có `--rename` thì generator **thêm cột mới**, cột cũ vẫn còn và dữ liệu không đi theo.
- **Đổi kiểu field:** bị từ chối, trừ khi có `--allow-type-change`. File chỉ dùng `USING cột::text::kiểu`. Dữ liệu cần
  chuyển đổi phức tạp thì sửa câu này **trước khi** áp dụng lần đầu.
- **Sửa tay file sinh ra:** được, trước khi áp dụng. Kết quả vẫn phải đúng với entity, vì `status` và lúc boot so với
  bảng thật.
- **Migration viết tay (`new`):** không đụng snapshot. Nếu nó đổi schema theo hướng entity không khai, lần sinh sau
  không biết đến thay đổi đó. File down để trống nghĩa là không rollback được.
  Muốn chạy ngoài transaction: thêm dòng `-- migrate:no-transaction`, ngăn các câu bằng
  `-- migrate:statement-break`.

## 6. Khi lỗi giữa chừng

- **File thường (trong transaction):** không có gì được giữ lại. Sửa nguyên nhân, chạy lại `up`.
- **File `no-transaction`:** các câu đã chạy được giữ. `status` báo `migration stopped part-way ... (k of n)`, service
  không khởi động. Sửa nguyên nhân rồi `up` (chạy tiếp từ câu k+1), hoặc `down --yes`.
- **`down` của file `no-transaction` bị dừng:** migration được đánh dấu dở dang. Chạy lại `down --yes` (hoặc `up`),
  các câu chạy lại từ đầu. File sinh ra chịu được việc chạy lại; **file viết tay phải tự đảm bảo điều đó**
  (`IF EXISTS`, `IF NOT EXISTS`).
- **Index `CONCURRENTLY` hỏng** để lại index invalid: file sinh ra xoá nó trước khi tạo lại.
- **Checksum mismatch:** có người sửa file đã áp dụng. Khôi phục file từ git.

Hai lần chạy `migrate` / `db-migrate` trên cùng Postgres không chồng nhau (advisory lock).
**ClickHouse không có khoá và không có transaction:** chỉ chạy một nơi một lúc.

## 7. Xung đột khi merge

Hai nhánh cùng sinh migration sẽ trùng số và xung đột ở `schema.snapshot.json`. Loader từ chối hai file cùng số.
Cách xử lý: giữ migration đã vào nhánh chính, **xoá** migration của mình, lấy lại snapshot của nhánh chính, sinh lại.

## 8. Kiểm tra lúc boot

| Binary | Kiểm |
|---|---|
| service dùng `pkg/app` | migration nền, migration của service, **và bảng thật** của từng entity (cột, index, khoá ngoại, kiểu) |
| `cron-scheduler`, `outbox-publisher` | migration nền |
| `analytics-api` | migration ClickHouse và TTL khớp `ANALYTICS_RETENTION_DAYS` |

So với bảng thật nên bắt được cả hai trường hợp: entity đổi mà quên sinh migration, và index bị ai đó xoá tay.

## 9. Viết migration cho phần nền (`metap`)

Thêm `migrations/NNNN_mo_ta.sql` **và** `NNNN_mo_ta.down.sql`. Test fail nếu thiếu down. Số tiếp theo là 0104. File nền luôn
chạy trong transaction.

Service phải khai trong code:

```go
//go:embed *
var FS embed.FS // thư mục migrations của service

app.Main(app.Options{
    Name:          "management-service",
    Migrations:    migrations.FS,
    MigrationsDir: "m-management/migrations", // nơi generate ghi file
})
```

Nên có test chạy `app.MigrateCommand(ctx, options, []string{"generate", "--check", ...})` để CI chặn việc quên sinh.

## 10. Ngoài phạm vi

- **Partition audit theo tháng:** `cron-scheduler` vẫn tự tạo (bảo trì định kỳ, không theo code). Tắt bằng
  `AUDIT_PARTITION_INTERVAL_SECONDS=0`; khi tắt, dữ liệu vào partition mặc định.
- **Tenant có DB riêng:** `dev-tools provision-tenant ... dedicated_db` áp migration nền lúc tạo. Migration nền thêm sau
  đó phải chạy `db-migrate up` cho **từng** DB. Bảng entity trên DB riêng chưa được `migrate` quản lý (`pkg/app` cũng
  chỉ làm việc với DB chung, như trước).
- **Tạo tenant dạng schema riêng** vẫn tạo bảng nền của schema đó lúc provision (thao tác chạy tay bằng `dev-tools`).
- **`metap-lowcode/orchestrator`** vẫn reconcile trực tiếp lúc chạy (entity publish qua API); không đi qua file SQL.
- **Bootstrap** (role, user ban đầu, `BOOTSTRAP_ON_BOOT`) là dữ liệu, không đổi.
- `dev-tools reconcile-plan`, `migrate-to-native-columns`, `restore-legacy-data`: công cụ cũ, vẫn chạy tay.
  `reconciler.Reconcile` còn trong thư viện (test dùng), nhưng service không gọi.
