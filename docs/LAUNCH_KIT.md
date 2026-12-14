# G1 Pedigree Action (`v1.0.0`) — Launch Kit

## 1. GitHub Marketplace Release (`v1.0.0`)
- **Primary Category:** `Security`
- **Secondary Category:** `Continuous integration`
- **Release Title:** `G1 Pedigree v1.0.0 — Dual-Signed Pipeline Derivation Attestation`
- **Action Name:** `G1 Pedigree` (`icon: git-branch`, `color: purple`, `#5b21b6`)

## 2. 5-Line Copy-Paste Usage
```yaml
- uses: cgilbert61/G1-Pedigree-Action@v1
  with:
    manifest: pedigree-manifest.json
    fail-on: unpapered
```

## 3. Launch Drafts (LinkedIn / Show HN)
- **LinkedIn:** Open-sourced **G1 Pedigree Action (`cgilbert61/G1-Pedigree-Action@v1`)** — dual-signed (`Ed25519 + ML-DSA-65`, FIPS 204) derivation attestation, monotonic term inheritance, and transitive revocation gates for AI/data pipelines in GitHub Actions. Zero telemetry, zero dependency on G1 Docket, zero readiness scores.
- **Show HN:** `Show HN: G1 Pedigree Action – Dual-signed (Ed25519 + ML-DSA-65) derivation & revocation gates for AI pipelines` — certifies what data became in a CI run under a named human (never model quality), records unpapered inputs explicitly, and fails verification on every descendant of a revoked source.
