# 1) CORS in Production 

**Goal:** safe, predictable cross-origin behavior.

### Baseline

* [ ] Remove all `AllowAnyOrigin()` calls
* [ ] Use explicit allow-lists for origins
* [ ] Allow **only** required HTTP methods
* [ ] Never use `AllowAnyHeader()` in production
* [ ] Verify HTTPS-only origins

### Hardened

* [ ] If using credentials, allow **specific** origins (never wildcard)
* [ ] Verify cookie settings (SameSite, Secure)
* [ ] Test subdomain handling (if using wildcards)
* [ ] Set a reasonable `SetPreflightMaxAge()` (≈10–60 min)

### Advanced

* [ ] Integration tests for CORS behavior
* [ ] Browser-based test tool runs in CI (automated)
* [ ] Manual spot-checks with `curl` scripts
* [ ] Periodic security audits to catch gaps

# 2) EF Core Query Performance

**Goal:** faster queries, fewer DB round trips.

### Baseline

* [ ] Use `AsNoTracking()` for read-only queries
* [ ] Load only needed fields (projection)
* [ ] Avoid lazy-loading by default; prefer eager/explicit when predictable

### Hardened

* [ ] Batch operations; avoid calling `SaveChanges()` in a tight loop
* [ ] Use compiled queries for frequent calls
* [ ] Push work to the database (indexes, foreign keys, tuned queries)

### Advanced

* [ ] Monitor & log generated SQL; catch slow queries early
* [ ] Add performance regression tests in CI
* [ ] Periodically review indexes & query plans with real data

# 3) Versioning & Releases

**Goal:** predictable releases, safe upgrades, clear communication.
**API style:** **URL path versioning** (e.g., `https://api.example.com/v1/...`, `.../v2/...`).

### Baseline

* [ ] Use **Semantic Versioning** for the product: `MAJOR.MINOR.PATCH`.
* [ ] Maintain a human-readable **CHANGELOG**; tag every release with notes.
* [ ] Pin third-party dependencies; record minimum supported versions.
* [ ] **Choose URL path versioning** for APIs (`/v1`), and **document a default version** (or require explicit version in all client URLs).
* [ ] **No breaking changes inside a path version**: once `/v1` is public, only additive, backward-compatible updates.

### Hardened

* [ ] **Run versions in parallel** (serve `/v1` and `/v2` concurrently); keep endpoints, error shapes, and pagination **stable per version**.
* [ ] **Routing rules** defined: canonical base URL, redirects, and how clients discover `/v2`.
* [ ] **Deprecation signaling**: return `Deprecation` and `Sunset` headers for `/v1` with links to migration docs and EOL dates.
* [ ] **Cache & rate-limit isolation**: keys and quotas **include version** (avoid `/v1` and `/v2` impacting each other).
* [ ] **Schema & docs per version**: separate OpenAPI/Swagger files and **versioned documentation** (`/docs/v1`, `/docs/v2`).
* [ ] **Webhooks & callbacks** are versioned (`/v1/hooks/...`) and documented with migration notes.
* [ ] **Idempotency keys** and **error codes** remain stable within each version; new codes are additive only.
* [ ] DB migrations are version-aware and **reversible**; guard rails to prevent breaking `/v1`.

### Advanced

* [ ] **Release policy**: LTS window for `/v1` (security & critical fixes only), active feature work on `/v2+`.
* [ ] **Compatibility & contract tests** executed per version (server ↔ SDKs ↔ examples).
* [ ] **Traffic steering** for rollouts: canary `/v2`, shadow traffic, easy rollback to `/v1`.
* [ ] **Data migration strategy**: dual-write/dual-read or adapters so `/v1` continues to work during upgrades.
* [ ] **Monitoring & analytics by version**: usage, latency, errors, and deprecation adoption tracked separately.
* [ ] **SDKs & examples** published per API version; sample requests show full path (`/v1/...`).
* [ ] **Feature flags** scoped by version; never change behavior of an existing `/v1` endpoint behind a flag.
* [ ] **Sunset playbook**: announce, deprecate with headers, provide migration guides, staged disablement, and final removal timeline.