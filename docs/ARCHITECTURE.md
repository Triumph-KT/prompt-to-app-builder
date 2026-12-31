# Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[Console: embedded HTML, CSS, JS]
    APP[Published app]
  end
  UI -->|OIDC sign-in, projects, generate, deploy| GW[Edge gateway: identity headers]
  GW --> API[Go service]
  API --> DB[(PostgreSQL: projects, generations, sealed keys)]
  API --> CAS[Provider cascade]
  CAS --> P1[Hosted model providers]
  CAS --> P2[User's own key, ranked first]
  API -->|validated backend spec| BAAS[Backend service: Appwrite-compatible REST]
  API -->|front end files| DEP[Deploy engine]
  DEP --> APP
  APP -->|sign-up, rows, files| BAAS
```

| Part | Design |
|---|---|
| Identity | The service has no ingress of its own. The gateway strips client-supplied identity headers and asserts the user itself, so the service trusts those headers only because nothing else can reach it |
| Generation | Runs in the background and is polled: a full-stack app takes minutes, the proxy cuts requests at about 100 s. A `generations` table holds pending, done or failed, with the failure reason |
| Two stages | A small strict-JSON call designs the data (2,000 token budget); a second call writes the app (12,000 tokens). Ceilings are per provider tier and measured |
| Cascade | Slots (`reason`, `code`) map to ranked providers. Any failure advances: rate limit, quota, server error, empty reply, unreadable output. A key that is rejected is reported to the user; a key that is only out of credit falls through quietly |
| Backend spec | Typed collections, attributes, indexes, permissions, buckets, functions and an auth flag. Sanitised before use: unnamed or column-less collections dropped, indexes kept only over real attributes, permission strings matched against an allow pattern |
| Quality gate | A reply that is a stub, empty or unusable is rejected and the next provider tried, so a broken app is never shipped |
| Publish | Also asynchronous (202 then poll). The deploy target is prepared first so the backend's allowed origin is the real address, not a guess |
| Keys | AES-256-GCM, tenant id bound as additional data so a stolen ciphertext cannot be replayed under another tenant; plaintext lives only in the service process |
| Persistence | PostgreSQL with 2 migrations: projects, generations |
| Release | Push to main builds an image, the node pulls it, health check, automatic rollback |

## Trust model
Generated code runs in the end user's browser on its own address with its own backend project, and cross-origin access
is scoped to that one address. The gateway, not the service, is the authentication boundary.
