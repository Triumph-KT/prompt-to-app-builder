# Sketchship

An agentic app builder: describe an app in plain English and get a real full-stack app, with its own database and sign-in, published on its own
address.

**Live:** https://dev.siliktech.com · **Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

**Current state (2026-12-31):** AI generation is switched off on the live site. The in-house model server it used was
removed on 2026-12-18 and no replacement coder service is configured, so the console, projects and publishing run but
nothing generates new code until a coder service or a user's own model key is supplied. The documented end-to-end proof
of generation dates from July 2026 (see Metrics).

## The builder agent
1. **Design:** a reasoning-role model turns the request into a typed backend specification.
2. **Write:** a code-role model writes the app against that specification.
3. **Check:** each stage's output is validated against what the user asked for; a weak or unwired result is rejected and
   the agent moves to the next provider.
4. **Iterate:** later turns refine the same app with the conversation history.

Publishing then provisions the backend and ships the app, using validated names only.

## What it does
- Projects: a user describes an app; a model returns the front end and a typed backend specification.
- Publish: the backend (collections, indexes, file buckets, functions, end-user sign-up) is created for real on the
  platform's backend service, and the front end is shipped to its own HTTPS address with that backend wired in.
- Bring your own key: a user can add a model provider key, sealed at rest with AES-256-GCM.
- Provider cascade: callers ask for a role (design the data, write the app), never a provider; failures fall through
  to the next provider.

## The one rule
The model never sees a credential and never gets to provision anything unchecked. It names things; the service
validates, cleans and creates them.

## Stack
Go · chi router · PostgreSQL · OpenID Connect · embedded vanilla JS console · a backend-as-a-service compatible with the
Appwrite REST API (a small Go and PostgreSQL engine written as its own service) · the open-source [Temps](https://github.com/gotempsh/temps) deploy platform (MIT/Apache-2.0), self-hosted and
called through its API. Appwrite is a trademark of its owner; this project is not affiliated with it

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
