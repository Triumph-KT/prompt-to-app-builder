# Metrics

## Size (counted 2026-12-31)
| Measure | Value |
|---|---|
| Commits | 52 in the app (2026-07-12 to 2026-12-22); 13 in the backend engine (2026-07-13 to 2026-12-22) |
| Application code | about 4,600 lines Go, about 3,000 lines embedded console (JS, CSS, HTML) |
| Backend engine | about 1,550 lines Go |
| Test code | about 930 lines Go in the app, about 100 in the engine |
| Test functions | 31 in the app, counted by `func Test` |
| HTTP routes | about 20 in the app |
| Database migrations | 2 |

## Tests (run 2026-12-31, Go, no database)
Selected package statement coverage; packages without tests are 0%, so overall coverage is low.

| Package | Coverage |
|---|---|
| Embedded console server | 92.0% |
| AI cascade and agent | 57.9% |
| Backend engine client (`appw`) | 78.4% |

All packages with tests passed. Persistence, handlers, key sealing and the deploy client have no unit tests; they were
checked by walks against live deployments in July 2026.

## Live proof (documented 2026-07-13, not re-run)
- A generated barbershop booking app produced in about 7 s on the fastest provider; the same job took minutes on a
  rate-limited free pool.
- On a deployed app: HTTPS 200, zero placeholders left in injected config, cross-origin header scoped to that app, and a
  real end user flow of sign up 201, log in 201, write row 201, read back 200 with 1 document.

## Live site (one request from one client, 2026-12-31)
| Check | Result |
|---|---|
| Console home page | 200, 11.8 KB, first byte 0.27 s |

## Not claimed
No user, traffic or revenue figures exist for this product and none are stated.
