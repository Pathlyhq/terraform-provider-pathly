# Changelog

## [0.1.8](https://github.com/Pathlyhq/terraform-provider-pathly/compare/v0.1.7...v0.1.8) (2026-12-23)


### Features

* manage Spaces, status pages and the account ([#6](https://github.com/Pathlyhq/terraform-provider-pathly/issues/6)) ([fd3fba9](https://github.com/Pathlyhq/terraform-provider-pathly/commit/fd3fba91adcf52fc570878b4afc51869fb15ca57))


### Bug Fixes

* attestation de provenance, modules Go vérifiés et vulnérabilités corrigées ([#3](https://github.com/Pathlyhq/terraform-provider-pathly/issues/3)) ([d3b6606](https://github.com/Pathlyhq/terraform-provider-pathly/commit/d3b6606abbc33b462b198fc15dbabeeca2e541c6))
* build with Go 1.26.11 (GO-2026-6859, net/http) ([98c82e7](https://github.com/Pathlyhq/terraform-provider-pathly/commit/98c82e758729f3dba2a92284446b9287ca8c311a))
* build with Go 1.26.12 (GO-2026-7052, net/http) ([#12](https://github.com/Pathlyhq/terraform-provider-pathly/issues/12)) ([7d48412](https://github.com/Pathlyhq/terraform-provider-pathly/commit/7d4841219e84f67fb4aeaec7f06a70bb3f93aa13))

## 0.1.7 — 2026-09-26

- Same Chain surface as 0.1.6, with hop coverage at 100% and FR/ES SEO pages so the release pipeline can publish.

## 0.1.6 — 2026-09-26

- `pathly_scenario.http_chain`: Chain hops (`httpChain` on `/v1/scenarios`), including hop headers (sensitive). Tag exists, registry publish did not.

## 0.1.0 — 2026-09-23

- First publish: Terraform / OpenTofu provider `pathlyhq/pathly`.
- Resources: `pathly_scenario`, `pathly_webhook`, `pathly_maintenance_window`, `pathly_sla_target`.
- Auth via `PATHLY_API_TOKEN` (optional `PATHLY_API_URL`).
- Idempotent creates and retries honouring `Retry-After`.
