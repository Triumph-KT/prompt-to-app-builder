# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Callers ask for a slot, never a provider | Free provider tiers disappear and change limits without notice; the product must not care | A cascade layer to maintain and tests that fake providers |
| Advance on any failure, including unusable output | A 200 response with half a JSON object is as broken as a 429 | More requests spent on a bad day |
| Measure provider token ceilings, clamp requests to them | Providers reject an oversized `max_tokens` before generating anything | Ceilings are data that goes stale; a live test (excluded from CI) re-checks them |
| Live provider tests behind a build tag | CI must never depend on someone else's free tier being up | Real behaviour is checked by hand |
| Two-stage generation, data design first | A small strict reply is far more reliable than one giant reply | Two round trips |
| Never trust the model's backend spec | Models split a collection, return nulls and mangle permission strings | Silent repair can hide a prompt that needs fixing, so rejected items are dropped, not guessed |
| Quality gate rejects a broken app | Shipping a blank page is worse than saying it failed | Some valid but unusual apps are rejected |
| Background generation and publish, polled | Edge proxy cuts requests at about 100 s | Status table and polling UI |
| No ingress for the service, trust gateway headers | One authentication boundary instead of two | The service is only safe behind that gateway |
| Seal user keys with the tenant id as additional data | A copied row is useless under another tenant | Key rotation needs a re-seal job |
| A small Appwrite-compatible backend engine of my own | Own the data layer and its auth rather than run Appwrite's multi-container stack | Compatibility gaps to track; its public status was not re-checked for this write-up |
| Say so in the UI when the free tier is a cascade | Users should not be told it is one named provider | Longer copy |
