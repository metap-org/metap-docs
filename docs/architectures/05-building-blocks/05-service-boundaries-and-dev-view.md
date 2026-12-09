# 5.5 Ranh giới service và development view

```mermaid
flowchart LR
  subgraph metap["metap (Go, thư viện + cmd/)"]
    pkg["pkg/*"]
    internal["internal/*"]
    cmds["cmd: db-migrate, outbox-publisher, cron-scheduler, notification-worker, dev-tools"]
  end
  subgraph waap["waap (sản phẩm)"]
    mgmt["m-management (một service, :3000)"]
    ctl["c-config-distributor"]
    edge["e-edge (module riêng, chỉ pkg/kit)"]
    aapi["a-api (module riêng, chỉ pkg/kit)"]
  end
  tm["tenant-manager"]
  ui["platform-ui, design-system, metap-themes"]
  pkg --> mgmt
  pkg --> ctl
  pkg -. "chỉ pkg/kit/*" .-> edge
  pkg -. "chỉ pkg/kit/*" .-> aapi
  pkg --> tm
  ui -->|"REST/JSON"| mgmt
```

- **Một chiều:** `metap` không import sản phẩm; sản phẩm `replace github.com/metap-org/metap => ../metap`.
- **Hai nhóm module Go trong waap:** root (`m-*`, `c-*`) và các module `e-edge`, `a-api`, vì mỗi nhóm có chu kỳ deploy riêng.
- **Tách service theo plane** (waap) là vì tải khác nhau; trong `metap` thì giữ modular monolith để ACID xuyên audit/outbox (xem `09-adr/dropped.md`).
- **depguard** bắt: route không import pgx/AMQP; `e-edge`/`a-api` chỉ import `metap/pkg/kit/*`; `*/entities/` của waap chỉ khai báo.
- **Repo:** `metap`, `waap`, `tenant-manager`, `design-system`, `platform-ui`, `metap-themes`, `metap-docs` là các repo riêng, ghim vào repo gốc `metap-org` bằng submodule.
