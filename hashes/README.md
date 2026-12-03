# Integrity Manifests

This directory contains SHA-256 integrity manifests for the Advanced Global Intelligence stack.

## Files

- `KOTOV_PRINCIPLE_L4_BOUND_EXPERIENCE_v0.1.1.sha256` — SHA-256 manifest for:
  - `official/KOTOV_PRINCIPLE_L4_BOUND_EXPERIENCE.md`
  - `official/KOTOV_PRINCIPLE_L4_BOUND_EXPERIENCE_v0.1.1.pdf`

- `SHA256SUMS_qubit_state_c_v0.1_2026-05-08.txt` — scoped integrity manifest for Qubit-state `c` (`c[q]`) v0.1 concept document and PDF.

- `SHA256SUMS_v1.1.txt`
  Canonical integrity manifest for release v1.1.

- `SHA256SUMS_v1.1_addendum_2026-01-20.txt`
  Post-release architectural additions (non-normative).

- `SHA256SUMS_stack_v2.0.txt`
  Cross-repository integrity manifest covering the full SER / AGI architectural stack.

- `SHA256SUMS_beacon_v0.1_2026-03-10.txt`
  Beacon Profile v0.1 integrity manifest (`protocols/beacon/`).

- `SHA256SUMS_arq_crosslinks_2026-03-25.txt`
  Additive cross-repo discoverability links from AGI to the canonical ARQ entry in SER.

- `SHA256SUMS_arq_cq_crosslinks_2026-05-10.txt`
  Scoped integrity manifest for AGI pointer/context updates that link Qubit-state `c` (`c[q]`) to the SER-hosted ARQ `c[q]` integration addendum.

- `SHA256SUMS_arq_cq_doi_crosslinks_2026-05-10.txt`
  Scoped integrity manifest for AGI DOI pointer updates that link the SER-hosted ARQ `c[q]` integration addendum to its Zenodo DOI.

- [SHA256SUMS_cetus_volume_i_crosslinks_2026-12-03.txt](SHA256SUMS_cetus_volume_i_crosslinks_2026-12-03.txt) — integrity manifest for the seven CETUS navigation files.

- `SHA256SUMS_ea_l4_eatp_2026-03-28.txt`
  Canonical EA-L4 / EATP package manifest for `protocols/ea-l4-eatp/`.

- `SHA256SUMS_ea_l4_eatp_root_entry_2026-03-28.txt`
  Root-entry polish manifest for `START_HERE.md`, `MACHINE_ENTRY.md`, and aligned AGI navigation files.

- `SHA256SUMS_dea_2026-03-28.txt`
  Canonical DEA package manifest for `protocols/dea/` and aligned AGI navigation updates.

- `SHA256SUMS_protocol_topology_2026-03-28.txt`
  One-page protocol topology map plus aligned root navigation updates.

- `SHA256SUMS_dea_root_parity_2026-03-28.txt`
  DEA root-entry parity fix for `START_HERE.md`, `MACHINE_ENTRY.md`, and aligned hash navigation.

## Notes

- Hashes follow the standard format:  
  `<sha256>  <relative path>`

- Cross-repository paths are canonical and stable.
- Stack manifests do not alter normative scope of prior releases.
