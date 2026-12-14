# G1 Pedigree — GitHub Action

Dual-signed (`Ed25519 + ML-DSA-65`, FIPS 204) pipeline derivation attestation, transitive revocation checks, and lineage gates for GitHub Actions — zero telemetry, zero dependency on G1 Docket or any other G1 product.

```yaml
- uses: cgilbert61/G1-Pedigree-Action@v1
  with:
    manifest: pedigree-manifest.json
    fail-on: unpapered
```

Thin composite Action for **[G1 Pedigree](https://github.com/cgilbert61/G1-Pedigree)** (G1163RT Security Labs · `#5b21b6`) with zero record logic of its own: it downloads the pinned, SHA-256-verified Linux release binary of `pedigree`, injects GitHub run context (`repo`, `commit`, `run_id`, `human`), runs `pedigree attest` or `pedigree verify`, writes a plain-language summary to `$GITHUB_STEP_SUMMARY`, and uploads the dual-signed derivation record artifact when `signing-key` is supplied.

## Fork-and-Run Demo

Fork this repo and run **[`.github/workflows/acceptance.yml`](.github/workflows/acceptance.yml)** to see all 3 cases live:
- **Clean Pipeline (`documents -> chunks -> embeddings`):** Signs both stages under an ephemeral Ed25519 + ML-DSA-65 key, inherits classification & handling terms monotonically, and verifies the full chain cleanly.
- **Planted Fault 1 — Unpapered Input (`fail-on: unpapered`):** Explicitly records the unpapered source and blocks the run (exit `3`) without signing.
- **Planted Fault 2 — Revoked Source (`fail-on: revoked` + `mode: verify`):** Revoking the root source causes `verify` to fail on every descendant record and blocks the next run under `fail-on: revoked`.

## Inputs

| Input | Default | Description |
|---|---|---|
| `manifest` | `pedigree-manifest.json` | Path to manifest declaring `transformation`, `inputs[]`, and `outputs[]`. |
| `mode` | `attest` | `attest` (default) or `verify`. |
| `record` | `""` | Path to DSSE derivation record (used when `mode: verify`). |
| `pub-key` | `""` | Path to public key verification bundle JSON (used when `mode: verify`). |
| `revocations` | `""` | Optional revocations JSON checked against direct inputs and all transitive ancestors. |
| `fail-on` | `none` | Named gate condition: `none`, `unpapered`, or `revoked` (exit `3` on breach; zero scores). |
| `standing-name` | `github.actor` | Standing human/actor name bound to the derivation record. |
| `pedigree-version` | `v1.0.0` | Pinned `cgilbert61/G1-Pedigree` release tag verified against `SHA256SUMS.txt`. |
| `signing-key` | `""` | Optional Ed25519 + ML-DSA-65 signing key JSON. When omitted, emits an unsigned summary only and logs why no signed record was produced. |

## Outputs

| Output | Description |
|---|---|
| `record-file` | Path to the dual-signed DSSE derivation record (`pedigree-record.dsse.json`, empty when unsigned or `mode: verify`). |
| `summary-file` | Path to the plain-language Markdown derivation summary (`pedigree-summary.md`). |

## Limits

- **Declared derivation, never model quality:** A Pedigree record proves what the pipeline declared happened in that specific CI run under that standing human's name (inputs, transformation tool/model/version, outputs, inherited terms). It **never** certifies model safety, accuracy, or output quality.
- **Zero hidden dependencies:** Inputs with papers (`record_ref`) resolve their parent records and inherit terms monotonically; inputs without papers are explicitly recorded as **unpapered** — works in any repo that has never heard of G1 Docket or any other G1 product.
- **Full server stack & cascading WORM revocation:** For the full WAL-backed server, reverse index, WORM evidence log, and vector-store/agent-memory wrappers, see **[https://github.com/cgilbert61/G1-Pedigree](https://github.com/cgilbert61/G1-Pedigree)**.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
