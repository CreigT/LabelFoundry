# LabelFoundry Delivery Spec: Free Sample and Paid Bundles

Sponsored by CREIGNIFICENT LLC · Spec written Dec 7, 2026 · Early-access page: https://labelfoundry-early-access.vercel.app

This page tells you exactly what LabelFoundry offers: a **free 10-row sample** you can download now, and **paid bundles at $5 per 1,000 rows** that are **coming soon** and not on sale yet. The counts below were counted from the actual data files in our private repositories at the pinned commits shown. Where the early-access page used to show a different number (117 SOC rows, 299 Engine rows), the count in this spec is the real one.

## 1. What is offered

There are two tiers.

| Tier | Price | Status | What you get |
|---|---|---|---|
| **Free sample** | $0 | **Available now** | 10 SOC v0.2 rows (5 phishing, 5 ransomware) in one JSONL file, `labelfoundry_free_sample_10.jsonl`, instant download, no payment and no email |
| **Paid bundles** | **$5 per 1,000 rows**: 1,000 rows for $5, 2,000 rows for $10, 5,000 rows for $25 | **Coming soon.** Not purchasable yet | A single merged JSONL file holding the number of rows in the bundle you bought, delivered as the snapshot you paid for |

### 1a. Free sample (available now)

- **File:** `labelfoundry_free_sample_10.jsonl`
- **Download:** https://labelfoundry-early-access.vercel.app/labelfoundry_free_sample_10.jsonl (instant download, no payment, no email, no sign-up)
- **License notice:** https://labelfoundry-early-access.vercel.app/labelfoundry_free_sample_10_LICENSE.txt
- **Contents:** 10 rows, 5 phishing and 5 ransomware, taken from the merged SOC v0.2 file. For each label, the 5 rows with the lowest ids were chosen. Each sample row is a byte-for-byte copy of its row in the merged file. The rows are in ascending id order.
- **Size:** 16,723 bytes, sha256 `0205753bd537727917052f937efa661fdd06469bd14411473d77553bd854000f`
- **Source:** `CreigT/labelfoundry-paperclip`, `releases/v0.2/soc_threat_descriptions_v0.2.jsonl` at commit `299661bf2e87ec09265333af526d4d054a6df5e7`

| # | Sample id | Label |
|---|---|---|
| 1 | `LFG-2026-000001` | phishing |
| 2 | `LFG-2026-000002` | ransomware |
| 3 | `LFG-2026-000003` | ransomware |
| 4 | `LFG-2026-000004` | phishing |
| 5 | `LFG-2026-000005` | ransomware |
| 6 | `LFG-2026-000006` | phishing |
| 7 | `LFG-2026-000007` | ransomware |
| 8 | `LFG-2026-000008` | ransomware |
| 9 | `LFG-2026-000009` | phishing |
| 10 | `LFG-2026-000011` | phishing |

### 1b. Paid bundles (coming soon, not purchasable yet)

- **Rate:** $5 per 1,000 rows, kept exactly.
- **Bundles:** 1,000 rows for $5, 2,000 rows for $10, 5,000 rows for $25.
- **When it opens:** only when the combined row count (SOC v0.2 + Engine Q&A) crosses **1,000**. It is **420** now (102 + 318). Tonight's midnight Engine run is the first data point toward that. There is no payment link on the early-access page.
- **Format:** each bundle is delivered as a **single merged JSONL file** (UTF-8 text, one JSON record per line).
- **Schema:** each record keeps its own documented schema, unchanged (see section 2). SOC records and Engine records have different fields, so they can be told apart without adding any field:
  - a SOC v0.2 record has `id` (starting `LFG-2026-`), `text` and `label`;
  - an Engine Q&A record has `question` and `answer` and no `id`.
  - Caveat: both schemas have a field named `source`, but it means different things. In SOC records it is always `grounded`. In Engine records it is the path of the source document. Use `id`/`label` versus `question`/`answer`, not `source`, to tell them apart. No schema has been changed.

### 1c. Current inventory (toward 1,000)

| Dataset | What it is | Rows | Labels |
|---|---|---|---|
| `soc_threat_descriptions_v0.2.jsonl` | Short SOC-analyst descriptions of phishing and ransomware activity, each tied to one passage from a public MITRE, CISA or NIST document, with an exact quote from that passage | **102** | 50 phishing, 52 ransomware |
| `label_foundry_dataset.jsonl` | Question-and-answer pairs written from public MITRE, CISA and NIST documents | **318** | No label field. These are Q&A pairs, not phishing/ransomware records |

**Total: 102 + 318 = 420 rows toward 1,000.**

### Source of each file (pinned)

| File | Private source | Commit | Snapshot (commit time, PT) |
|---|---|---|---|
| `soc_threat_descriptions_v0.2.jsonl` | `CreigT/labelfoundry-paperclip`, `releases/v0.2/soc_threat_descriptions_v0.2.jsonl` (sent as-is) | `299661bf2e87ec09265333af526d4d054a6df5e7` | Dec 7, 2026, 5:14 PM PT |
| `label_foundry_dataset.jsonl` | `CreigT/LabelFoundry-Engine`, `data/generated/label_foundry_dataset.jsonl` (sent as-is) | `4239ddb511b548a85e187a480cfe0615fd428867` | Dec 7, 2026, 12:12 AM PT |

The SOC v0.2 file you receive is the single file `releases/v0.2/soc_threat_descriptions_v0.2.jsonl` in the private repo: 172,413 bytes, sha256 `3532cbb456bd6a4c1b3d77ed1393843d5e46a216bf071879d9a90df2cd3a24a7`. It was merged from the 12 staged batch files in `staging/grounded/` (in file-name order), with no rows changed (ids `LFG-2026-000001` to `LFG-2026-000102`, 102 unique ids, no duplicate rows). v0.2 is unreviewed and is not a published release.

### Counts differ from the early-access page

| Dataset | Early-access page said (before the Dec 7 redesign) | Real count at pinned commit | Difference |
|---|---|---|---|
| SOC threat descriptions v0.2 | 117 rows | **102 rows** (50 phishing, 52 ransomware) | 15 fewer |
| LabelFoundry Engine Q&A pairs | 299 rows | **318 rows** | 19 more |

- **117:** no data file in the private repos holds 117 v0.2 rows. Across all 17 commits of the Paperclip repo, the staged files peak at 102 rows. The private repo's own `releases/v0.1/DATA_CARD.md` and `releases/v0.1/CHANGELOG.md` also say 117. Rows that exist only on a local computer and were never pushed would not show up here (not checked).
- **299:** this was the real Engine count at commit `7064fad` (Nov 28, 2026, 12:17 AM PT). The nightly runs have added 19 rows since then, all marked as passing the truth test. All 299 earlier rows are still there unchanged.

### Not included

- The public, gated v0.1 set (49 SOC descriptions: 25 phishing, 24 ransomware) on Hugging Face. Anyone can request it there for free. It is not part of the free sample or the paid bundles.
- Rejected rows and truth-test reports. These are internal and are not sent.

## 2. Schema

### File 1: `soc_threat_descriptions_v0.2.jsonl`

All 12 fields appear in all 102 records.

| Field | Type | Meaning |
|---|---|---|
| `id` | string | Record id, `LFG-2026-` plus 6 digits |
| `text` | string | The SOC-style description, written by the local model `llama3.1:8b` from the source passage |
| `label` | string | `phishing` or `ransomware` |
| `source` | string | Always `grounded` |
| `source_id` | string | Which public document the passage came from (for example `MITRE-ATTACK-ENT`, `CISA-STOPRANSOMWARE-GUIDE`) |
| `source_title` | string | Title of that public document |
| `source_url` | string | Link to that public document |
| `source_sha256` | string | Fingerprint (sha256) of the source text file the quote was checked against |
| `passage_id` | string | Which passage inside the source document |
| `quoted_span` | string | An exact, word-for-word quote from that passage |
| `attack_ids` | list of objects | MITRE ATT&CK techniques found in the passage, each with `id` and `name`. Can be an empty list (empty in 55 of 102 records) |
| `metadata` | object | How the record was made and checked: `agent_id`, `created_at`, `batch_id`, `brief_id`, `model`, `generator_version`, `passage_line`, `attempt`, `seed`, and `fact_check` (with `passed`, `checked_at`, `checks`, `model_support`) |

Example record (shortened: the `metadata.fact_check` block is left out here but is in the file):

```json
{"id": "LFG-2026-000064", "text": "Phishing for information may involve evasive techniques. Analysts should look for removal or manipulation of emails or metadata/headers from compromised accounts.", "label": "phishing", "source": "grounded", "source_id": "MITRE-ATTACK-ENT", "source_title": "MITRE ATT&CK Enterprise (STIX 2.1 bundle, mitre/cti)", "source_url": "https://raw.githubusercontent.com/mitre/cti/master/enterprise-attack/enterprise-attack.json", "source_sha256": "082996be65359f9950c6d008cf009e2000bc80b41b2494768d781025f457ece0", "passage_id": "MITRE-ATTACK-ENT#p0051", "quoted_span": "Phishing for information may also involve evasive techniques, such as removing or manipulating emails or metadata/headers from compromised accounts being abused to send messages (e.g., Email Hiding Rules).", "attack_ids": [{"id": "T1598", "name": "Phishing for Information"}], "metadata": {"created_at": "2026-11-02T09:04:28.248668+00:00", "batch_id": "NIGHTLY-20261102-010001", "model": "llama3.1:8b", "generator_version": "grounded-v1.0"}}
```

### File 2: `label_foundry_dataset.jsonl`

| Field | Type | Meaning | Present in |
|---|---|---|---|
| `question` | string | The question | 318 of 318 |
| `answer` | string | The answer written by the local model | 318 of 318 |
| `source` | string | Path of the public source document the Q&A came from | 318 of 318 |
| `model` | string | The local model used (always `llama3.1:8b`) | 318 of 318 |
| `generated_at` | string | When the record was generated (UTC timestamp) | 318 of 318 |
| `review_status` | string | Always `unreviewed` | 318 of 318 |
| `truth_test` | string | `passed` when the record passed the automated truth test | 276 of 318. **Missing in 42 records**, all generated on Oct 26, 2026 PT, before this field was added |

Known data quirks in this file:
- 16 records repeat a question that appears in another record (302 unique questions). No two records are fully identical, and no question-and-answer pair is repeated.
- Some early answers repeat a sentence from the source in quotation marks.

Example record:

```json
{"question": "What is a recommended mitigation for privileged and remote access?", "answer": "Enforce multi-factor authentication for all accounts, especially privileged and remote access.", "source": "data/sources/mitre_t1078.txt", "model": "llama3.1:8b", "generated_at": "2026-10-27T03:19:45.527701+00:00", "truth_test": "passed", "review_status": "unreviewed"}
```

## 3. License

Both files are for **non-commercial use under CC BY-NC 4.0** (https://creativecommons.org/licenses/by-nc/4.0/).

- **Allowed:** use, share and adapt the data for non-commercial purposes, as long as you credit LabelFoundry (sponsored by CREIGNIFICENT LLC).
- **Not allowed:** commercial use, such as selling the data, putting it in a paid product, or using it in paid business services, without a separate license.

For a business license, email Creignificent@gmail.com.

## 4. What "unreviewed" means

**It means:**
- The records were written by a machine (the local model `llama3.1:8b`).
- They passed automated quality gates and truth tests, where that is recorded. In the SOC v0.2 file, all 102 records carry a passing truth-test result, and each one's quote appears word for word in its source passage and source document. In the Engine file, 276 of 318 records are marked as passing the truth test. The other 42, all generated on Oct 26, 2026 PT, have no truth-test field, so their truth-test result is not recorded in the file.
- A person has **not** read and checked them line by line.

**It does not mean:**
- There is no guarantee that every record is accurate, well written or complete. In the Engine file, 42 records do not carry a `truth_test` field, and some questions repeat.
- The records are not real incidents.
- The data is not for making production security decisions.

## 5. Snapshots, no update window

The 30-day update window is **dropped entirely**. A paid bundle is a one-time snapshot: you get the rows in the file as they are when it is delivered, and there is no promise of later corrections or new rows.

## 6. How delivery works

- **Free sample:** instant download from https://labelfoundry-early-access.vercel.app/labelfoundry_free_sample_10.jsonl. No payment and no email needed.
- **Paid bundles:** not on sale yet. When they open, delivery is planned to be **manual**: after payment is confirmed, we email a download link for the single merged JSONL file to the email given at checkout, **within 2 business days**. There is no instant download for paid bundles.
- **No Hugging Face access is included.** Paying does **not** grant access to the gated Hugging Face dataset `TcCreig/labelfoundry-soc-threat-descriptions`. Hugging Face access requests are approved by hand by the owner.

## 7. Contact

Contact: Creignificent@gmail.com

---

Developed by Terrence Creig
Sponsored by CREIGNIFICENT LLC
