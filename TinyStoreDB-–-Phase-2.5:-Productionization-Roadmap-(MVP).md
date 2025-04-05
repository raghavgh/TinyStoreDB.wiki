## 🌟 Goal

Deliver a minimal, stable, durable, single-node key-value database service that:

- Runs as a standalone server (e.g., via Docker)
- Supports concurrent `GET` and `SET` operations with WAL + value log durability
- Can be accessed from Go microservices via a simple SDK
- Offers basic observability and minimal security
- Prepares for future enhancements like SSTables and multi-tenancy

---

## ✅ Core Deliverables

### 1. Concurrency Safety
- Add `RWMutex` to protect KV store operations
- Ensure WAL and value log writes are safe under concurrent access
- Add concurrency test cases

---

### 2. Server Interface
- Expose `GET`, `SET`, and `DELETE` via HTTP or gRPC
- Handle graceful shutdown with `SIGINT`/`SIGTERM`
- Return structured errors and HTTP/gRPC status codes

---

### 3. Dockerization
- Create a Dockerfile to run the DB server
- Support environment variables for port, WAL path, etc.
- Add basic healthcheck endpoint (`/health`)

---

### 4. Go Client SDK
- Create a `client` package
- Expose:
  - `client.Set(key, value)`
  - `client.Get(key) (value, error)`
- Communicate with DB over HTTP or gRPC

---

### 5. Minimal Authentication
- Add support for a shared secret (`X-Auth-Token`) header
- Read token from config/env
- Reject unauthorized requests with proper errors

---

### 6. Observability
- Add `/health` and optionally `/metrics` endpoints
- Use structured logging (`zap` or standard library)
- Track error and request counts (internal or with Prometheus)

---

### 7. Durability + Cleanup
- Ensure `Replay()` on startup (already built ✅)
- Flush WAL and value log files on shutdown
- Add basic support for WAL file rotation (optional stub)

---

### 8. Forward Compatibility
- Introduce optional fields: `namespace`, `user_id`
- Include them in all storage and API layers, even if not used yet
- Enables future features like:
  - Multi-tenant isolation
  - User-level metrics
  - Namespace-scoped queries
- Abstract storage layer to allow SSTables later

---

## 🤔 Known Trade-offs

| Limitation                        | Reason                                          |
|----------------------------------|-------------------------------------------------|
| No async writes/chunking         | Not needed until real-world demand arises       |
| Keys live fully in RAM           | Simpler design; acceptable for now              |
| No replication/HA                | MVP is single-node by design                    |
| No TTL/expiry features           | Focused on persistent storage, not cache logic  |

---

## 📘 Use Cases

### ✅ When to Use TinyStoreDB
- Durable storage of large values (1MB+)
- Embedded persistent cache for Go apps
- Systems with SSDs but low RAM (e.g., edge devices)
- Event buffers or log collectors
- Developer tools or test scaffolding

### ❌ When Not to Use
- Multi-tenant deployments requiring access control
- Memory-only fast cache (use Redis instead)
- Distributed setups or services needing HA/replication
- Ultra-high write throughput (until async mode is added)