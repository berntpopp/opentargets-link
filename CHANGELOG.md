# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.4] - 2026-12-23

### Fixed

- `--transport stdio` ignored SIGTERM and SIGINT, so the process kept running; both now end it.
- A redirect loop or an undecodable upstream body is reported as `upstream_unavailable` instead of `internal`.
- The in-process response cache was bounded by entry count only and could outgrow the container memory limit; it now also has a budget of raw response bytes (`OPENTARGETS_LINK_OPENTARGETS__CACHE_MAX_BYTES`, default 16 MiB).
- `.env.example` and the deployment guide state the real `CACHE_MAXSIZE` default (128).

### Changed

- Upgrade the locked dependency set (`fastapi` 0.168, `fastmcp` 4.2.11, `mcp` 2.4, `uvicorn` 0.58, `ruff` 0.17.8, `mypy` 2.5, `filelock` 4.7) and `github/codeql-action` 4.39.6.
- The container security workflow has a job timeout.

## [0.3.3] - 2026-12-07

### Changed

- Refresh Docker base image (`python:3.14-slim@sha256:f57c4c23b985`) and runtime Python dependencies (`filelock` 4.3.0 and dependency group updates).
- Pin shared container release workflow to `genefoundry-router` `v0.16.2`, tighten workflow permissions, and update GitHub Actions pins.
- Refresh `CITATION.cff` metadata.

## [0.3.2] - 2026-12-03

### Changed

- Updated vendored conformance checks (`tests/conformance/behaviour.py`, `conformance.py`) to
  validate RFC 3339 UTC-Z timestamps on `_meta.retrieved_at` / `untrusted_text` provenance and
  enforce Origin validation (§2.5).
- Streamlined GitHub Actions workflows: added `make lint-all` to avoid duplicate pytest runs in
  `ci.yml`, pinned `setup-uv` with caching in `conformance.yml`, added job timeouts in
  `security.yml`, and removed the redundant `docker.yml` workflow.

## [0.3.1] - 2026-11-26

### Fixed

- `_meta.next_commands` no longer carries the caller's unvalidated input (GTS-CORE-TXT-04): an unmatched `disease` (in `search_disease_targets`, `get_drug_candidates`, `get_target_disease_evidence`) and a malformed `target` no longer forward the raw text to another tool, a foreign disease prefix is forwarded to `mondo_resolve_disease` only as a well-formed CURIE, and page/clamp steps that repeat the caller's call are omitted when a repeated value exceeds 200 characters or contains control/format characters.

## [0.3.0] - 2026-11-26

### Added

- Paged tools (`get_drug_candidates`, `get_target_disease_evidence`, `search_disease_targets`) report `_meta.pagination` with `total_count`, `has_more` and
  `next_cursor` (`null` where paging is by offset, which then also carries `next_offset`), as
  Response-Envelope Standard v1 §5 asks. The top-level paging fields are unchanged.

## [0.2.0] - 2026-11-26

### Added

- Response-Envelope Standard v1.2: every successful data result carries `_meta.source`,
  `_meta.data_version` (the Open Targets data release, e.g. `26.09`) and `_meta.retrieved_at`
  (UTC time of the oldest upstream fetch behind the result; a cache hit keeps the time of the
  fetch that filled its entry).
- Schema tests: every data tool result is validated against the vendored
  `envelope-v1.2.schema.json` (genefoundry-envelope v1.2.0, sha256-pinned).

### Changed

- **Breaking:** the primary payload key is now `results` (`get_drug_candidates`,
  `search_disease_targets`, `get_target_disease_evidence`) or `result` (`resolve_target`,
  `get_target_tractability`), per Response-Envelope Standard v1 §1. It was `drug_candidates`,
  `targets`, `evidence`, `target` (in `resolve_target`) and `tractability`.
- Re-vendored `tests/conformance/behaviour.py` from genefoundry-router (v1.2 provenance check).

### Deprecated

- The top-level `data_version` and `retrieved_at` of a data result. Read them from `_meta`;
  the top-level copies will be removed in the next minor release.

## [0.1.1] - 2026-11-20

Fixes from an agent UX evaluation (Claude Code, Codex, Antigravity; five rounds, see
`docs/benchmarks/agent-ux-results.md`). No tool or parameter was added or renamed.

### Fixed

- `get_drug_candidates`: Open Targets picks a drug's stage for a target as WITHDRAWAL >
  PHASE_4 > APPROVAL, so approved drugs (vemurafenib) showed PHASE_4 and withdrawn-somewhere
  drugs (gefitinib) sorted to the last page. The three now share the top tier; rows carry
  `approved` and, for salt forms, `parent_drug_id`; `stage_note` (first page) explains.
- `get_target_disease_evidence`: GWAS credible-set rows carry the study, lead variant
  (GRCh38), p-value, beta and fine-mapping method (`credible_set`); a cursor that is not an
  Open Targets page position is `invalid_input` instead of silently returning page one;
  minimal rows keep the variant ID; `p_value` is one float instead of mantissa/exponent.
- Requesting an excluded datasource (`cancer_gene_census`, `europepmc`, `cancer_biomarkers`,
  ...) names the licence reason it is not served.
- Recovery hints name `hgnc_resolve_symbol` / `mondo_resolve_disease` as GeneFoundry sibling
  tools with a standalone alternative; an unknown Ensembl or MONDO ID no longer suggests a
  resolver that cannot map it.
- Disease names in British spelling (`hypercholesterolaemia`, `oesophageal`) are retried in US
  spelling; HP IDs are documented as accepted.
- `get_diagnostics` counts argument rejections as errors.

### Changed

- `search_disease_targets(datasource=)` ranks by that datasource's score (`ranked_by`;
  `score_note` names the sort key), not the overall score.
- HGNC IDs (`HGNC:1097`) resolve through Open Targets instead of being rejected.
- `get_drug_candidates` reports `stage_counts`, `approved_total` and `parent_drugs_total`
  over every row, not just the page.
- Compact and minimal evidence rows round float32 noise to 4 significant digits and drop
  `datatype_id` (implied by `datasource_id`); standard/full keep upstream values verbatim.
  The `response_mode` parameter says what each mode returns.

### Added

- Agent UX evaluation harness: `docs/benchmarks/` (protocol, frozen tasks, results) and
  `scripts/agent_ux_{eval,session}.sh`, `scripts/agent_ux_scores.py`.

## [0.1.0] - 2026-11-20

### Added

- First release: a read-only MCP server over the live Open Targets Platform GraphQL API
  (https://api.platform.opentargets.org/api/v4/graphql, data release 26.09), router namespace
  `opentargets`. Tools: `resolve_target` (entry resolver: symbol, alias or Ensembl gene ID),
  `get_target_tractability`, `get_drug_candidates` (upstream `drugAndClinicalCandidates`;
  clinical reports only in `response_mode="full"`), `search_disease_targets`,
  `get_target_disease_evidence` (two-step associations → `efoIds` without a disease), plus
  `get_server_capabilities` and `get_diagnostics`.
- Evidence datasource ALLOWLIST: `cancer_gene_census` (COSMIC), `genomics_england`, `crispr`
  (Project Score), `europepmc` and the held `cancer_biomarkers` are never served; association
  scores are recomputed with them at weight 0; COSMIC hallmarks are never queried.
- Fixed GraphQL documents only; outbound requests are limited to
  `api.platform.opentargets.org` at ~3 req/s. GraphQL errors (HTTP 200/400 + `errors[]`)
  become typed envelope errors naming the parameter; a vanished field is schema drift.
- `data_version` = the Open Targets data release (`meta.dataVersion`) on every payload;
  honest `total`/`truncated`; mechanism text and trial titles fenced as untrusted text.
- HGNC/NCBI gene IDs point to `hgnc_resolve_symbol`, OMIM/DOID disease IDs to
  `mondo_resolve_disease`.
