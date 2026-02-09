# 📓 E-com API: 6-Hour Sprint Journal

**Goal:** Production API (Go, Postgres, SQLc, Chi)

---

## ⚡ 6-Hour Roadmap

| Hour | Goal | Deliverables |
| :--- | :--- | :--- |
| **H1** | **Foundation** | `internal/` structure, `slog` logger, `env`/`config`. |
| **H2** | **Transport** | Chi Router, Middleware, JSON Helpers, Docker DB. |
| **H3** | **Storage** | Goose Migrations, SQLc Generate, Repo Layer. |
| **H4** | **Products** | Product Service Interface, Handlers, Listing API. |
| **H5** | **Orders** | Atomic Transactions, Stock Check, Snapshot Price. |
| **H6** | **Wiring** | Dependency Injection, Graceful Shutdown, Smoke Test. |

---

## 🛡️ Quick Rules
1. **Clean Architecture**: Handler -> Service -> Repo.
2. **Atomicity**: Orders must use `pgx` transactions.
3. **Safety**: Validate all payloads; log with `trace_id`.
4. **Interfaces**: Always use interfaces for Services to allow testing.

---

## ✅ Progress Logs
- [x] Initial Project Setup
- [ ] Hour 1: ...
- [ ] Hour 2: ...
