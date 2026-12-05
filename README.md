# Job Vision Product Development Harness

A minimal, tool-agnostic harness for AI-native, human-governed product development at Job Vision.

The Harness defines shared rules, workflow contracts, artifact boundaries, and optional validation/runtime infrastructure that can be used across tools such as ChatGPT, Claude, Cursor/Codex, Figma, and future environments.

The canonical Harness source is `https://git.jvoffice.ir/product/prd/agent-harness`. The GitHub repository is a compatibility mirror. This source switch takes effect when the migration is merged into GitLab `main`; do not present the unmerged migration branch as the current canonical deployment.

The core Harness is tool-agnostic. Some validation/runtime implementations in this repository are currently provider-specific and are not required to use the core Harness.

**Federated context:** [`context-sources.yml`](context-sources.yml) lists
current authoritative source locations plus Design Language, Content, evidence
and per-task artifact entry points.
[`docs/context-source-integration.md`](docs/context-source-integration.md)
defines selective retrieval and source ownership. The current reusable Design
Language and Content foundation are both in
`https://github.com/hosseinmor/design-language`, with separate entry points.

## Core principles

- Human roles retain decision authority in their domains.
- AI retrieves context, drafts, derives constrained consequences, identifies ambiguity, recommends, challenges, maintains artifacts, and reconciles inconsistencies.
- AI must not silently convert unresolved product or design judgment into fact.
- Humans should not create extra documentation for AI when the required context can be retrieved or derived from working artifacts.
- Authority belongs to the claim and its owning domain, not to the tool containing it.
- Each fact should have one primary owner where practical.
- Canonical Product Knowledge is the primary source for established product meaning and behavior. Product Walkthrough provides reviewed evidence that can improve journey/flow reconstruction but does not replace canonical Product Knowledge.
- Retrieval should be task-scoped. Do not load whole repositories or knowledge bases when a smaller relevant slice is sufficient.
- The architecture remains minimal. New files, layers, schemas, agents, routers, or runtime abstractions require a demonstrated need.

## Implemented Harness scope

The current Harness MVP covers four product-development capabilities:

1. PRD Draft + Clarification
2. Product Design (exploration through Figma, Designer polish, review and handoff)
3. Design Review + PRD Stress Test
4. Product Copy (write or revise UI copy without a full design task)

The implemented product/design path is:

```text
PM Intent
→ Context Retrieval
→ PRD Draft + Clarification
→ Problem Aligned
→ Product Design
  ↔ Exploration / PM reconciliation
  → Selected direction / approved Figma execution
  → Designer polish
  ↔ Conformance review / PRD ↔ Design Stress Test
  → Reconciled design handoff
```

Product Design is one continuous task, not a sequence of manual workflow launches. The existing `workflows/design-exploration.md` path and Design Exploration prompt remain entry aliases; explicitly exploration-only requests may stop earlier. Its final package is current reviewed Figma, the reconciled Design Artifact and the current PRD or exact PRD changes. A standalone Design Review remains available; the same review is an integrated activity before design handoff.

Direction selection and Product & Design Alignment are intermediate conditions, not proof that Figma detailing or Designer polish is complete. Design handoff is preparation for development/Technical Planning, not certification of engineering feasibility, implementation QA or release. Engineering and QA workflows are intentionally not yet defined as full Harness workflows.

## Provisional future lifecycle

The broader product-development lifecycle remains provisional beyond the implemented MVP:

```text
Product & Design Aligned
→ Technical Planning
→ Product / Design / Technical Reconciliation
→ Delivery Readiness
→ Validation
→ Implementation
→ Convergence
→ Release
→ Product Knowledge Update
```

These later stages describe the intended lifecycle direction, not currently implemented Harness workflow contracts.

## Using the Harness

### Human resources

Optional human-facing guides and fallback resources live under `resources/`:

- PM quick start: [`resources/pm-quick-start.md`](resources/pm-quick-start.md)
- Product Designer quick start: [`resources/product-designer-quick-start.md`](resources/product-designer-quick-start.md)
- Runtime Guards, Evals, and Proofs guide: [`resources/runtime-evals-guide.md`](resources/runtime-evals-guide.md)
- Standalone PRD Kit: [`resources/standalone-prd/`](resources/standalone-prd/README.md)

These files are **not part of Harness execution**. Agents do not need to load them when running the Harness unless explicitly relevant.

The Standalone PRD Kit is a **separately chosen, optional mode** for structured drafting without the full Harness. It is not an equivalent replacement and must **never** be selected automatically because Harness access failed.

The Harness rules themselves remain in `AGENTS.md`, the shared contract, workflows, and artifact contracts.

### Repo-aware agents

Give the agent the direct entry point `https://git.jvoffice.ir/product/prd/agent-harness/-/blob/main/AGENTS.md`. The URL is an entry hint, **not proof of access**. Before any task execution, Gate 0 requires actually reading the entire `AGENTS.md`, `shared-harness-contract.md`, the routed workflow, required artifact contract(s) and `context-sources.yml` from canonical GitLab `main` by default, or from **one explicitly pinned repository ref with its host** when testing an unmerged PR. Do not mix files from different refs; label a branch-based run as a preview.

Typed GitLab MCP reads, equivalent permitted connectors, verified internal browser reads and canonical-ref-validated clones are equivalent transport options when fully readable at the selected ref; MCP or a particular runtime is not required. If any required file cannot be read, **stop** and report the missing file(s); do not generate a generic PRD, ask product confirmation, or silently switch to Standalone. After successful reads, for each **product-scoped PRD/Design task**, propose Product Scope and **ask for one human confirmation**, even if the task already names a product, **except Product Design / Design Exploration whose supplied current PRD explicitly and unambiguously establishes non-conflicting ownership**: state that inherited scope and continue under Gate 1 in `AGENTS.md`. Generic Harness Improvement that does not affect a specific product artifact does not require an artificial Product Scope gate. The organization's Harness name must not influence that proposal.

### Current pilot: MCP retrieval and fallback

MCP is **not required** to use the Harness. When available and verified, the read-only `jv-platform` documentation connection is the preferred Product Knowledge access path; source-scoped search and page reads are defined in [context integration](docs/context-source-integration.md). Browser access remains a fallback. After Gate 0, check relevant MCP capabilities first. For PM-led Wiki-bound PRDs, ask the PM at the Problem-Aligned handoff whether to publish the current document to the exact proposed destination. Publish after confirmation when permitted write tools are available; respect explicit deferral and otherwise report the actual blocker while retaining the handoff.

During this pilot, repository-backed Harness execution is **fail-closed**: if neither direct retrieval nor a verified current clone can read all required files, the Agent cannot proceed under the Harness. Pasted/older copies of files are not an automatic substitute for the canonical GitLab source. A separately requested offline or Standalone exercise must be explicitly identified as **not** this normal repository-backed execution.

When no permitted Wiki write operation is available, use manual persistence: Harness retrieval → AI executes the Harness → a human persists the resulting PRD in the explicitly designated durable location. When permitted typed Wiki writes are available, publish the aligned PRD after the PM confirms publication and the exact destination, then verify the stored source. During new PRD creation, the Agent **does not search historical GitLab Wiki PRDs** for current-product behavior, precedent or publishing path: canonical Product Knowledge establishes the owning area, whose exact relative path is used as the Wiki parent. At final handoff the PM gets **both a native session attachment/open action or session-local link to the current `.md` file, explicitly identified as the supported way to access the PRD, and its complete identical raw Markdown in one copyable code block**. The working file must be created or materialized in the active session. A Library/storage page URL must not replace the session file link when session delivery is available; required durable saving remains separate. A rendered read-only preview may supplement the file link when supported. If only download is supported, describe that accurately instead of promising in-app preview. For manual publication, the PM copies the block's contents (not its outer fence or rendered HTML) into GitLab's Markdown/source editor; the Wiki Path is supplied separately. If a platform cannot offer a file link, preview or copy control, disclose the actual limitation without claiming an unsupported UI action.

MCP retrieval is supported now. The Wiki publication confirmation contract for aligned PM-led Wiki-bound PRDs in `artifacts/prd.md` governs persistence when permitted write tools become available; otherwise use manual publication and report the actual missing capability or access failure. Preserve the same workflow, artifact authority and complete Markdown source in either path.

### Source ownership and compatibility mirror

Make future Harness changes in GitLab and review them there. Synchronize accepted changes from GitLab to GitHub in one direction; do not independently edit both stores. This migration does not configure an automatic mirror or grant new permissions. Before syncing, check for GitHub-only work rather than force-pushing over it.

If MCP cannot read the Harness, try another supported read-only path to the same GitLab source. Do not automatically select GitHub because it is reachable: a mirror/local working copy must be verified against the selected canonical GitLab commit and contain every required file. If that cannot be established, stop normal Harness execution and report the missing access. The optional Standalone PRD Kit remains a separately chosen mode, not an automatic downgrade.

The existing GitHub Actions source-quality workflow is retained as upstream validation infrastructure; GitLab does not run it automatically. Run `python scripts/check_context_sources.py` in an environment with `requirements-dev.txt` installed until a GitLab runner/CI job is explicitly configured.

### Environments without repository or internal-source access

**Harness access failure:** stop before task execution; try a supported internal-browser or canonical-ref-validated checkout path, then restore canonical GitLab read access if none succeeds. Do not pretend that a copied prompt, remembered rules, or the README provides the contracts.

**Product Knowledge access failure after the Harness gates:** preserve the limitation and use only sources with their actual authority roles, according to the workflow. Do not substitute another repository, historical Knowledge, walkthrough evidence, observed UI/design, implementation evidence, or model knowledge as canonical current-product truth.

### External product context

Provide access to or the location of relevant external sources such as canonical Product Knowledge, reviewed Product Walkthrough evidence, current working artifacts, other evidence, Product Content/Design System guidance, or implementation evidence. The Harness defines how those sources should be treated; it does not require a specific storage or retrieval tool.

Canonical Product Knowledge remains `https://docs-jv.jvoffice.ir/` for JobVision and `https://docs-cd.jvoffice.ir/` for Cando. Prefer the verified documentation MCP with `source: jobvision` or `source: cando`, then read relevant pages; never use an unfiltered search that mixes Knowledge and PRDs. When MCP cannot supply materially needed content, use verified local Chrome on the company-VPN-connected machine (Computer Use + Chrome extension), or an equivalent verified local-browser path. Do not request tabs when MCP already answers the task. Ordinary Web Search, ChatGPT Built-in Browser and Cloud Browser are not substitutes for the internal-source fallback. Setup is described in the [platform guide](https://mcp.jvoffice.ir/); a configured local Codex connection does not establish access in ChatGPT web or managed Work. Reusable Design Language and Content guidance remains in `https://github.com/hosseinmor/design-language`; it never substitutes for product behavior.

An explicitly identified current PRD can be retrieved through the documentation MCP or direct typed GitLab reads with identity/currentness checks. PRD indexes remain excluded from new-product-behavior retrieval and Wiki placement. Discover read, create and update permissions separately; documentation and Git repository capabilities may differ. The Harness checks relevant MCP capabilities early and publishes aligned PM-led Wiki-bound PRDs after the PM approves publication and the exact destination and when permitted typed write tools are available, with collision/concurrency checks and source readback; if blocked, explain the actual limitation and retain the full handoff. Explicit no-publication/review-only/draft-only instructions override the default. MCP availability alone does not authorize publication or migrate the Harness repository.

The **Harness repository** is maintained on internal GitLab, independently of the product PRD Wikis. For the current JobVision/Cando pilot, the corresponding product GitLab Wiki is the **default** durable PRD publishing target unless the PM explicitly chooses another durable store; the Harness remains portable across storage providers and does not claim automatic Wiki write access. Identify one canonical durable PRD per Product Change before downstream handoff. A new PRD ID uses product prefix + 10-digit Jalali Iran-local `YYMMDDHHmm` timestamp rather than a registry/Issue sequence; the existing stable `id` must be preserved when updating. For Wiki-bound PRDs, `wiki_path` records the full proposed/established Wiki page path, and the AI must provide only the copy-ready `GitLab Wiki Path` outside the PRD content; the document heading supplies the page title. See `artifacts/prd.md` and the GitLab Wiki publication guide.

The PM remains the authority for Product decisions and the canonical PRD write. Other roles may propose changes through the review/comment mechanism available around the chosen durable artifact, but a proposal is not itself a Product decision. When a PM accepts a proposed change, the current durable PRD is updated and downstream propagation rules apply.

The future PRD storage/integration model remains a deployment decision. The Harness must not infer a storage service, permission model, or automation path that has not been established.

A minimal **PRD** task prompt (see the [PM Quick Start](resources/pm-quick-start.md)):

```text
برای درخواست زیر با Job Vision Product Development Harness یک PRD تهیه کن.

https://git.jvoffice.ir/product/prd/agent-harness/-/blob/main/AGENTS.md

Intent:
[مسئله یا تغییر موردنظر]
```

For existing work, add `Current PRD:` with the current durable artifact. The Harness owns Product confirmation, Knowledge selection, clarification and output rules; the prompt need not repeat them.

When continuing existing work, provide or make retrievable the current durable artifact rather than relying on prior chat history.

## Runtime and validation infrastructure

The repository also contains optional infrastructure created while hardening the PRD workflow.

### PRD runtime guards

`runtime/prd/` contains high-assurance guard logic used to validate important semantic boundaries such as authority, clarification materiality, clarification atomicity, and Problem Alignment coverage.

These guards strengthen execution of the PRD workflow; they do not replace or redefine the Harness contracts.

### Provider adapters

`runtime/adapters/` contains provider-specific integration code. The current implemented adapter is for Codex.

The existence of a Codex adapter does not make the core Harness Codex-specific. Equivalent adapters may be added for other execution environments if a demonstrated need justifies them.

### Evals and proofs

`evals/` contains regression cases and execution tooling used to protect observed Harness invariants.

`proofs/` contains focused proof/validation harnesses used to verify runtime behavior and lifecycle properties during hardening.

These directories are validation infrastructure, not additional sources of Product or Design authority. Some HTTP Product Knowledge utilities under `evals/orchestrator/` are diagnostics or experimental snapshot tooling; they are not the supported MCP-first / verified local-browser fallback contract for normal Harness use.

## Repository structure

```text
.
├── AGENTS.md
├── README.md
├── shared-harness-contract.md
├── workflows/
│   ├── prd-draft-clarification.md
│   ├── design-exploration.md
│   ├── design-review-prd-stress-test.md
│   ├── product-copy.md
│   └── harness-improvement.md
├── artifacts/
│   ├── prd.md
│   └── design.md
├── resources/
│   ├── pm-quick-start.md
│   ├── product-designer-quick-start.md
│   ├── runtime-evals-guide.md
│   └── standalone-prd/
│       ├── README.md
│       ├── SKILL.md
│       ├── authoring-guide.md
│       └── prd-template.md
├── runtime/
│   ├── prd/
│   └── adapters/
│       └── codex/
├── evals/
│   ├── README.md
│   ├── cases/
│   └── orchestrator/
└── proofs/
    └── guarded-prd-real-world/
```

The structure follows one rule:

> README navigates. Shared contract governs. Workflow files describe execution. Artifact files define durable outputs. Resources support humans and standalone fallback use without defining Harness behavior. Runtime guards validate execution. Evals and proofs protect behavior without redefining it.

## Scope boundaries

This repository does not define:

- a single central orchestration runtime for the entire product-development lifecycle,
- a generic multi-agent architecture,
- a Product Knowledge taxonomy,
- a Figma document structure,
- or an issue-tracker workflow.

The current runtime is intentionally narrower: it supports high-assurance execution and validation of the PRD path and currently includes a Codex-specific adapter.

Broader runtime, provider, Engineering, QA, or workflow infrastructure should be added only when real usage demonstrates the need.
