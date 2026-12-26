# Contech Method of Measurement (CMM)

CMM is a rate-free method of measurement for construction. It gives people and software one consistent way to identify measured work, understand what one unit means and apply the same scope boundaries.

## The three levels

1. **Work section** — a broad area of construction work.
2. **Work subsection** — a related family of work within the section.
3. **Measured item** — the specific work being measured, with its unit, measurement basis, inclusions, exclusions and required contract details.

CMM stops at the measured item. It does not contain construction methods, labour gangs, resources, productivity, prices or regional rates.

## Current release: Edition 1.1

The `release-1.1/` directory contains CMM Edition 1.1: 59 work sections, 206 work subsections and 905 measured-item records, including nine retired items kept for reference. Edition 1.0 remains available in `release/`.

- `CMM-1.1.json` — the canonical machine-readable standard;
- `schemas/CMM-1.1.schema.json` — its validation schema;
- `release-manifest.json` — release identity, counts, checksums and validation status; and
- `SHA256SUMS` — the checksum register for every release file.

The canonical CMM Edition 1.1 SHA-256 is:

```text
697dc211fa1300aae32b80f312fda69db8bb49b6ecf2e4198d9c750bdf74d079
```

Always identify CMM by edition and canonical SHA-256 together: a copy with a different checksum is not this release.

Items 60.C.1–60.C.3 are retired but remain readable so older references can be reviewed. Their successors use different measurement bases: re-measure the work rather than converting an old quantity. Edition 1.1 also retires items 01.F.1, 01.F.2, 01.F.7, 01.F.8, 01.F.9 and 01.H.4; re-measure that work under their successors rather than converting an old quantity. Edition 1.1 makes one change of measurement: reveals are no longer added to cavity forming, wall ties or insulation (14.A.3 to 14.A.5 and 47.A.1 to 47.A.3), so re-measure that work rather than converting an Edition 1.0 quantity. Worked examples have not been run for this edition; quantity boundaries are not yet checked on live projects.

Verify the release after downloading it:

```bash
cd release-1.1
sha256sum -c SHA256SUMS
```

The uploaded release files are checked against the tagged package and digitally
attested by GitHub Actions. Verify a downloaded canonical file with:

```bash
gh attestation verify CMM-1.1.json --repo blackbox35468/contech-method-of-measurement --signer-workflow blackbox35468/contech-method-of-measurement/.github/workflows/attest-cmm-release.yml
```

An attestation proves which workflow supplied the bytes; it does not certify
that every measurement rule is correct.

## Using CMM

Construction professionals can read the item names and measurement rules directly. Software can validate the same release against the supplied schema.

Always retain the edition and canonical checksum with any copied or transformed CMM data. Mark changes clearly rather than presenting an adaptation as the unchanged CMM release.

## Licence and attribution

Contech Method of Measurement (CMM), Edition 1.1, © 2026 CONTECH GROUP PTY LTD.

Licensed under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE) for the full legal text.

Suggested attribution:

```text
Contech Method of Measurement (CMM), Edition 1.1, © 2026 CONTECH GROUP PTY LTD, licensed CC BY 4.0.
```

## Corrections and proposals

Use this repository's Issues page to report unclear wording, missing work or a possible measurement conflict. A proposal does not change the released standard until it appears in a later tagged release.
