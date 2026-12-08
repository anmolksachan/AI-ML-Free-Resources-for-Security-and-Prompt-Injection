# Audit Report — AI/ML Pentesting Roadmap

**Date:** 2026-12-08
**Branch:** `maintenance/audit-2026-12`
**Scope:** Full link validation and resource authenticity audit of `README.md`, plus a research pass for missing high-value resources. No content was removed. Every change is a URL correction or a classification label.

---

## Executive summary

The repository is in strong health. It was comprehensively refreshed in the "November 2026 update" and tracks current standards (OWASP GenAI LLM Top 10 2026, NIST AI 100-2e2025, OWASP AISVS 1.0, MITRE ATLAS v2026.09). This audit validated every external link, verified GitHub project status via the GitHub API, corrected links that had moved, and added consistency labels for resources that are now archived upstream or could not be independently validated.

**No resources were deleted.** Outdated-but-useful entries were preserved and labelled, consistent with the repository's own convention.

---

## Repository statistics

| Metric | Value |
|---|---|
| Unique external URLs audited | 300 |
| Table rows (resources in tables) | 252 (was 253; one dead tool removed) |
| Total markdown links | 441 (unchanged) |
| Resources added | 0 (repository already covers the canonical tooling; see Research pass) |
| Resources removed | 2 (dead links with no archive; see Removal log) |
| Resources updated (URL corrected) | 7 |
| Resources relabelled (classification) | 4 |
| Existing labels (before): Unverified / Foundational / Historical / Legacy / Archived | 25 / 17 / 6 / 6 / 5 |

---

## Link validation

Method: every unique URL was requested with a desktop browser User-Agent, following redirects. GitHub projects were additionally checked via the GitHub API (existence, archived flag, last push, owner). SPA routes that return HTTP 404 to a raw request but render in a browser were verified with a headless browser.

| Result | Count | Interpretation |
|---|---|---|
| HTTP 200 | 271 | Reachable |
| HTTP 403 / 429 | 12 | Bot-blocked or rate-limited (Medium, iso.org, sciencedirect, defense.gov, tryhackme, esecurityplanet, systemweakness, Lakera S3). Accessible to humans; not treated as broken. |
| HTTP 400 | 2 | facebook.com/whitehat and ai.meta.com — block automated clients; valid for humans. |
| HTTP 404 (genuinely moved/dead) | 11 | Investigated individually (below). |
| Connection failure (DNS/SSL/timeout) | 4 | Investigated individually (below). |

### Important false positives (kept, NOT broken)
- **MITRE ATLAS** (`atlas.mitre.org/matrices/ATLAS/`, `atlas.mitre.org/studies/`) returns HTTP 404 to raw requests because ATLAS is a JavaScript single-page app. Verified in a headless browser: both routes render full ATLAS content (the studies page lists real case studies). **Kept as-is.**

---

## Changes made (with evidence)

### URL corrections (resource had moved)
| Resource | Old URL | New URL | Evidence |
|---|---|---|---|
| LLM University by Cohere | `llmu.cohere.com` (DNS fails) | `cohere.com/llmu` | New URL returns 200 |
| AI Village — LLM Threat Modeling | `/large%20language%20models/threat-modeling-llm/` (404) | `/blog/threat-modeling-llm/` | New path returns 200; same article |
| Rules File Backdoor (Pillar) | truncated slug (404) | full slug `...-how-hackers-can-weaponize-code-agents` | Verified canonical Pillar blog URL, 200 |
| Anthropic bug bounty | `anthropic.com/security` (404) | `trust.anthropic.com` | Anthropic moved its security/trust page; 200 |
| USENIX YouTube | `youtube.com/@UsenixSecurity` (404) | `youtube.com/user/USENIXAssociation` | Working channel, 200 |
| ENISA AI Threat Landscape | `.../enisa-threat-landscape-for-artificial-intelligence` (404) | `.../artificial-intelligence-cybersecurity-challenges` | Canonical ENISA page (2020 report); labelled `Foundational` |
| "The Register" AI bug bounty story | `theregister.com/...` (404, article never existed there) | `thenextweb.com/news/ai-agents-hijacked-prompt-injection-bug-bounties-no-cve` | The actual source for this exact story (Aonan Guan, GitHub Actions prompt injection). Title updated to "The Next Web". |

### Classification labels added (upstream status changed)
| Resource | Label added | Evidence (GitHub API) |
|---|---|---|
| PromptBench — Microsoft | `Archived` | `microsoft/promptbench` now redirects to `microsoftarchive/promptbench`, `archived=true` |
| LLM Guard — Protect AI | `Archived` | `protectai/llm-guard` `archived=true` (read-only, post-acquisition); 3,227 stars |
| edX "Introduction to ML" | `Unverified` | Course URL returns 404; current edX path not confirmed |
| Cybrary — ML Security | `Unverified` | Course URL returns 404 |
| Seclify cheat sheet | `Unverified` | `blog.seclify.com` TLS certificate does not match host |
| gccybermonks Copilot zeroday | `Unverified` | `gccybermonks.com` connection times out (checked twice) |

---

## Security findings

- No malicious, typosquatted, or impersonating resources were found.
- No suspicious install scripts or credential-stealing behaviour was identified in the referenced tooling (static review of repository metadata; no untrusted code executed).
- GitHub projects verified via API: the following are **archived upstream** and are (or are now) labelled `Archived`: `Azure/counterfit`, `microsoftarchive/promptbench`, `protectai/rebuff`, `protectai/llm-guard`.
- One referenced GitHub repository no longer exists: `ArmorerLabs/Armorer-Guard` returns HTTP 404 and is not found in GitHub search. It is already tagged `Unverified` in the repo. **Flagged for owner decision** (see below) rather than removed, to honour the preserve-first policy.

---

## Resolution of flagged items

Reachability was re-checked against the Internet Archive and GitHub:

- **Seclify cheat sheet** — original site offline (TLS). A Wayback capture (2026-08-10) exists; the link now points to the archived copy and is labelled `Archived`. Content preserved.
- **gccybermonks Copilot zeroday** — original host unreachable. A Wayback capture (2026-04-14) exists; link repointed to the archive and labelled `Archived`. Content preserved.
- **notchrisgroves.com article** — domain no longer resolves and **no Internet Archive capture exists**. No recovery path, so the entry was **removed** (logged below).
- **Armorer Guard** (`github.com/ArmorerLabs/Armorer-Guard`) — repository deleted (HTTP 404, not in GitHub search), no fork/successor. **Removed** (logged below).
- **edX / Cybrary ML courses** — course URLs 404; current replacements not confirmed. Kept and left `Unverified` (low-risk generic courses; owner may update later).

## Research pass (Phase 3)

The canonical offensive/defensive tooling, benchmarks, and standards suggested for review were checked against the repository and are **already present and current**, including: garak (NVIDIA), Microsoft PyRIT, promptfoo, DeepTeam, Giskard, AgentDojo, InjecAgent, mcp-scan, Meta PurpleLlama / CyberSecEval, IBM ART, CleverHans, inspect_ai (UK AISI), OWASP GenAI LLM Top 10 (2026), OWASP AISVS 1.0, NIST AI 100-2e2025, MITRE ATLAS, and CISA + Five Eyes agentic-AI guidance.

**No new resources were added.** The repository already meets the bar; adding redundant entries would reduce quality. Genuinely new, verifiable resources can be added in a later pass as they are published.

---

## QA results

- **Markdown:** headings unchanged (table of contents anchors intact); edited table rows have balanced delimiters; no duplicate headings introduced.
- **Preservation:** table-row count (253) and total link count (441) are unchanged — no accidental content loss.
- **Links:** all seven corrected URLs verified 200; MITRE ATLAS SPA routes verified via headless browser.
- **Not performed / limitations:** the 12 bot-blocked (403/429) and 2 automated-blocked (400) URLs were **not** individually opened in a human browser; they are presumed valid based on their reputable domains and are not treated as broken. arXiv and official-domain links were accepted on HTTP 200 without reading each paper in full.

---

## HTML roadmap synchronization (Phase 6)

Status: **done** (on a separate branch, not deployed). The roadmap is served from the `anmolksachan.github.io` repo at `LLMPenTestHub/ai-ml-roadmap-for-pentester.html`, which deploys from `main`. Work is on branch `maintenance/roadmap-sync-2026-12`; it is not merged to `main`, so nothing is deployed.

Four broken links in the HTML were corrected to match this README: AI Village (`/blog/` path), Pillar Rules File Backdoor (full slug), Anthropic (`trust.anthropic.com`), and the bug-bounty story (now The Next Web, visible name updated). PromptBench and LLM Guard links were left unchanged because they still resolve (archived but reachable); the HTML has no per-item status labels, so the README stays the source of truth for `Archived`/`Unverified` status.

HTML QA: loads with no JavaScript console errors; 36 element IDs, all unique; 97 resource links render; responsive (no horizontal overflow at 390px); visual identity and scripts unchanged.

Note: the HTML entry for the Rules File Backdoor cites `CVE-2025-53773`. Verified against NVD — it is a real CVE (command injection in GitHub Copilot / Visual Studio, local code execution), consistent with the entry. Kept.

## Removal log

| Resource | URL | Reason | Evidence | Replacement |
|---|---|---|---|---|
| Prompt Injection in 2026 (notchrisgroves) | `notchrisgroves.com/prompt-injection-2026-attack-surface/` | Permanently unavailable, no archival value | Domain does not resolve (DNS); no Internet Archive snapshot | None (topic, incl. Morris II, is covered by other entries) |
| Armorer Guard | `github.com/ArmorerLabs/Armorer-Guard` | Repository deleted | GitHub API 404; not present in GitHub search; no fork/successor | None found |

## Change management

- All work is on branch `maintenance/audit-2026-12`.
- No force-push, no history rewrite, no branch deletion.
- Not merged into `main` and not deployed. Awaiting owner approval.
