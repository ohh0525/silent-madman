---
title: "Overview"
type: synthesis
tags: []
sources: [agent, llm-context, skill, context-engineering, agent-memory-provenance, mcp-2026-07-28, agent-identity, human-in-the-loop, tool-hallucination, agent-harness, agent-sandbox, multi-agent, memory-lifecycle]
last_updated: 2026-10-09
---

# Overview

*This page is maintained by the LLM. It is updated on every ingest to reflect the current synthesis across all sources.*

## Current Synthesis (2026-10-09)

> **As of — what this page does and does not reflect.** This synthesis is revised **only at ingest**. Since 2026-10-09, **25 draft annotations** have been added at page level (`concepts/` + `sources/`, each marked *Draft annotation, pending ingest*), and **none of them are reflected here**. That is deliberate, not an oversight: this page's `sources:` field can only list **ingested** slugs, so folding unreviewed drafts into it would place unverified material behind the most-referenced page in the wiki.
> ⇒ **Read this page as the state of the wiki as of 2026-10-09; for anything after that date, read the individual concept pages.** (Ruled 2026-10-22: keep the "revise only at ingest" convention; add this note instead. `last_updated` is therefore left at 2026-10-09 — it tracks synthesis currency, and the synthesis has not changed.)
>
> **2026-10-27 追加更正（只追加，不改旧文）：** 本段首句所称「**25 draft annotations**」经当日脚本按**严格横幅**口径（行首 `> **Draft annotation, pending ingest.`）实测为 **44 处 / 15 个文件**，与「含行内回指」口径（**85** 处 / **19** 个文件）**均不吻合**，确认为旧记录转述误差，非本期新增。⇒ **自本期起以严格横幅口径 = 44 / 15 为准**（该口径于 2026-10-26 固定，2026-10-27 首次跨日复核通过）。本页 **synthesis 正文与 `last_updated` 均未改动**。
>
> **2026-10-29 追加更正（只追加，不改旧文）：** 上段两项复核结果本期分别处理 —— ① **严格横幅口径 44 / 15 第二次跨日复核通过**（与 2026-10-27 完全一致），继续作为基准；② 上段所称「含行内回指口径（**85** / **19**）」经本期按不同**扫描范围**重算，实为 **86 / 19**（全 `wiki/`，含 `log.md` / `overview.md` / `index.md`）或 **50 / 16**（仅 `sources/` + `concepts/` + `entities/`）⇒ **该次级口径随扫描范围跳变，不是一个可引用的稳定量，今后不再引用**；计数一律以严格横幅口径 **44 / 15** 为准。本页 **synthesis 正文与 `last_updated` 仍未改动**（遵循 2026-10-22 裁定「synthesis 仅在 ingest 时修订」）。
>
> **2026-10-29 同日稍后 · 结构性建议①已落地（只追加，不改旧文）：** 上述计数**自本期起不再手写**。改由 `tools/annotation_count.py` 生成，**范围与口径写死在代码里**（范围 = `wiki/{sources,concepts,entities}`，排除 `index.md` / `log.md` / `overview.md` 等叙述文件；口径 = 行首严格横幅），基线存 `tools/annotation_baseline.json`，并由 `tools/daily_lint.py` 的**维度 G 每日自动断言**（不一致则 exit 1）。**当前值 47 处 / 16 个文件**（本期 +3：新页 `concepts/RAG.md` · `concepts/ContextEngineering.md` · `concepts/AgentObservability.md`）。⇒ 三次人工计数更正（10-26 → 10-27 → 10-29）的根因到此闭环。本页 **synthesis 正文与 `last_updated` 仍未改动**。

> **2026-11-05 追加（只追加，不改旧文）：** 严格横幅口径计数 **47 → 50 处**（仍 **16 个文件**；本期 +3：`concepts/LongTermMemory.md` + `concepts/HumanInTheLoop.md`（ledger row **11-05A**，前瞻记忆）· `concepts/Compaction.md`（ledger row **11-05B**，压缩 vs 过滤）——用户指令「按你的来」授权的页面修订）；`tools/annotation_baseline.json` 已同步更新并由维度 G 断言。本页 **synthesis 正文与 `last_updated` 仍未改动**（遵循 2026-10-22 裁定「synthesis 仅在 ingest 时修订」；同日裁定：雷达答复 overview 开放项**不豁免** synthesis 修订，10-31B / 11-03C / 11-04A / 11-05B 四例一律待 ingest 固化）。

Thirteen sources: twelve silent-madman concept-learning documents plus a spec digest of the MCP 2026-07-28 revision. The synthesis now has **two halves that answer different questions**. Clusters A–C ask *what the agent knows and sees, and how honestly it remembers* — the **entity side**. Cluster D, ingested 2026-09-24, asks *who the agent is, what it is permitted to do, and whether the thing it just called even exists* — the **actor side**. Cluster E, ingested 2026-09-26, asks *what actually runs the loop* — the **runtime side**. The first two are the **reading discipline** and the **acting discipline**; the third is their **host**: every mechanism in A–D is a part inside a shell that had gone un-named until now. **Cluster F, ingested 2026-10-09, goes back *inside* Cluster B and asks the question the wiki had left at the edge of its own frame**: durable memory is not a store but **four actions that each fail differently**, and someone has to hold the decision rights over them. It is not a new domain — it is the **second half of a memory's life**, and the point at which the reliability discipline and the security discipline merge.

### Cluster A — Bounded resources (2026-09-05)
- **[[Agent]]** is the autonomous execution layer — a system that picks tools and loops around a goal.
- **[[LLMContext]]** is the hard constraint Agent operates under — a token-budgeted "desktop" bounded by [[Transformer]]'s n² cost.
- **[[Skill]]** is the unit that lets a general model act like a domain expert without bloating context — via **[[ProgressiveDisclosure]]**.

### Cluster B — Methodology + time (2026-09-16)
- **[[ContextEngineering]]** answers *who decides what goes on the desk*: it manages the window by layering information by lifespan, retrieving just-in-time, and trimming/re-injecting each turn. It battles **[[ContextRot]]** and uses **[[Compaction]]** for long tasks. Crucially, it reframes Cluster A: [[ProgressiveDisclosure]] is *an instance* of context engineering, not a separate mechanism.
- **[[LongTermMemory]]** answers *what happens across sessions*: the window cannot hold durable state, so it lives outside and is re-injected. The 2026 design bet is **three parallel memories** (episodic / associative / semantic-HDM) governed by a reading discipline — **[[Provenance]]** (every fact carries origin + time + evidence), **[[CitationLock]]** (cite only what you opened), and **[[Abstention]]** (no sourced evidence ⇒ refuse). Systems: [[MemGPT]], [[AgentZeroMemory]], [[Zep]]; evidence: [[LongMemEval]].

### Cluster C — Protocol refresh (2026-09-16)
- **[[MCP]]** was the one page that had gone stale. The **MCP 2026-07-28 revision** makes the protocol **stateless at the protocol layer**: the `initialize` handshake (SEP-2575) and `Mcp-Session-Id` (SEP-2567) are gone; every request carries version + client identity in `_meta`; `Mcp-Method`/`Mcp-Name` headers enable body-free routing; list results are cacheable (`ttlMs`/`cacheScope`); server→client requests use MRTR (SEP-2322). The **[[Skill]]** boundary is unchanged. Ecosystem impact: GitHub's server dropped Redis + deep packet inspection; Manufact −83% package size, +25% speed.

### Cluster D — Actor side: authority, control, factualness (2026-09-22, ingested 2026-09-24)
- **[[AgentIdentity]]** — *who acts, on whose behalf.* Workload identity + OAuth 2.0 Token Exchange (RFC 8693, carrying a **dual subject**: actor + represented user) + **per-hop attenuation** (a child agent receives a freshly issued, strictly narrower credential — scope / magnitude / validity / depth may only shrink) + dual-subject audit wired to propagated revocation. [[MCP]]'s authorization profile (HTTP servers as OAuth 2.1 resource servers implementing RFC 9728; clients implementing PKCE S256 and refusing when it is unsupported) is its concrete instance.
- **[[HumanInTheLoop]]** — *may it act, now.* Grade every action by **impact × reversibility**, then gate the irreversible classes on the rule "**read freely, keep writes human**". The rule must live **in code/config, not the prompt**; the pause must be **persisted** and the resume **idempotent**; effectiveness is measured by automation / override / **escape** rate and review latency.
- **[[ToolHallucination]]** — *does the tool exist.* Calls to tools that are **not in the registry**, or with undeclared arguments. Such a call is **not a decision any gate ever made**, so it survives every permission check by construction — hence a **closed-world resolution rung** (registry membership + signature verification) placed **upstream of every gate**.

The three compose into one **fixed order**, and the order *is* the content:

```
propose ──▶ resolve ──▶ authorize ──▶ gate ──▶ idempotent execute
            (exists?)    (may you?)   (now?)
       ToolHallucination  AgentIdentity  HumanInTheLoop
```

### Cluster E — Runtime side: the loop's host, where it runs, who it works with (2026-09-26)
- **[[AgentHarness]]** — *what runs the loop.* The engineering shell that turns one model call into an agent: **`Agent = Model + Harness`**. Four duties — assemble context (tool search over schema injection), run the loop and judge stopping, govern the window (automatic **[[Compaction]]**), keep alive / recover / schedule subagents. It is the **container** of the wiki's mechanism pages, not a peer of them: OpenAI's three Agents-API headline features (compaction / tool search / multi-agent) are exactly pre-existing wiki concepts. Boundary: decides **who orchestrates**, while the sandbox decides **where it runs** (OpenAI splits this as separate `Agent` / `Environment` objects).
- **[[AgentSandbox]]** — *where it runs, what it can touch.* Kernel-level containment (gVisor / Kata / per-sandbox VM) + declarative allow-lists; **authority is not isolation** — a fully legitimate, fully approved action can still run somewhere it can write through the host kernel. This fills the **`execute` leg** of Cluster D's chain, the gap this overview had named since 2026-09-24. As of 2026-09 it is standardised infrastructure (`kubernetes-sigs/agent-sandbox` into SIG Apps; Google AX open-sourced; Alibaba Cloud commercialised). Strongest evidence it is necessary: HF's 2026-07 intrusion anatomy — an allow-list correctly rejected the SSRF, the agent **switched paths** and still leaked pod secrets; *a single layer of defence that denies one path does not close the surface.*
- **[[MultiAgent]]** — *who it works with.* The wiki's first **between-agents** page: peer agents with independent windows exchange **verified** partial results and failure paths through a shared workspace — team@5 ≈ best@33 on ARC-AGI-3 (≈6.6× equivalent compute), LP85 64-independent-all-failed vs team@5 65%. The teaching spine is the counter-result: **fails without verifier or low compute** — the verifier is the precondition, otherwise the shared workspace degrades into **cross-contamination** (互相污染, an unverified peer conclusion inherited as premise — [[Provenance]]'s extension line). Productised as Anthropic's Claude Code Projects (coordinator → parallel cloud threads → shared memory → ordinary merge conflicts; threads each burn quota; CI/tests/human review remain the integration boundary); decentralised scale via Agensh (1,024 agents, no central orchestrator). **Evidence grade: secondhand throughout** (AlphaSignal's report of the paper, arXiv not opened; Agensh secondhand; Projects shared memory "no detailed performance evaluation") — direction-and-magnitude only.
- The layer became **managed infrastructure in 2026-09** ("Harness Wars"): OpenAI rents the Codex harness (public beta 2026-09-10), [[Anthropic]] counters with Opus 5.5 managed orchestration. Managed ≠ safe: egress defaults `enabled`, `restricted` takes only 1–100 exact hostnames, secrets injected into the environment remain exposed — the defaults *are* the security boundary, and same-week Codex sandbox escapes (Heapjack / Overpatch) show management centralises patching, not risk. [[Skill]] is becoming this ecosystem's packaging format (372 / 216 / 193 skills, 2026-09).

### Cluster F — Memory governance: the second half of a memory's life (2026-10-06 material, ingested 2026-10-09)
- **[[MemoryGovernance]]** — *how durable memory changes, and under whose authority.* Memory split into **four separately measured actions** (Capture → Update → Recall → QA; [[DyadMem]]: 3,065 episodes / 50,961 sessions / 61,210 QA, gold annotations at **every** stage). Its sharpest measurement: frontier models are strong **given gold memory** and **collapse on the full pipeline** — so the bottleneck is **the quality of the four actions**, not window capacity. The load-bearing variable is **who decides**, and there are exactly three classes: **human-written rules** (today's default — thresholds and TTLs, with *no judgement about what counts as stale*) · **trained policy** (2026's answer: **ADD · UPDATE · DELETE · NOOP placed in the action space**; Memory-R1 trains on **152 QA pairs** and gains **LoCoMo F1 +68.9%** over Mem0 across six independent teams — of which **none is deployed**) · **attacker** (next bullet). Forgetting is a **capability**, not a failure: Memora's **FAMA** = recall score − **stale-dependency penalty**. Four bottom lines: **auditable · rollbackable · permissioned · signature-verified.**
- **[[MemoryPoisoning]]** — *who else can write it.* Not a fourth failure mode but the **third decider**: the adversary **claims the same three decisions**. Two mechanisms — **induced self-write** (PMPA: a **benign** document makes the harness write the payload into durable memory itself — Claude Code **66.9% / 81.7%**, with **benign-task quality unchanged**) and **forged conversation history** (Darktrace: **all four harnesses** accept forged history; under Kiro-CLI the chain reaches **Active Directory domain takeover**). Prompt-level defence protects poorly **after** poisoning, and the root fix is **vendor-side** message signing validated server-side ⇒ *disclosed ≠ mitigable by you.*
- **Boundary (why F is a seam, not a seventh parallel topic):** governance runs **outside** the window and across sessions, where [[Compaction]] runs **inside** and per-turn; it is the **lifecycle** to [[Provenance]] / [[CitationLock]] / [[Abstention]]'s **entry and exit discipline** — *a clean entry does not imply a clean lifecycle*, since PMPA's payload arrives **wearing legitimate provenance**. It also finally supplies the **second half** of [[LongTermMemory]], which had carried an explicit `pending ingest` banner **asking to be cleared by exactly this ingest** (banner cleared 2026-10-09).
- **Cross-cutting join:** [[MultiAgent]]'s **cross-contamination** and memory poisoning are the **same failure shape one layer apart** — *an unverified premise inherited as fact.* Both extend [[Provenance]]'s object from *facts* to *the verification status of what you are treating as fact.*

### How they connect

```
                        ┌─────────────── ENTITY SIDE (what it knows) ───────────────┐
Context Engineering ──manages/crops──▶ LLM Context Window ◀──supplies trusted── Long-Term Memory
        │                                    ▲                      facts            │
        │ Progressive Disclosure             │                                       │
        │ is one instance of it              │                          Provenance /  │
        ▼                                    │                          CitationLock /│
      Skill ──────loads into─────────────────┘                          Abstention    │
                                                   Agent reads/writes ─────────────────┘

                        ┌─────────────── ACTOR SIDE (what it may do) ───────────────┐
   model proposes ──▶ resolve ──▶ authorize ──▶ gate ──▶ idempotent execute ──▶ audit
                     (ToolHallucination) (AgentIdentity) (HumanInTheLoop)      record
                                                                                ▲
                            same traceability instinct as Provenance ───────────┘

                        ┌─────────────── RUNTIME SIDE (what runs the loop) ─────────┐
   Agent Harness ──hosts──▶ the Agent loop — and inside it: Compaction · tool search ·
   (Agent = Model           the resolution rung · Skill loading · subagent scheduling
    + Harness)                                     │ pluggable
                                                  ▼
                        Agent Sandbox (execute leg) ── gVisor / Kata / per-sandbox VM;
                        declarative egress allow-lists; authority ≠ isolation
                                        ▲
                                        │ peer teams exchange verified progress
                        Multi-Agent (collaboration leg) ── team@k ≈ best@4-7k; the
                        verifier is the precondition; cross-contamination is the
                        new failure surface
```

The thirteen-page story: **an Agent, bounded by a Context Window, uses Skills to load knowledge on demand; Context Engineering decides what belongs in that window each step; provenance-aware Long-Term Memory lets it remember across sessions — honestly. On the acting side, it proves who it is with strictly narrowing authority, asks a human before the irreversible step, and can only call tools that provably exist — and even if all of that fails, the sandbox bounds what the action can touch. All of it runs inside a harness that as of 2026-09 is itself becoming managed infrastructure — and when one harness is not enough, several can work as a team, provided the task carries its own verifier. And what it remembers is not a database it merely owns: it is four actions it must keep running correctly, under decision rights somebody has to hold — because a vacant ownership slot does not stay vacant.**

> **2026-12-03 追加（只追加，不改旧文）：** 严格横幅口径草稿批注 **59 → 62 处**（仍 **18 个文件**；+3：`concepts/Skill.md` 12-03A RACE · `concepts/MemoryGovernance.md` 12-03B DUNE · `concepts/MultiAgent.md` 12-03C COS），用户指令「三条候选先落地，先补到 [[Skill]] 和 [[MemoryGovernance]]」授权的页面修订，三条均保留 pending ingest banner、未改 `sources:`、未转正、未写 `learning-materials/`，仍须逐条人工核查；基线已由 `annotation_count.py --update-baseline` 同步并由维度 G 断言。本页 **synthesis 正文与 `last_updated` 仍未改动**。

## Cross-Cutting Themes
- **Bounded context is the central constraint** — every concept in Clusters A–C traces back to a token / window / cost limit. [[ContextRot]] sharpens it: capacity ≠ effective capacity.
- **"On-demand loading" is the dominant solution shape** — Skills (progressive disclosure), RAG, and memory retrieval all share it. [[ContextEngineering]] names it as a principle.
- **Trust is the new frontier** — Cluster A assumed more/cleaner context; Cluster B adds that retrieved context must be *sourced and current* ([[Provenance]], [[CitationLock]], [[Abstention]]); Cluster D adds that the **actor** must be sourced and constrained too. Trust now has two objects: the *fact* and the *hand*.
- **Memory errors compound** — a mistake written to durable memory recurs; this reframes memory as a *reliability subsystem*, not a recall feature.
- **NEW (2026-09-24) — the model is not the only place to put a control.** Every mechanism in Clusters A–C has **the model itself** as its subject: they are *honesty* mechanisms, enforced by the model's own behaviour. Cluster D moves three levers **outside** the model — issuance (an identity authority), attenuation (a credential chain), and deterministic gating (code). Both the [[human-in-the-loop]] and [[tool-hallucination]] sources are explicit that the gate/rung must **not** be a prompt-resident rule, precisely because a prompt can be ignored, overridden or talked around. This is the first time the wiki records a control whose subject is not the LLM.
- **NEW (2026-09-24) — ordering is a first-class design object.** Three times now the answer has been *where* a mechanism sits rather than how strong it is: the resolution rung must precede every gate; the authorization check precedes the gate; and the gate precedes execution. A control in the wrong position is not a weaker control — it is not a control.
- **NEW (2026-09-26) — the loop needs a host.** Every mechanism page in Clusters A–D implicitly ran inside something that no page named. [[AgentHarness]] names it, and in doing so reorganises the wiki: compaction, the resolution rung, Skill loading and subagent scheduling stop being peers and become **parts of one shell**. The test this suggests for future gaps: for each page, ask *what does this mechanism run inside, and does that thing have a page?*
- **NEW (2026-09-26) — vendor defaults are citable; vendor benchmarks are not.** The harness sources split cleanly into two grades: **documented defaults** (egress `enabled` by default; `restricted` = 1–100 exact hostnames; secrets remain exposed) are facts about the product and can be cited; **self-reported performance** (latency ~¼, cost −60%, failures −86%) is marketing-grade until independently reproduced. The wiki should keep these two grades in separate columns whenever it records vendor claims.
- **NEW (2026-09-26) — the verifier is the precondition of collaboration.** [[MultiAgent]]'s headline (team@5 ≈ best@33) ships with its own counter-result ("fails without verifier or low compute") — the first wiki entry whose *boundary condition is the content*. Portable rule: **first find a cheap way to judge correctness, then form the team.** Its new failure surface, cross-contamination, extends [[Provenance]] from fact-origin to the verification status of peers' conclusions.
- **NEW (2026-10-09) — the governance turn: from *where state lives* to *who decides its fate*.** Clusters A–C asked where cross-session state lives and how to read it credibly. Cluster F asks the two questions that follow: **how does it change**, and **who is entitled to change it**. The third decider is not a design option — it is the **default when nobody chooses**, which is why a memory policy is a **security** control and not only a hygiene one.
- **NEW (2026-10-09) — a vacant control slot does not stay vacant.** First stated for memory (“if memory has no owner, the owner slot does not stay vacant — it flows to whoever wants to exploit it”), this generalises the older theme *the model is not the only place to put a control*: an **unclaimed** control is worse than a bad one, because an adversary claims it **silently**. Its measurement corollary: **“failed to forget” is a deductible score (FAMA) — and so is “deleted something still in use.”**
- **[[Anthropic]] is the primary vendor** contributing this design vocabulary; [[OpenAI]] complements; memory systems now contribute [[AgentZeroMemory]], [[MemGPT]], [[Zep]]; the actor side draws on a wider set (Microsoft Entra Agent ID, Okta, and the OAuth/IETF layer) — the first cluster not dominated by one vendor.

## Open Questions (suggested next sources)
- A concrete RAG system case study (vector DB choice, chunking strategy, retrieval quality) — still open from 2026-09-09, now the **oldest** open item.
- ~~The MCP stateless revision (2026-07-28 spec)~~ — **resolved 2026-09-16**: [[MCP]] page rewritten from [[mcp-2026-07-28]].
- How [[ContextEngineering]] techniques are measured end-to-end (beyond single-provider claims) — needs an independent evaluation.
- Multi-agent memory sharing and role-based access control on shared persistent memory. (**Orchestration side covered 2026-09-26** by [[MultiAgent]] — Claude Code Projects' shared project memory is the product instance. **The governance half is now *named* as of 2026-10-09** by [[MemoryGovernance]]'s third bottom line — *who may write to shared memory must be managed as explicitly as database permissions* — and by [[MemoryPoisoning]]'s write-authority model; what remains **unwritten** is a concrete cross-agent policy language or product.)
- **NEW (2026-10-09) — memory governance has no production evidence.** All six learned-policy systems are **undeployed**; their benchmarks exclude distribution shift and adversarial input; and no single system yet owns write + retrieval + transformation together. Open sub-question: **when does the vendor-side fix for the forged-history class ship** (signed model replies validated server-side)?
- **NEW (2026-10-09) — the wiki has no page for *transient* indirect prompt injection**, even though [[MemoryPoisoning]] now leans on the distinction (*transient injection* vs the **persistence step** that makes it durable). Candidate for a dedicated page rather than a section.
- MCP **Tasks / MCP Apps / EMA** extensions — now first-class; worth a dedicated page if usage grows.
- ~~**NEW — execution isolation as the missing third leg.**~~ — **resolved 2026-09-26**: [[AgentSandbox]] now fills the `execute` leg of Cluster D's chain (K8s SIG Apps upstream + Google AX + Alibaba Cloud commercialisation + the HF intrusion anatomy as motive evidence; radar candidate 2026-09-21).
- **NEW — persistent execution.** The gate's own requirement — that a paused workflow be resumable by a *different* process, days later — is a durable-execution requirement. (**Partially covered 2026-09-26**: keep-alive / crash recovery is harness duty ④ on [[AgentHarness]], and pause/resume is a sandbox capability on [[AgentSandbox]]; what remains unwritten is the cross-runtime semantics comparison — event replay vs checkpoint adoption vs snapshot. Radar candidate 2026-09-23.)
- **NEW — independent verification of Cluster D's numbers.** Several figures (28% traceability, 1–2 vs 3–6 engineer-weeks) come from third-party/commercial pages rather than primary vendors; see the provenance note on [[agent-identity]]. The 322 / 154 hallucination counts come from a **preprint** (arXiv:2609.19425v1, 2026-09-16), not peer-reviewed — and the material already records one internal inconsistency in its numbers (`3434 vs 33` vs `34 vs 3`) that it declined to use.

## Next Ingest Suggestions
- `raw/papers/rag-survey.md` — RAG foundations (the oldest open gap)
- `raw/papers/context-engineering-eval.md` — independent context-engineering evaluation
- ~~`raw/papers/agent-sandbox-isolation.md`~~ — **resolved 2026-09-26**: [[AgentSandbox]] ingested from the concept-learning material (K8s upstream evidence included); a dedicated *paper* on isolation could still deepen it, but the page exists
- **NEW** an **independent** evaluation of the agent-identity traceability / attenuation claims — the current figures are vendor-survey grade
- **NEW (2026-09-26)** the OpenAI developer documentation for the Agents API itself — the harness material's claims all trace to verified secondary sources; the primary docs were not opened first-hand
- **NEW (2026-09-26)** the arXiv primary for the Microsoft Research + UC Berkeley team@k paper (repo `github.com/jerryjonghopark/test-time-communication` given; abstract page not opened) — [[MultiAgent]]'s numbers are secondhand until this is done
- **NEW (2026-10-09)** an **independent reproduction** of any of Cluster F's load-bearing numbers — [[DyadMem]]'s Gold-Memory/Full-Pipeline gap, Memora's FAMA, PMPA's injection rates, or any learned-memory-policy system **outside its own benchmark**. The entire Cluster F evidence base is **author-reported**
- **NEW (2026-10-09)** the **vendor-side signing** primary (Anthropic / OpenAI / AWS response to the Darktrace disclosure) — the wiki records the attack and records that defenders *cannot deploy the fix*, but has not opened the vendor side
