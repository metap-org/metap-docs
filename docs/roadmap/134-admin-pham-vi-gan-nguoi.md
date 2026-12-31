# 134. Admin của một phạm vi tự gán người

Trạng thái: **metap đang chờ duyệt, waap làm sau khi có bản phát hành.** Yêu cầu từ waap: câu 2, mục 9 của `17-nhom-zone.md` (chủ dự án đã
đồng ý).

## Vấn đề

Chỉ admin toàn workspace gán được vai trò. Với waap, mỗi lần khách hàng thêm một người vào account, nhóm zone hay zone của mình thì phải nhờ
người vận hành.

## Cách làm

Admin của phạm vi (vai trò `admin` giữ trong một phạm vi, như `account`) dùng `/admin/scope-members`:

| Lệnh | Việc |
|---|---|
| `GET ?scopeType&scopeId` | Ai giữ vai trò gì ở phạm vi, và các vai trò gán được (`grantableRoles`) |
| `POST {scopeType, scopeId, email, role}` | Gán vai trò theo email; người chưa có tài khoản thì được mời, người chưa nhận lời thì được gửi link mới |
| `DELETE /{userId}/{role}?scopeType&scopeId` | Gỡ một vai trò. Người đó vẫn còn tài khoản và các vai trò ở nơi khác |

Phạm vi nằm trong phạm vi khác (nhóm zone trong account) do sản phẩm khai ở `app.Options.ScopeParent`. metap chỉ hỏi một bậc.

## Quyết định

| # | Chọn | Lý do |
|---|---|---|
| D1 | Thêm theo email chính xác, không mở `/admin/users` | Admin một account không cần, và không nên có, danh sách người của cả workspace |
| D2 | Không trả link mời cho admin phạm vi, kể cả khi email không gửi được | Ai mở link thì đặt mật khẩu cho địa chỉ đó. Admin account A có thể chiếm địa chỉ của người khác rồi chờ account B gán vai trò cho nó |
| D3 | Từ chối địa chỉ có tên miền mà SSO của phạm vi khác đã xác minh | Người có vai trò ngoài phạm vi thì SSO của phạm vi họ không nhận ở lần đầu. Không chặn thì account A khoá được nhân viên của account B khỏi SSO |
| D4 | Gán được mọi vai trò trong catalog trừ `platform_admin` | Vai trò chỉ có tác dụng trong phạm vi, nên không vượt được quyền `admin` họ đang có ở đó |
| D5 | Không tự gỡ vai trò `admin` của mình | Phạm vi luôn còn ít nhất một admin |
| D6 | Phiên hỗ trợ của nhà cung cấp không thêm được người | Như mọi thao tác tạo quyền lâu dài |
| D7 | Phạm vi không quản lý và phạm vi không tồn tại đều trả 403 | Không dò được id |
| D8 | Trong 24 giờ, mỗi admin phạm vi gửi tối đa 50 lời mời (`INVITES_PER_ADMIN`), mỗi địa chỉ nhận tối đa 5 (`INVITES_PER_ADDRESS`); vượt thì 429 `invite_limit`. Admin của cả workspace không bị giới hạn | Không để một khách hàng dùng dịch vụ gửi thư hàng loạt tới người lạ, làm hại uy tín tên miền gửi thư |

## Còn lại

- Admin phạm vi biết được một địa chỉ đã có tài khoản hay chưa (`status` trong câu trả lời là `active` hay `invited`).
- `GET /tenant-users` từng trả email của mọi người trong workspace cho bất kỳ ai đăng nhập. Đã xử lý bằng `app.Options.PeopleScopes`: sản phẩm
  nói người gọi thấy người của những phạm vi nào; ai giữ vai trò trên cả workspace vẫn thấy tất cả.
- Hạn mức lời mời (D8) tính theo từng admin, nên vài admin thông đồng vẫn gửi được nhiều hơn 50.
