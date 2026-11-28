# 126. Migration chạy tay theo file SQL đã review, có rollback (2026-11-28)

Trạng thái (2026-11-28): đã code và test (`metap`, `waap`), **chưa merge**. Hướng dẫn dùng:
[`docs/migrations.md`](../migrations.md).

## Vấn đề

- Service tự `reconcile` bảng entity mỗi lần boot: thay đổi schema xảy ra mà không ai xem SQL trước.
- `a-api` tự tạo bảng ClickHouse và **tự đổi TTL** lúc boot (giảm TTL là xoá dữ liệu).
- Migration nền chạy tay nhưng service không kiểm đã chạy chưa, thiếu thì lỗi 500 lúc dùng.
- Không có rollback.

## Quyết định (chủ dự án)

Chạy service thì **bắt buộc** đã migrate; **sinh SQL** rồi migrate theo đúng SQL đó; có **rollback**.

## Cách làm

- `Compile`/`Diff` là hàm thuần nên SQL được sinh từ **snapshot schema** trong repo, không cần DB.
- Down không phải up đảo ngược: chia pha (gỡ cái mới, đổi kiểu lại, xoá cột, đổi tên lại, dựng lại cái cũ, xoá bảng
  mới), vì index cũ gọi tên cột cũ.
- Boot kiểm bằng cách đọc bảng thật, nên bắt được cả việc quên sinh migration và đối tượng bị xoá tay.
- Chỉ chặn khi **thiếu**; thừa thì cảnh báo, để thay đổi kiểu thêm mới vẫn rolling được.
- DB cũ được nhận bằng `baseline`, sau khi kiểm không thiếu gì.

## Đã kiểm

- Test trên Postgres thật: DB trống áp rồi rollback sạch; đổi bảng đang có dữ liệu (thêm, đổi tên, đổi kiểu, bỏ
  unique) rồi rollback về đúng cột và index cũ; file no-transaction dừng giữa chừng rồi chạy tiếp; file thường lỗi thì
  không để lại gì; baseline từ chối DB thiếu cột.
- `waap`: file `0001_init` dựng đủ mọi entity trên DB trống (không thừa gì), gỡ sạch, áp lại.
- Binary thật: boot trên DB trống bị từ chối và không tạo đối tượng nào; ClickHouse tương tự.
- DB dev: `baseline` (schema `waf` giống hệt trước và sau), ClickHouse `up`; hai service boot được.

## Lỗi test bắt được trong lúc làm

1. Rollback đảo ngược danh sách up dựng lại index cũ trước khi đổi tên cột về: fail. Đã chia pha.
2. Down no-transaction dừng giữa chừng vẫn được ghi "đã áp dụng" và `RENAME` không chạy lại được. Giờ đánh dấu dở
   dang và câu đổi tên chạy lại được.
3. `baseline` qua lệnh CLI (pool một kết nối) bị treo, và bản không `--yes` vẫn tạo bảng sổ ghi.

## Thay đổi phá vỡ

- Service dùng `pkg/app` không khởi động trên DB chưa migrate/baseline. Mỗi môi trường đang chạy phải làm mục 4.2 của
  hướng dẫn **trước khi** deploy.
- Service downstream phải có thư mục migration và khai `app.Options.Migrations` (`metap-demo-jira` chưa được làm).
- `cron-scheduler`, `outbox-publisher` không khởi động khi thiếu migration nền.

## Chưa làm

Down cho migration nền ≤ 0061; migrate bảng entity trên DB riêng của tenant; thử trên bản sao dữ liệu production.
