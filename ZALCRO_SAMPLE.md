# Zalcro sample: ExpenseOwl

**Source-only sample** for trying [Zalcro](https://zalcro.com) planning on real OSS code. This repository is **not** a hosted app, **not** endorsed by the upstream author, and **not** maintained as a fork of ongoing upstream development.

## App purpose

Self-hosted expense tracking with a simple monthly dashboard (pie chart and cashflow). Single-user oriented; local or container deployment.

## Platform provenance

| Field | Value |
| --- | --- |
| Upstream | [Tanq16/ExpenseOwl](https://github.com/Tanq16/ExpenseOwl) |
| Upstream license | MIT (`LICENSE`) |
| Pinned upstream commit | `4f69d2616c20426600db1b020b50c4af9392d4d8` |
| Publication approach | Clean snapshot (no upstream git history); licenses and copyright notices retained |

## Local setup (optional)

Zalcro is a **source planner** — running the app locally is optional.

**Prerequisites:** Go 1.21+ (see `go.mod`), or Docker.

```sh
go build -o expenseowl ./cmd/expenseowl
./expenseowl
# or: docker build -t expenseowl . && docker run -p 8080:8080 expenseowl
```

See the upstream `README.md` for Kubernetes, PWA, and usage details. Use **synthetic data only** in shared demos.

## External services

| Service | Required? | Notes |
| --- | --- | --- |
| None for core app | No | Self-contained binary/container |
| FX rates (optional) | Optional | Upstream may fetch rates depending on settings |

No Zalcro-managed backend or production credentials are provided.

## Known limitations & demo scenarios

- Upstream notes a **rewrite** on another branch; this pin is the classic tree at the commit above.
- **Reported performance scenario (catalog):** With a large full-history payload, dashboard responsiveness issues have been **reported**; unresponsiveness was **not** re-established during sample prep. Useful for planning around data volume and API shape.
- Screenshots in `assets/` are upstream product imagery, not Zalcro branding.

## Third-party bundled assets

See `THIRD_PARTY_NOTICES.md` (Font Awesome, Chart.js).

## Hygiene

- Final tree scanned with **gitleaks** (see `PUBLICATION.md`).
- No secrets or customer data included.