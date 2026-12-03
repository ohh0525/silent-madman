---
title: "Skill"
type: concept
tags: [anthropic, skill, progressive-disclosure, design-pattern, self-evolving-skills]
sources: [skill]
last_updated: 2026-12-03
---

# Skill

An organized folder of instructions, scripts, and resources that Claude loads on demand when a task is relevant — turning a general model into a domain expert.

## Definition
Per [[skill]] source: Same Skill folder usable across Claude app / Claude Code / API / Agent SDK. Released as an open standard after 2025-12.

## Core Mechanism
- **Progressive disclosure (3 layers)**:
  - Layer 1 — YAML metadata (name + description) always in system prompt
  - Layer 2 — SKILL.md body loaded when task relevant
  - Layer 3 — scripts and referenced assets loaded on demand
- **Auto relevance check** — Claude scans metadata descriptions each turn; user doesn't "pick"
- **Code as first-class** — scripts allow deterministic operations (sort, render PDF, generate chart)
- **Cross-product portability** — same Skill works in multiple products

## Boundary
- **Not = prompt template** — template is per-conversation; Skill is cross-conversation, version-controlled, multi-product-shared
- **Not = fine-tuning** — Skill changes context, not model parameters
- **Not = MCP** — MCP = "connect the tool" (interface standard); Skill = "teach the model how to use the tool"

## Practical Use
| Use Skill | Use Prompt / Project |
|---|---|
| Cross-team / multi-product domain workflow | One-off, temporary input requirement |
| Complex tasks needing executable scripts | Static reference knowledge (glossaries) |
| Dynamic relevance activation | Always-on rules for every session |

## Skills stop being hand-curated — the source changes, the structure doesn't *(ledger row 11-10A; applied 2026-11-10)*

> **Draft annotation, pending ingest.** Not yet backed by a source page in this wiki — verified against live sources on 2026-11-10 (recorded in `.workbuddy/memory/concept-radar/2026-11-10.md`, candidate 1; ledger row **11-10A**). Remove this banner when the material is ingested and human-reviewed, and move the source slug into the frontmatter `sources` field.

This page defines a Skill as an **organised folder a developer writes and curates**. Within one week (2026-11-02 → 11-05) three teams that do not cite each other each shipped a version in which the library **writes and revises itself from execution experience**:

| System | What it compiles into a Skill | Measured (author-reported) |
|---|---|---|
| **ScienceCUA** (`arXiv:2611.03238`, Daiqiang Li + 9, cs.AI, v1 2026-11-02) | Software documentation → inferred operational trajectories → reusable Skills; command catalogs kept separately as References | Initial Skills + References **+7.23 pp** task success; execution-guided self-evolution raises total gain to **+17.12 pp**. ScienceBoard-VE keeps evolution and test tasks **disjoint** so the library cannot memorise the exam. |
| **Evolver** (`arXiv:2611.07595`, Haoyang Zhang + 5, cs.SE + cs.AI, v1 2026-11-05) | Agent exploration traces → structured **Gene** assets, retrieved and revised by feedback, on top of existing harnesses | 320 paired executions: **83.13% → 87.50% (+4.38 pp)** success, tokens **−24.24%**; among 265 both-success pairs **−17.57%** tokens. Tested on Claude Code and Codex. |
| **EvoML** (`arXiv:2611.04180`, Zixiao Zhao + 9, cs.AI, v1 2026-11-03, ICSE 49th) | A post-run **Curator** consolidates recovered scripts and guidance into the skill library, behind a validation-gated harness | Full automation and best final model quality on eight datasets / six task types (qualitative in the abstract). |

**The shared design answer is the admission gate.** ScienceCUA updates the library *only after repeated validation in real environments*; Evolver is feedback-guided; EvoML is validation-gated. That is precisely the governance response to the 11-07A finding that **a benign procedural asset has no anomaly to detect** (accuracy and unsafe-operation rate rose by the same +10.3 pp): detection-style defences cannot help, only a position-type check **before the asset is admitted** can.

- **What does not change:** the loaded artefact is still imperative procedural guidance activated on demand. So the 11-07A capability–risk co-origin conclusion **transfers directly**, even though all three papers measure only the capability side.
- **What does change:** authorship. Curated assets have a accountable owner; self-evolving ones are written by a run, and none of the three answers **who deletes** — libraries only grow, the same read-range > write-range problem recorded for EvoGroup (11-07B).
- **Boundaries:** vs 11-09C (forge_dc) — that compiles **user corrections** into behavioural RULEs ("never make this mistake again"); these compile **execution traces** into task capability ("do this better"). Both are experience → imperative asset, with different input signals. vs [[LongTermMemory]] — a memory entry stores a fact; a Skill stores a procedure. vs Anchor (`arXiv:2611.10382`) — memory admission vs skill admission, the same question ("what entitles this experience to be stored?") on two asset types.

⚠️ **Limits:** all three are **abstract-level** citations (HTML tables not opened); each uses its **own self-built benchmark** and the gains are not on comparable scales (+17.12 total over baseline vs +4.38 on a paired diagnostic set vs a qualitative eight-dataset claim) — **do not compare them horizontally**. None tests the safety side; the risk-transfer statement is an inference from 11-07A, not an experiment in these papers.


## Playbook maintenance gets a per-rule utility function — the admission gate is now an algorithm *(ledger row 12-03A; applied 2026-12-03)*

> **Draft annotation, pending ingest.** Not yet backed by a source page in this wiki — verified against live sources on 2026-12-03 (recorded in `.workbuddy/memory/concept-radar/2026-12-03.md`, candidate 1; ledger row **12-03A**). Remove this banner when the material is ingested and human-reviewed, and move the source slug into the frontmatter `sources` field.
>
> 🔴 **Preprint, not peer-reviewed. The first-hand abstract carries no numbers at all** — no improvement figure is quoted here; the HTML full text has a comparison figure but the retrieved body text did not include per-item values.

**The gap this page leaves.** The 11-10A section above ends with a governance answer — *a validation gate* — and states plainly that none of the three self-evolving systems tested the safety side. 11-25B adds the maintenance ranking ("delete idle lessons > merge > promote to rule"). Both remain **assertions about what a gate should do**, not a mechanism for deciding which individual rule earns its place. **RACE** (`arXiv:2612.03366`; Zihao Chen / Xiangyue Zhao / Peilin Zhao — Shanghai Jiao Tong University + Peking Union Medical College; cs.AI; v1 **2026-12-02**) supplies that mechanism.

- **Reframe the playbook as a population.** Each rule is an individual carrying an empirically estimated utility score. Tree rollouts expose **contrastive behavioural evidence on a shared decision prefix**, so a rule's effect can be attributed without re-running the whole task from scratch.
- **Price each rule without a held-out task set.** A **UCB-guided leave-one-out valuation** estimates a rule's actual contribution; a **gating protocol commits only edits that deterministically improve rollout performance**. This is the 11-10A "validation gate" turned into an executable admission rule.
- **The explicit target of the critique:** GEPA's *prompt-as-document* rewrites the whole playbook and **erodes domain knowledge**; ACE's *playbook-as-log* only appends and **lengthens context until relevant rules are diluted**. ACE's helpful/harmful counters are called out as **a surface-level proxy of model self-attribution** — replaced here by behaviour-derived evidence.
- **Evaluation surface:** a self-built GDVBench (ClinGen gene–disease validity curation SOP), biomedical search QA, and retrosynthesis planning.

**What this does to this page.** A Skill is described above as an *organised folder* loaded on demand; the 11-10A section makes it self-writing. RACE specifies **how the write is adjudicated**: not "a human curated it" and not "the model said it was helpful", but *removing this rule changes rollout behaviour in a measurable direction*. ⇒ the admission gate has a **per-unit price** and a **commit condition**, which is exactly the missing mechanism behind 11-10A and the ranking in 11-25B.

**Boundaries (do not merge these).**
- **vs 11-10A (this page)** — that row asks *whether a gate exists* and reports that three systems have one but none measure safety; this row supplies **one concrete gate implementation** and **still does not measure the safety side**. Capability evidence, not risk evidence.
- **vs 11-25B (Autoresearch Harness)** — that ablation finds *delete idle > merge > promote to rule* inside a fixed harness; this turns those three verbs into an **algorithm with per-rule utility estimates and gated commits**. Mechanism behind the ranking.
- **vs [[ContextEngineering]] / [[ProgressiveDisclosure]]** — those govern **what goes into the window at each step**; this governs **how the playbook that is repeatedly loaded maintains itself**. Meta-level maintenance, not placement.
- **vs the 11-07A capability–risk co-origin finding** — that result still transfers (a procedural asset carries both); RACE optimises **task performance only** and does not touch the risk face.

🔴 **Limits beside the claim:** **three-author preprint**, only two baselines (GEPA / ACE), three domains with no comparable scale, **no variance or significance**, sampling budget and gating threshold **undisclosed**, abstract gives **zero numbers** (HTML Figure 1 exists but per-item values were not in the retrieved text). Opening the PDF for the experiment tables is a precondition of writing this up as a full concept page.

Sources (all [verified], first-hand opened 2026-12-03): https://arxiv.org/abs/2612.03366 · https://arxiv.org/html/2612.03366v1 · https://github.com/ChenZihao0121/RACE

## See Also
- [[Agent]] — Skill is the unit that empowers Agents
- [[ProgressiveDisclosure]] — load-on-demand mechanism
- [[LLMContext]] — Skills operate within bounded context
- [[MCP]] — complementary tool-connection standard
- [[Anthropic]] — Skill is an Anthropic product feature