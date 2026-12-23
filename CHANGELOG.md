# Changelog

## 0.1.7 — 2026-09-26

- Same Chain surface as 0.1.6, with hop coverage at 100% and FR/ES SEO pages so the release pipeline can publish.

## 0.1.6 — 2026-09-26

- `pathly_scenario.http_chain`: Chain hops (`httpChain` on `/v1/scenarios`), including hop headers (sensitive). Tag exists, registry publish did not.

## 0.1.5 — 2026-09-24

- Browser journey attributes left out of the configuration stay known after apply (no more perpetual diff).
- README and registry docs explain how to get a free API key.

## 0.1.4 — 2026-09-23

- Organization settings managed as a resource.
- Eleven data sources expose the read side of the Pathly API.
- Browser journeys accepted as write-only steps.
- Simple and five-step examples in the documentation.
- Registry releases published as soon as a version tag is pushed.

## 0.1.3 — 2026-09-23

- Provider, documentation in three languages and release pipeline.
- Statically built test binary, registry manifest shipped with each release, and a check that the GitHub token can write before a release is created.

## 0.1.0 — 2026-09-23

- First publish: Terraform / OpenTofu provider `pathlyhq/pathly`.
- Resources: `pathly_scenario`, `pathly_webhook`, `pathly_maintenance_window`, `pathly_sla_target`.
- Auth via `PATHLY_API_TOKEN` (optional `PATHLY_API_URL`).
- Idempotent creates and retries honouring `Retry-After`.
