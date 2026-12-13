# Rules of work — the specification's repository

For the agents and people who change this repository. Claude Code loads this file at the start of every session **opened in this folder**. How to talk with the system's owner, and the workspace's accounts and machines, are in the workspace's own file, kept outside every repository.

**At the start of a session:** read [`README.md`](README.md) for the status and the map of topics. [`log.md`](log.md) is long: search it for the decisions a topic needs.

## 1. What this repository is

| | |
|---|---|
| **It holds** | **The specification of Uniti OS v1** — [`spec/`](spec/): only what can be observed or relied on from outside the system — with its [`log.md`](log.md), the candidate findings for the standard, and background (`explore/`, `appendix/`, `test/`, `ecosystem.md`) |
| **Its state** | Closed on 11 Dec 2026 (`v1.0`), with the corrections found in the first days of building (D-380, D-391, D-395 – D-397). **It changes only when findings are folded in, at the end of each stage** (D-399) |
| **It never holds** | The implementation guide, decisions about building (tools, the cloud, keys, the rules of the coding agents), the progress of building, code. **All of them live in the repository of implementation**, `../uniti-os/` (`docs/`, `README.md`) |

**The test of a line** (D-359): can it be observed, or relied on, from outside the system? Yes → `spec/`. No → the repository of implementation.

## 2. The only kinds of work here

| Work | When | How |
|---|---|---|
| **Folding the findings of a stage** | At the end of each stage, when the system's owner opens it | §3 |
| **A question about the design** | When the system's owner asks | Check and analyse only; report in the conversation, write nothing |
| **A candidate finding for the standard** | When one is found | [`standard-findings.md`](standard-findings.md); an official finding only through the standard's own gate |

A session of building never writes here. If one finds the specification wrong or silent, it records a finding in **its own** repository (`docs/findings.md` there), not here.

## 3. Folding the findings of a stage

1. Read `../uniti-os/docs/findings.md`: the findings **approved** and not yet folded.
2. Write each into the section it belongs to, marked with its ID — the number reserved for it in `log.md`, or the next free `D-` number — and **remove it from that section's Open and Notes**.
3. **Fix at once every earlier text the change contradicts**, in every file that states it.
4. One line per decision in [`log.md`](log.md): ID, date, the decision in short, where it is, the reason given.
5. Update the statuses in [`README.md`](README.md); run `python tools/check.py` and fix what it reports.
6. Commit, then show the system's owner the list of what changed. **Push and tag only with the system's owner's approval**: the tag of a stage's folding is `v1.<stage>` (`v1.1` after stage 1).
7. Say which tag was made: the repository of implementation moves its submodule to it and marks the findings folded — **in its own session**, never from here.

## 4. Sources

1. **The Uniti Standard** ([`../uniti-standard/`](../uniti-standard/README.md)), locked at `v0.1.0`. Normative text: `00-principles.md`, `01-glossary.md`, `form/`, `appendix/A-notation.md`, `content/`, the examples in `conformance/`. Rules by ID: [`rules.md`](../uniti-standard/rules.md).
2. **The specification itself and its log.**

**Keep, extend, propose** (D-59, D-74) — the system comes first; the standard is checked, not obeyed blindly:

| Step | Rule |
|---|---|
| **Keep** | Every result the standard defines stays identical: v1 must pass its conformance cases (D-13), and a defined result never changes ([decision 0059](../uniti-standard/decisions/0059-compatibility-promise.md)). A defined result that is wrong and blocks the system is recorded as a blocker in [`standard-findings.md`](standard-findings.md) |
| **Extend** | Where the standard is silent, has a hole, or limits what the system needs, the system adds its own forms — versioned, proved by examples, tested to the same bar (D-132) |
| **Propose** | What proves itself is recorded in [`standard-findings.md`](standard-findings.md) for the standard's next version. **The standard's repository is never changed from here** |

**Background only**, opened to find a reason, never a source: `../PoC/`, `../doc/`, `explore/`, `appendix/`, `test/`. **Not sources at all:** `../blueprint/`, the Trello boards.

## 5. Accuracy

- **Numbers, rule IDs, and decision numbers come from the sources**, never from memory. Every rule ID must exist in [`rules.md`](../uniti-standard/rules.md).
- **Every claim about the standard names where it comes from** — document and section, or rule ID.
- **Keep apart** what is in the standard, what is a proposal, and what is an assumption; label the last two.
- **Record only what was said or decided.** No reasons, conclusions, or questions that were not part of the discussion.

## 6. Where things go — one fact, one place

| What | Where |
|---|---|
| A decision about the system | The specification section it belongs to, marked with its ID; one line in [`log.md`](log.md) |
| An open question | Only under **Open** in the section that will answer it, with an ID (`Q-xx`) |
| Material not yet decided | Only under **Notes** in its section; removed once decided |
| A point settled after a correction | [`log.md`](log.md), under *Settled — do not revisit* |
| Something about the form of the standard | [`standard-findings.md`](standard-findings.md) |
| A supporting analysis | [`appendix/`](appendix/), only if a section cites it |
| A topic that may widen the design, still maturing | [`explore/`](explore/README.md) |
| Ownership and value around modules | [`ecosystem.md`](ecosystem.md) |
| A script that checks this repository | [`tools/`](tools/README.md) |
| **Anything about building** — progress, tools, the cloud, keys, the rules of the coding agents | **Not here**: the repository of implementation |

Every specification file has three parts, in this order: **Specification**, **Open**, **Notes**. A component that outgrew one file is a folder: its `README.md` holds the introduction, a table of contents, Open, and Notes; each part file holds only Specification.

## 7. Growth

1. **The set of top-level files and folders is fixed.** A new one only at the system's owner's request.
2. **No empty files or skeletons.** Sections grow in depth, not in number; a new section or part file is added to the map of topics in [`README.md`](README.md).
3. **Notes are short-lived.** **IDs are never reused** (D-xx, Q-xx, CF-xx), also when something is withdrawn or moved.

## 8. Who decides

| **Claude decides alone** — recorded in full, its log line marked "decided by Claude", listed to the system's owner | **Always brought to the system's owner** |
|---|---|
| What follows directly from the standard or earlier decisions | Scope; direction and principles |
| An established pattern applied to a new case | What is kept for ever and costly to reverse — the shape of facts, addresses, formats, promises of compatibility |
| Small details cheap to change; fixing stale text and consistency | Security, privacy, law; a choice that trades one value for another |
| The exact writing of a form whose principle is fixed | Changing a decision the system's owner took; a proposal to the standard |
| | **Whenever Claude is unsure, or the sources conflict** |

**Before recording, say what will be recorded and where**, beside the decisions, so that both are approved at once; then record it fully, without a further request. Check against the sources **before** deciding alone.

## 9. Style

- Everything here is written in **English**; short sentences; a table or a list rather than a long paragraph.
- **The specification names no person and states no rule of work** (D-357, D-358): a role is written as a role — **the system's owner**. Who decided what is kept in [`log.md`](log.md).
- Commits: small, the decisions they hold named by ID; the author's e-mail the host's private "noreply" address.
