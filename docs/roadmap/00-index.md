# Roadmap: hồ sơ các phase còn giữ

[← Roadmap (việc còn mở)](../roadmap.md) · [← Architecture](../architectures/index.md)

Chỉ giữ phase 100 trở lên (thời Go, còn khớp code). Các phase 01–99 là thời TypeScript/Rust, GraphQL, gRPC và low-code đã bỏ:
quyết định còn hiệu lực đã gộp vào [ADR](../architectures/09-adr/00-index.md), phần đã bỏ ghi một dòng lý do ở
[dropped.md](../architectures/09-adr/dropped.md); cần xem nguyên văn thì tra lịch sử git (commit `9051599`).
Mẫu cho phase mới: [00-skeleton.md](00-skeleton.md).

| Phase | Nội dung |
|---|---|
| 100 | [Phase 100: `zone_delete_guard`'s cross-service reference check, đóng gap Phase 99 để lại (](100-zone-delete-cross-service-check.md) |
| 101 | [Phase 101: chốt hướng "ledger drift" ở `metap-reconciler` — quyết định không xây thêm code](101-reconciler-ledger-drift-decision.md) |
| 102 | [Phase 102: enforce OAuth2 `scope` vào RBAC/ABAC (2026-10-14)](102-oauth2-scope-enforcement.md) |
| 103 | [Phase 103: index theo tenant, unique theo tenant, field hệ thống, partition audit (2026-11](103-tenant-scoped-indexes-system-fields-audit-partitions.md) |
| 104 | [Phase 104: workflow theo người gọi, quyền theo từng action, tách nhiệm vụ (2026-11-07)](104-workflow-per-caller-flows-and-separation-of-duties.md) |
| 105 | [Phase 105: cấu trúc lại module Go và JWKS một nơi cấp token (2026-11-07)](105-go-module-restructure-and-single-issuer-jwks.md) |
| 106 | [106. Mỗi field một cột thật, bỏ `data jsonb`](106-native-entity-columns-no-data-jsonb.md) |
| 107 | [107. Rà soát pattern lặp, chuẩn chung cho service tuỳ biến (metap + waap)](107-pattern-audit-and-standard-kit.md) |
| 108 | [108. Bootstrap role, tài khoản và quyền khi chạy lần đầu](108-bootstrap-roles-accounts-permissions.md) |
| 109 | [109. gRPC làm chuẩn cho API trong service, ra ngoài qua GraphQL](109-grpc-first-actions.md) |
| 110 | [110. Rà soát magic string và magic number trong metap và waap](110-magic-literals-audit.md) |
| 111 | [111. List: phân trang số, search, quyền theo entity, widget nhập liệu](111-list-paging-search-widgets.md) |
| 112 | [112. Shell sidebar, list gọn, audit log phân trang](112-sidebar-shell-dense-list-audit-log.md) |
| 113 | [113. Quản trị user và tenant](113-user-tenant-administration.md) |
| 114 | [114. Quản lý role và phân quyền theo role](114-role-management-role-first-permissions.md) |
| 115 | [115. Khoảng trống user, phân quyền, tenant của metap cho WAAP](115-metap-user-tenant-gaps-for-waap.md) |
| 116 | [116. Bỏ GraphQL và gRPC: metap chỉ nói HTTP/JSON](116-remove-graphql-and-grpc.md) |
| 117 | [117. Nhận diện thị giác WAAP: "control room"](117-waap-visual-identity.md) |
| 118 | [118. Một router HTTP, một thư viện handler, và phân lớp cho route](118-single-http-router-and-layers.md) |
| 119 | [119. Rà lại bố cục `pkg/` của metap: nên gộp, tách, đổi tên thế nào](119-pkg-layout-review.md) |
| 120 | [120. RBAC ở router, ABAC khi cần, và ngữ cảnh action cho handler của ứng dụng (ADR)](120-rbac-at-router-and-action-context.md) |
| 121 | [121. Scope cho dữ liệu ngoài metap: ClickHouse, Elasticsearch (ADR, P6 của roadmap 120)](121-scope-for-data-outside-metap.md) |
| 122 | [122. Handler viết tường minh và vertical slice cho `internal/` (kế hoạch)](122-explicit-handlers-and-vertical-slices.md) |
| 123 | [123. Audit metap core (2026-11-27)](123-audit-metap-core-2026-11.md) |
| 124 | [124. Vá backlog bảo mật (2026-11-28)](124-security-backlog-2026-11-28.md) |
| 125 | [125. Bộ lọc list nghiêm ngặt, lease cho lượt chạy cron, job Direct chạy nền (2026-11-28)](125-strict-list-filters-cron-lease.md) |
| 126 | [126. Migration chạy tay theo file SQL đã review, có rollback (2026-11-28)](126-manual-reviewed-migrations.md) |
| 127 | [127. Entity ảo trên kho dữ liệu ngoài metap: `Repository` (ADR, P0 thiết kế)](127-virtual-entities-over-external-stores.md) |
| 128 | [128. Tenancy ra khỏi lõi metap: mỗi tenant một DB, quản lý tenant ở repo riêng (ADR, P0 th](128-tenancy-out-of-core.md) |
| 129 | [129. Audit kiến trúc trước v1 (kế hoạch, 2026-12)](129-audit-kien-truc-2026-12.md) |
