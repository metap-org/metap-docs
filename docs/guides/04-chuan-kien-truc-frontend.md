# Chuẩn kiến trúc frontend

Áp dụng cho `design-system`, `platform-ui` và `waap/m-web`. `metap` không có frontend (ADR-FE ở
`architectures/09-adr/00-index.md`). Chuẩn này ghi điều đang đúng trong mã, không ghi dự định.

## 1. Ba tầng, một chiều

```mermaid
flowchart TB
    DS["design-system (@metap/ui)<br/>atom: nút, ô nhập, bảng, hộp thoại"]
    PUI["platform-ui (@metap/platform-ui)<br/>màn nghiệp vụ chung: danh sách, form, chi tiết,<br/>workflow, phân quyền, tài khoản"]
    APP["app của sản phẩm (waap/m-web)<br/>màn và từ vựng của sản phẩm"]
    API["REST/JSON (metap, waap)"]
    DS --> PUI --> APP
    PUI -. "HTTP" .-> API
    APP -. "HTTP" .-> API
```

| Tầng | Chứa | Không chứa |
|---|---|---|
| `design-system` | Atom thuần giao diện, token, kiểu Tailwind + Radix | Gọi API, tên entity, logic nghiệp vụ, hook dữ liệu |
| `platform-ui` | Ghép atom thành màn dùng chung; client REST; hook logic dùng chung (`useDebouncedValue`) | Atom mới, tên entity của sản phẩm (`waf.zones`) |
| app (`m-web`) | Màn, chuỗi và quy tắc riêng của sản phẩm | Atom tự viết, client HTTP riêng |

Phụ thuộc chỉ đi xuống. `design-system` không import `platform-ui`; `platform-ui` không import app.

## 2. Đặt mã vào đâu

| Bạn cần | Đặt ở |
|---|---|
| Một điều khiển hay hình dạng dùng lại được (nút dạng liên kết, hàng chọn được, ô tick, chip) | `design-system`, kèm test; thêm dòng ở `design-system/docs/component-status.md` |
| Một khối bố cục chỉ phục vụ một tính năng (cây điều kiện ABAC, ma trận quyền) | Ở lại nơi dùng: đó là ghép, không phải atom |
| Một màn dùng được cho mọi sản phẩm xây trên metap | `platform-ui` |
| Một màn nói về vùng, luật tường lửa, gói | app |
| Hook logic thuần, không giao diện | `platform-ui/hooks` (`design-system` chỉ chứa component) |

Dấu hiệu viết nhầm tầng: thẻ `<button>`, `<input>`, `<select>`, `<textarea>` thô trong `platform-ui` hoặc app; một
`className` dài tự dựng lại giao diện của một atom đã có; `platform-ui` chứa chuỗi tên entity của sản phẩm. Thiếu biến
thể của atom (kích cỡ, kiểu) thì thêm biến thể vào `design-system`, không dựng lại ở nơi dùng.

## 3. Dữ liệu và API

- Chỉ REST/JSON. Mọi lời gọi qua `apiFetch` (`platform-ui/src/api/client.ts`) hoặc hook bọc nó: `useApiQuery`,
  `useApiMutation`, `useApiInfiniteQuery`. Không gọi `fetch` trực tiếp, trừ khi cần phần thân không phải JSON (tải
  file xuất audit, `downloadAuditExport`), và khi đó vẫn gửi cookie và header CSRF như `apiFetch`.
- Phiên là cookie `HttpOnly`; mọi lời gọi ghi gửi `X-CSRF-Token`; `401` phát sự kiện hết phiên.
- Kiểu của metadata sinh từ `/metadata/openapi.json` (`pnpm generate:types` ở `platform-ui`), không sửa tay
  `generated-types.ts`. OpenAPI không phủ `/admin/*` và `/auth/*`: kiểu của các route này viết tay, đặt cạnh hook
  gọi chúng.
- Lỗi hiển thị bằng `ApiErrorMessage`; mã lỗi sản phẩm lấy từ `ApiError.code`, không so chuỗi thông báo.

## 4. Chuỗi, ngày, số

- Chuỗi giao diện đi qua `react-i18next` (vi và en cùng đủ key). Không viết chuỗi cứng trong thành phần.
- Ngày giờ dùng `lib/dates.ts` (`formatDateTime`, `shortDate`, `relativeTime`); số dùng formatter cấp module. Không
  `new Intl.*` hay `toLocaleString(...)` trong thành phần.
- Atom của `design-system` nhận tên truy cập (`aria-label`, `closeLabel`) từ nơi gọi để đã dịch, không cứng tiếng Anh.

## 5. Hiệu năng

Tám quy tắc ở `platform-ui/README.md` ("Nguyên tắc hiệu năng UI"): đếm số thứ được mount, ảo hoá danh sách dài, `memo`
theo dữ liệu của hàng, `useDeferredValue` cho tìm kiếm, không tạo `Intl.*` trong hàng, `staleTime` theo độ đổi của dữ
liệu, key ổn định, đo bằng đọc mã trước khi tối ưu.

## 6. Kiểm tra

- `design-system`: `vitest run`, `tsc --noEmit`, `eslint src`; sau khi sửa phải build lại `dist` (`pnpm build`) vì
  `platform-ui` và app link tới `dist`.
- `platform-ui` và `m-web`: `pnpm typecheck`, `pnpm lint`, `pnpm format:check`.
- Không tự kiểm giao diện bằng tự động hoá trình duyệt (Playwright...). Viết mã, chạy các lệnh trên, rồi người dùng
  tự thử trong trình duyệt thật.
- Một file giao diện dài quá khoảng 500 dòng là dấu hiệu cần tách theo vùng chức năng; chưa phải lỗi build.
