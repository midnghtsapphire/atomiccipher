# Reviewer Packet

## Purpose

Independent confirmation that the published values are recorded correctly from their cited sources. This is a **record-verification** review, not a decipherment endorsement.

## Access lanes

| Lane | Materials | NDA |
|---|---|---|
| **Public lane (free colleague review)** | This repo + Zenodo records only | Not required — everything here is already public |
| **Confidential lane (paid formal review)** | Public materials + unpublished candidates | **Required** — see `docs/NDA-REVIEWER.md`; NDA signed before access |

## Materials provided to reviewers

**Public materials (both lanes):**

1. The values table (recorded values + provenance tier per field)
2. The source references (cited editions, museum registers)
3. The image-quality audit output (usable vs flagged images)
4. The test matrix runner results (GORILA-legacy vs WHOLE, branches, views)

**Confidential addition (confidential lane only):** the unpublished candidates, provided only after the NDA (`docs/NDA-REVIEWER.md`) is signed.

## What to confirm

| Check | Method | Pass condition |
|---|---|---|
| Record fidelity | Compare published value to cited source | Value matches what is recorded in the source |
| Structural consistency | Re-run constraint checks | No contradictions within the matrix |
| Evidence hygiene | Audit flagged images | Flagged images absent from evidence layer |
| Gap honesty | Read the gap log | Missing data is logged as missing |

## Review lanes

### Free colleague review (public lane)
Scholar colleagues review as professional courtesy using only public materials. Recognized by name in the acknowledgments of the final paper, per their preference.

### Paid independent review (confidential lane)
Freelance PhD reviewers (e.g., via Kolabtree or similar) engaged hourly for a formal confirmation report with signature and affiliation. NDA required before access to unpublished candidates.

## Deliverable

A short signed report: what was checked, what passed, what failed, notes. The report may be published by the reviewer; it must not reproduce confidential materials. No endorsements of decipherment claims required or expected.
