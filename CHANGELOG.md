# Changelog

Releases before 0.6.1 are summarised in [ROADMAP.md](ROADMAP.md#done); this file starts at 0.6.1 so the
catalog pin and the code cannot drift apart unnoticed again.

## Unreleased

Documentation only; no code or schema change.

- README: install by name and `hermes plugins update`, the host-path rule for Docker terminal backends,
  the `ocr_job` progress-only contract, corrected test count (144) and coverage (98%), repaired
  measurement table.
- ROADMAP: completed work moved under *Done*, including the 13 Nov catalog listing; remaining milestones
  renumbered (MCP adapter and calibration is now 0.9.0) and undated.
- Manifest description no longer claims an automatic re-read of weak regions; that helper is planned for
  0.8.0. The agent does the re-read today with `ocr_verify` and a tighter crop.

## 0.6.1 — 8 Dec 2026

Catalog pin moved to this release on 11 Dec 2026.

Patch release. Both fixes had been merged to `master` after 0.6.0 but never versioned, so the catalog kept
pinning the earlier commit and every installed copy ran without them.

- **Public https sources work again.** `ensure_public()` applied the IP-literal test to the hostname itself,
  and `_is_private_address()` returns `True` for anything `ipaddress` cannot parse, so *every* domain URL was
  rejected before DNS was consulted — the error message blamed a private address that was never resolved.
  Literals are now checked as literals; hostnames are accepted or refused on their resolved addresses, on
  the first request and on every redirect. Regression tests cover a public host, a hostname resolving to a
  private address, mixed public/private answers, and a private literal that must not reach DNS.
- **`MODELBEST_API_KEY` is read from the profile**, not from the process environment, so the key survives a
  restart of the host process without being re-exported.
- **`job_timeout` is a setting** (default 180 s) instead of a hard-coded poll budget; `ocr_read` returns the
  job id for `ocr_job` when a document outlives it.

144 offline tests, ruff clean. Manifest unchanged apart from the version, so the 15/15 catalog-validation
result from 0.6.0 still applies.
