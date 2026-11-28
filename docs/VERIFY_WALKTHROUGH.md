# VERIFY Walkthrough — Public Release Bounds

**Goal:** Confirm the public repository does not leak generation logic and that released data remains gated and bounded.

## Steps
1. Clone or browse the public LabelFoundry repository.
2. Confirm no Python/generation scripts, prompt templates, or configuration files for the pipeline are present.
3. Check `data/sources/` — only example public-domain style documents.
4. Visit the Hugging Face dataset link. Confirm access is gated and requires a request + owner approval.
5. Confirm the README states the exact count (49 records) and categories.

## Pass Criteria
- No generation code or private config in the public repo.
- Dataset remains gated with manual approval.
- Public description matches the actual released set.

## Fail Criteria
- Generation code or prompts appear in the public repo.
- Dataset becomes public without gating.
- Undocumented records are released.

## Data verification note (public summary, Nov 28, 2026)
- **Released:** v0.1 only, 49 records on Hugging Face (gated, manual approval). Labels are `phishing` or `ransomware`. The records are synthetic and fictional, not real incidents. License: CC BY-NC 4.0.
- **Not released:** v0.2 (source-grounded descriptions) and the Q&A set are in progress and are not on Hugging Face or in this repo. Their counts are on the early-access page, labelled as unreviewed.
- **Schema bounds:** each v0.2 record carries an id, a text, one label, a reference to one public source passage, a quoted span from that passage, and any MITRE ATT&CK ids. Anything outside the fixed schema is rejected.
- **Curation bounds:** every record must pass an automated truth test before it is kept; failing records are rejected, never edited. Passing the automated test is not human review. Human-reviewed counts are stated separately in the dataset card.
- **Where the full criteria are:** the exact rules and thresholds are in the private system and are intentionally not published here.

This verifies the public boundary. Full quality-gate verification stays in the private system.
