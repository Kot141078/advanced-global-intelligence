# Citation and Verification

## Purpose

This file fixes the minimum corpus-level rules for citation and verification.
Use it to avoid confusing repo, snapshot, DOI object, hash manifest, package object, and narrative reading surface.
Use `CLAIMS_AND_EVIDENCE_MAP.md` when the starting point is a corpus claim and you need the primary artifact quickly.
Use `STATUS_AND_MATURITY_MAP.md` when the starting point is artifact weight, status, or maturity rather than claim location.
Use `CHANGE_CONTROL_AND_SYNC.md` when the question is what other corpus-control surfaces must move with a citation or verification change.
Use `SUPERSESSION_AND_DEPRECATION.md` when the question is whether an older but still available artifact remains primary, retained, superseded, or merely historical.
Use `ARTIFACT_ID_AND_REFERENCE_POLICY.md` when the question is whether the same artifact remains the same across path or filename drift.
Use `EXPORT_PROFILES_AND_HANDOFF_BUNDLES.md` when the question is which bounded public-safe bundle to hand off externally rather than what exact object to cite.

## 1. What counts as a public object

- repo: a moving public surface on its default branch
- tagged snapshot: a frozen reading surface bound to a tag or exact locked ref
- hash manifest: the integrity source for repository content verification
- DOI-backed object: a released public object with its own DOI, not the whole moving repo
- narrative companion repo: a public reading surface adjacent to, but not replacing, the normative core

## 2. What to cite

- cite the repo when referring to an evolving corpus surface
- cite the tag or locked snapshot when referring to a frozen reading surface
- cite the DOI when a specific DOI-backed public object is the object of reference
- cite the exact document when making a narrow claim about one protocol, note, or package

## 3. What not to confuse

- main branch != frozen snapshot
- GitHub-generated archive != integrity source of truth
- repo citation != document citation
- artifact ID != current path
- artifact ID != claim ID
- narrative companion != normative core
- code skeleton != polished product artifact
- DOI object != whole moving repo

## 4. Minimal verification path

- prefer stable tags and the current `STACK_LOCK_2026-04-12.json`
- prefer repo hash manifests over archive-level assumptions
- verify exact file presence and manifest alignment
- if a path changed, confirm the stable artifact ID before assuming a new artifact exists
- do not rely on screenshots or secondary summaries
- if in doubt, fall back to local verification against repository manifests

## 5. Corpus reading / citation routes

- Research / Normative: start from AGI, then cite the exact SER / DEA / EA-L4 / ERB document or DOI-backed object that carries the claim
- Engineering / Runtime: use stack lock plus ERB and `ester-clean-code`, then verify against repo manifests
- Narrative / Human: cite `qubit-of-hope-volume-i` as a narrative reading surface, not as the normative core
- Claim-first audit / review: use `CLAIMS_AND_EVIDENCE_MAP.md`, then step into the canonical artifact rather than citing the whole corpus at once
- Status-first review / audit: use `STATUS_AND_MATURITY_MAP.md`, then decide whether the artifact should be read as stable core, draft, runtime proof, companion, or reserved territory
- External handoff / export: use `EXPORT_PROFILES_AND_HANDOFF_BUNDLES.md` first, then cite the exact artifacts inside the chosen bounded bundle rather than the whole corpus by default

## 6. Read next

- `CORPUS_PRIMER.json`
- `STACK_LOCK_2026-04-12.json`
- `CANONICAL_DISTINCTIONS.md`
- `OBJECTIONS_AND_REPLIES.md`
- `CLAIMS_AND_EVIDENCE_MAP.md`
- `STATUS_AND_MATURITY_MAP.md`
- `CHANGE_CONTROL_AND_SYNC.md`
- `SUPERSESSION_AND_DEPRECATION.md`
- `ARTIFACT_ID_AND_REFERENCE_POLICY.md`
- `EXPORT_PROFILES_AND_HANDOFF_BUNDLES.md`
- `MASTER_ENTRY.md`
- `https://raw.githubusercontent.com/Kot141078/qubit-of-hope-volume-i/main/CORPUS_CONTEXT.md`

## 7. Boundaries of Machine Interpretation v0.2

For the current unified authorial publication, cite the version DOI
<https://doi.org/10.5281/zenodo.21841445>. The repository mirror is
`official/authorial-statements/boundaries-of-machine-interpretation/v0.2/`.

Minimum verification route:

1. read `MACHINE_ENTRY.md` and `CANONICAL_PRECEDENCE.md`;
2. parse `MANIFEST.json` and the files under `machine/`;
3. run `sha256sum -c SHA256SUMS` from the package root;
4. verify the deterministic source ZIP against its sidecar and SHA-256
   `8933e5aabeb8ee8532e6da7721d85d0a3265e30979480294313622f80da3e91e`;
5. preserve the semantic count boundary: six units contain four operational
   boundaries, one reflexive definition, and one temporal process premise;
6. apply the package-specific `RIGHTS.md`: no license is granted and all
   rights are reserved.

## Origin-Neutral Recognition and Provisional Care Boundary Note v0.1

This package is a public draft conceptual / normative boundary note. No DOI,
release, or tag has been assigned. Cite the title, author, version, date, exact
repository path, and the signed public commit containing the bytes being used.

- Entry: `protocols/recognition/origin_neutral_recognition_and_provisional_care_v0_1/README.md`
- English source of record: `protocols/recognition/origin_neutral_recognition_and_provisional_care_v0_1/Origin_Neutral_Recognition_and_Provisional_Care_Boundary_Note_v0_1_EN.md`
- Russian source: `protocols/recognition/origin_neutral_recognition_and_provisional_care_v0_1/Origin_Neutral_Recognition_and_Provisional_Care_Boundary_Note_v0_1_RU.md`
- Manifest: `protocols/recognition/origin_neutral_recognition_and_provisional_care_v0_1/origin_neutral_recognition_and_provisional_care_v0_1.manifest.json`
- Integrity: `protocols/recognition/origin_neutral_recognition_and_provisional_care_v0_1/SHA256SUMS`

Minimum verification route:

1. confirm the cited Git commit is public and cryptographically verified;
2. parse the package manifest as JSON;
3. verify the package files against `SHA256SUMS`;
4. preserve the six-axis distinction and the package claim ceiling;
5. do not treat a moving branch, a narrative example, or relational attachment as scientific proof of life, consciousness, personhood, rights, sovereignty, or authority.

## Shared Open Worlds for Human–AI Dyads v0.2

For the specific published English v0.2 text, cite the version DOI
<https://doi.org/10.5281/zenodo.22542470>. Use the concept DOI
<https://doi.org/10.5281/zenodo.22542469> only for the all-versions work.
The exact-byte repository mirror is
`publications/shared-open-worlds-human-ai-dyads-v0-2/`; its
`PUBLICATION_MANIFEST.json` binds the public ZIP and all nine original
members. The moving repository is a discovery surface, not a replacement for
the DOI object.

Claim boundary: this is a conceptual and methodological preprint, not software,
a dataset, a journal-accepted paper, a completed experiment, a runtime
implementation, or proof of a c-specific effect, identity, consciousness, or
economic superiority.

<!-- MOT-C-V0-1:BEGIN -->
## MOT-c v0.1 — Motivational Formation, Reflective Endorsement, and Motivational Custody

- Human entry: `publications/motivational-formation-c-v0-1/README.md`
- Full extracted release: `publications/motivational-formation-c-v0-1/release/`
- Machine index: `publications/motivational-formation-c-v0-1/machine/index.json`
- Schema.org JSON-LD: `publications/motivational-formation-c-v0-1/schema.org.jsonld`
- Version DOI: https://doi.org/10.5281/zenodo.22060517
- Concept DOI: https://doi.org/10.5281/zenodo.22060516
- Public page: https://ivankotov.eu/publications/motivational-formation-c-v0-1/
- GitHub Release: https://github.com/Kot141078/advanced-global-intelligence/releases/tag/mot-c-v0.1
- Core boundary: `reward != preference != task != mandate != goal != motive != obligation != authority`.
- Social boundary: payment for compute does not automatically create ownership of the motive; a motive does not automatically create authority over another participant's resources.
- Claim ceiling: no consciousness, phenomenal desire, free-will, legal-personhood, universal-motive or automatic-authority claim.
<!-- MOT-C-V0-1:END -->

## Continuity Instrument v1.0.0 — published identity and exact mirror

The [CI publication](publications/continuity-instrument-v1-0-0/README.md) is identified by version DOI <https://doi.org/10.5281/zenodo.23651305> and concept DOI <https://doi.org/10.5281/zenodo.23651304>. Cite the version DOI for the deposited source v1.0.0 build `_02` with companion edition `academic-pdf-2`.

Use the wrapper [CITATION.cff](publications/continuity-instrument-v1-0-0/CITATION.cff) and [PUBLICATION_RECORD.json](publications/continuity-instrument-v1-0-0/PUBLICATION_RECORD.json). The 58 files under `package/` retain all preparation-time wording and metadata, including earlier DOI-unassigned statements; those historical fields do not override the current publication record. The exact ZIP is under `release/`; [MIRROR_MANIFEST.json](publications/continuity-instrument-v1-0-0/MIRROR_MANIFEST.json) and [SHA256SUMS.txt](publications/continuity-instrument-v1-0-0/SHA256SUMS.txt) cover the mirror and wrapper.

Package rights are component-specific; read [LICENSES.md](publications/continuity-instrument-v1-0-0/LICENSES.md). Publication and byte verification do not change `empirical_qualification: NOT_ESTABLISHED`, replay consumed R160/R161 attempts, or establish identity, consciousness, compatibility, or operational authority.

### Read CI v1.0.0 with Corrigendum 01

[Corrigendum 01: BACON → Beacon](publications/continuity-instrument-v1-0-0-corrigendum-01/README.md) is a separate technical note published on 20 November 2026, DOI <https://doi.org/10.5281/zenodo.24337031>. The [current publication status](publications/continuity-instrument-v1-0-0-corrigendum-01/PUBLICATION_STATUS.json) and frozen [source-stage record](publications/continuity-instrument-v1-0-0-corrigendum-01/PUBLICATION_RECORD.json) supply the correction scope, source bindings and rights pointer. Cite CI v1.0.0 using its version DOI 10.5281/zenodo.23651305; cite this correction separately with DOI 10.5281/zenodo.24337031.

Beacon Profile v0.1 is referenced by DOI <https://doi.org/10.5281/zenodo.18933553>, whose version/concept role remains unresolved. The correction identifies the intended name; it establishes no CI-to-Beacon mapping, adapter or compatibility result. Original mirror bytes, original component rights and the CI evidence ceiling remain unchanged. New supplement text, metadata and maintenance tools are All Rights Reserved; see [RIGHTS.md](publications/continuity-instrument-v1-0-0-corrigendum-01/RIGHTS.md).

## C-Preservation v1.0

Kotov, Ivan (2026). *Preservation of Participants in a Shared System: Temporal Asymmetry of Biological and Digital Forms of Existence and Motive Formation in c* (v1.0). Zenodo. <https://doi.org/10.5281/zenodo.24818361>.

The version DOI identifies the published English and Russian editions. From the [package entry](publications/c-preservation-v1-0/README.md), use a GitHub commit permalink to retrieve exact files and check [the mirror manifest](publications/c-preservation-v1-0/SHA256SUMS.txt), [the deposited manifest](publications/c-preservation-v1-0/release/SHA256SUMS_C_PRESERVATION_v1_0.txt), and [the original ZIP checksum](publications/c-preservation-v1-0/ZIP_SHA256_C_PRESERVATION_v1_0.txt). [CITATION.cff](publications/c-preservation-v1-0/CITATION.cff) and [the publication record](publications/c-preservation-v1-0/PUBLICATION_RECORD.json) give the citation and file identities.

## 1=1 · Working paper v0.1

Kotov, I. (2026). *1=1. Does Retaining the Original Instance Matter in Defensive Deception?* (Version 0.1). Working paper. Zenodo. [10.5281/zenodo.25429065](https://doi.org/10.5281/zenodo.25429065).

Both language editions share this version DOI. Use [the concept DOI](https://doi.org/10.5281/zenodo.25429064) for the work across versions. At a fixed commit, verify [the mirror](publications/one-equals-one-v0-1/SHA256SUMS.txt) from the [package directory](publications/one-equals-one-v0-1/README.md), then verify the four documents from the [deposited checksum list](publications/one-equals-one-v0-1/release/SHA256SUMS.txt) inside `release/`.

[Publication record](publications/one-equals-one-v0-1/PUBLICATION_RECORD.json) · [CITATION.cff](publications/one-equals-one-v0-1/CITATION.cff) · [All Rights Reserved](publications/one-equals-one-v0-1/RIGHTS.md).
