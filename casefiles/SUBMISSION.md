# Round 1 submission checklist

Round 1 closed **2026-11-16 08:45 CET** (Nov 15, 11:45 pm PT).

> **Status 2026-11-26: submitted.** The operator confirms Round 1 was submitted
> manually before that deadline (no portal receipt is saved in this repo).
> Finalists are announced 2026-11-27; Round 2 is finalists-only. The checklist
> below is kept as the record of what was prepared.

Deliverables: a proposal PDF (≤ 1 MB) and a Pre-test Skill ZIP (≤ 10 MB zipped
and uncompressed, ≤ 1 MB per file, ≤ 100 files).

## Ready in this repository

- `physis-casefiles-round1.zip` — extracts to `physis-casefiles/` (directory
  name matches the frontmatter `name`; the official checker rejects a mismatch
  with `SKILL_NAME_MISMATCH`). 5.9 KB zipped, 12.7 KB uncompressed, 3 files.
  Re-verified with the official checker: `static-pass`, 0 errors, 0 warnings.
- `physis-casefiles-proposal.pdf` — A4, 3 pages, 48 KB; the ten answers total
  484 substantive words (limit 500).
- `check-result.json` — the checker output for the current skill.
- `proposal.md` — the same ten answers in Markdown, mapped to the ten official
  Devpost questions.

## Owner steps (cannot be done by the agent)

1. Register on https://ugreenhackathon.devpost.com/ ("Join Hackathon") and
   confirm eligibility (Italy is on the eligible Europe list; individuals or
   teams of up to three).
2. Open the submission form and read the ten questions verbatim. The proposal
   already answers the ten official questions confirmed on the Devpost page;
   adjust wording only if the live form differs.
3. Check the track selection (all prizes are open to every track).
4. Upload `physis-casefiles-proposal.pdf` and `physis-casefiles-round1.zip`.
5. Complete team consent / member fields if applicable (excluded from the
   500-word limit).
6. Save the draft, review, then submit before the deadline.

## Before submitting, confirm

- The disclosure in `skill/physis-casefiles/SKILL.md` ("Development and
  attribution") matches the tools actually used. It currently names the free-pi
  CLI agent and its free-tier model providers. Update it if any other AI tool
  contributed.
- No UGREEN kit files, catalogs, credentials or third-party code are bundled in
  the ZIP.
- The proposal does not claim NAS execution: Round 1 does not require it, and
  the current text says so explicitly.
