# Problems faced and how they were solved

All of these were found by running the product against real deployments, not by reading code.

### 1. Two tenants could have deployed into one project
The deploy engine derives a project's slug from its name and ignores the slug it is sent, so two tenants naming an app
"Bakery Orders" would have shared a project. Fix: name the engine's project with our unique slug and trust only the slug
the engine reports back.

### 2. The allowed origin was a guess
The backend's allowed origin was registered before the deploy engine had assigned a hostname. Fix: prepare the deploy
target first, then register that exact origin. A walk on a real app confirmed the cross-origin header named only that app.

### 3. A backend 500 on null and on duplicate indexes
Sending `null` where the backend wants an array (index orders) returned a 500, and creating an index twice returned a
500 instead of a conflict, which broke every redeploy. Fix: always send arrays, list existing indexes and skip them,
retry transient 5xx from database worker lag.

### 4. Publishing outlived the proxy
Provisioning a backend and shipping a front end takes minutes; the edge cuts proxied requests at about 100 s. Fix: both
generation and publish became asynchronous, 202 plus polling, backed by a generations table.

### 5. Providers rejected the request before generating
Two separate outages had one cause: asking for more tokens than a provider tier allows (a per-minute budget on one,
affordability on another). Fix: per-slot, per-provider ceilings measured against each tier. Also recovered answers some
models put in a reasoning field with empty content, and stopped sending JSON mode to models that reject it.

### 6. Users left staring at "Building your app"
Failures were silent or opaque ("context deadline exceeded"). A run of commits in August 2026 kept the real reason a
build failed, said how long a build actually takes, stopped a sweep failing a build still in progress, and let a build
that ran out of time say so in friendly words.

### 7. A build failed to compile for the wrong reason
An unanchored ignore pattern swallowed the gateway's `cmd` directory, so its `main.go` was never committed and the image
build could not find it. Fix: anchor the pattern to the repository root.

### 8. Removing the model server removed the default
When the in-house model server was retired (2026-12-18) the coder URL lost its default; AI coding is therefore off by
design until a coder service is configured, and the docs and live status say so.
