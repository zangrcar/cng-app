# Project instructions

Implement only an explicitly approved assigned task. Follow the shared engineering, architecture, testing, security and Git standards supplied by the maintainer. Read the relevant sections of DESIGN.md and docs/release-plan.md, inspect the actual code and prerequisite revisions; consult PROGRESS.md only for relevant historical evidence. GitHub Issues and reviewed PRs are the live task/evidence source; do not duplicate the full backlog or inject all history.

- Preserve native Kotlin, Compose, Material 3, MapLibre OpenGL, Room and established map/route UX. No React/PWA/WebView migration, speculative abstractions, duplicate fuel workflows, new dependency or backend without approval.
- Keep existing CNG and offline behavior working; explicit reviewed database migrations and atomic validated map installation, no destructive fallback or guessed fuel labels/units.
- Protect location, route data, credentials and signing material. Synthetic fixtures by default; no real target traffic, secrets, customer logs, automatic telemetry, publishing or spending without separate authorization.
- Reuse existing domain logic and approved libraries; inspect existing tests. Add focused regression tests for changed behavior; run actual Gradle unit/lint/build and relevant instrumented checks. Record exact commands, results, tested revision and manual/device verification still required in the task PR.
- Do not silently change approved design, introduce placeholder controls, weaken tests, claim unverified offline/provider/Play behavior or mark work done without evidence. Escalate material discrepancies.
- One coherent task, reviewable branch/PR and human approval. No automatic merges, public replies, releases or signing.

Current release planning: docs/release-plan.md. The previous PWA is archival only.
