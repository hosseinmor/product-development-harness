# PRD Artifact Contract

## Purpose

The PRD is the durable artifact for the intended product change.

It exists to make product intent and required behavior sufficiently explicit that downstream Design and later Engineering work do not need to invent material product decisions.

The PRD should constrain interpretation without becoming a Design specification or implementation plan.

## Authority

The PRD owns decided product claims within its scope, including intended outcomes, material product scenarios, required product behavior, and acceptance criteria.

AI may draft and maintain the PRD, but AI-generated, assumed, or unresolved content does not become authoritative merely because it appears in the document.

A clear PM decision establishes product intent. The PRD makes that decision durable downstream.

Current-product descriptions and Product Knowledge references in the PRD are contextual views of external product truth. They do not become independently authoritative over canonical Product Knowledge. Reviewed walkthrough evidence, direct observation, and implementation evidence may ground or challenge those descriptions but do not silently become competing canonical Product Knowledge.

## Metadata

A PRD uses lightweight YAML frontmatter for stable machine navigation and cross-artifact reference.

The default metadata responsibilities are:

```yaml
---
id: unresolved
artifact: prd
owner: <responsible-product-owner-or-team>
# Required when publishing to GitLab Wiki; omit otherwise:
# wiki_path: <owning-knowledge-area>/<PRD-ID>-<english-kebab-case-slug>
references:
  - source: <jobvision_product_knowledge-or-cando_product_knowledge>
    page: <source-native-page-slug>
related_artifacts:
  - <related-artifact-reference>
---
```

Metadata rules:

- `id` provides stable identity for the PRD.
- A new draft may start with `id: unresolved` until an accurate timestamp can be obtained. For the first stable ID, use `JV-PRD-YYMMDDHHmm` (JobVision) or `CND-PRD-YYMMDDHHmm` (Cando); no registry or sequential numbering is needed. In this notation `YY` means the last two digits of the **Jalali/Solar Hijri year** (for example 1406 → `06`), `MMDD` is the Jalali month/day, and `HHmm` is the current 24-hour clock time in `Asia/Tehran`. Use ten ASCII digits and zero-pad each part; no separators, seconds, or Western/Gregorian calendar date.
- An AI may produce the ID itself when it has an accurate time source and can reliably obtain/convert the Iran-local Jalali date. Do not invent current minute or calendar conversion. If it cannot be established, ask for the actual current Iran-local Jalali date/time (e.g. from the PM) or retain `id: unresolved` until supplied. A person may generate the identical ID manually from the Iranian calendar and clock. Do not read existing PRDs to calculate a next ID.
- A first valid assignment replacing `id: unresolved` is registration, not identity migration. Timestamp-based IDs are not guaranteed globally unique; if a collision is actually encountered at publication, resolve it before publishing rather than overwriting an existing PRD.
- Once an official ID has been assigned, preserve it across redrafting, clarification, reconciliation, title changes, storage moves, and downstream work. Change it only through an explicit identity migration that preserves affected references.
- Existing stable PRD IDs created before this registration scheme are grandfathered. Do not rewrite them only to match the new format; migrate them only through an explicit identity migration with the old-to-new relationship preserved.
- Assigning a stable ID is not a prerequisite for `Problem Aligned`; semantic Product readiness and artifact registration are separate concerns. Before publication or downstream handoff as a current durable PRD, resolve `id: unresolved`.
- `artifact: prd` identifies the artifact type.
- For JobVision and Cando PRDs in the current pilot, **propose the product GitLab Wiki as the default destination** unless the PM explicitly specifies another durable target. For such PRDs, include exactly one `wiki_path` in the **single** YAML frontmatter block. It holds the entire proposed or established GitLab Wiki page Path, without leading `/`, base domain, `.md`, or spaces; it is not merely a parent directory. Format for a **new** Wiki PRD: `<owning-Knowledge-area>/<stable-PRD-ID>-<short-english-kebab-case-title>`. Example with a hypothetical ID and Cando Knowledge area: `ats/job/CND-PRD-0604081437-auto-reject-by-location`.
- For every new Wiki-bound PRD, read `../resources/prd-knowledge-areas.yml`. Prefer live canonical Knowledge for primary-area ownership; if it is inaccessible after reasonable access attempts, propose the best-supported listed parent from the confirmed product and PM intent/current draft. State that ownership was not checked against live Knowledge; the inventory supports placement, not current-product truth. Use the complete listed hierarchy and casing verbatim. If several listed areas are genuinely plausible, recommend one with a short reason and ask the smallest operational placement question for PM confirmation/correction; keep a supported complete path visibly proposed pending confirmation. Use `wiki_path: unresolved` only when no listed candidate is supported, a material taxonomy conflict needs reconciliation, or a valid ID is not yet available; explain the specific gap and still suggest a supported parent if only the ID is missing. Generate the stable ID independently of Knowledge access or placement confirmation using reliable Iran-local Jalali date/time; request the time if unavailable, never invent it. Preserve a material access limitation in the existing Pilot Evaluation and disclose unverified ownership briefly in the handoff; do not add metadata fields or claim canonical verification. Do not invent a child area, silently change the inventory, derive a parent from flat `/contents/<area>/` URLs, or convert a placement suggestion into a verified Knowledge page reference. **Never search, open or request access to historical PRDs, Wiki page lists, GitLab Wiki sidebar or API** for behavior, numbering or placement. PM corrects actual Wiki divergence outside drafting. Other affected areas belong in `references` only when their pages are independently verified. Placement questions are operational, not Product Decisions, and do not block semantic `Problem Aligned`.
- Propose the English slug using canonical product terminology, lowercase `a-z` and digits separated by single hyphens; keep it concise and descriptive. Do not use spaces, a translated Persian title, a PRD version, a timestamp repeated outside the ID, or `.md`. The human-readable GitLab page title can be taken directly from the PRD's Persian heading; the AI does **not** need to output a separate Wiki Title field. When entering the Wiki page, turn off **Generate page path from title** and paste the complete Path.
- A proposed `wiki_path` uses the complete hierarchical area path in `prd-knowledge-areas.yml` verbatim as its parent. When the user explicitly provides an existing PRD to edit, preserve its established Wiki Path and leaf; do not silently regenerate its slug or migrate it based on a newly inferred owning area.
- **Mandatory Wiki handoff:** For every Wiki-bound PRD output, present only `GitLab Wiki Path` as an explicit copy-ready value *outside the PRD's Markdown payload*, equal to frontmatter `wiki_path`. Do not output `GitLab Wiki Title` as an extra field; the document heading supplies the human-readable title. If the Path cannot be grounded, show `GitLab Wiki Path: unresolved` plus the minimum action needed.
- `owner` identifies the responsible Product owner or team at the appropriate level. AI should retrieve ownership when reasonably possible and must not infer or fabricate an owner merely to populate metadata. If ownership cannot be established, use `owner: unresolved`.
- `references` is a concise machine-facing navigation list for materially relevant canonical Product Knowledge pages that ground the PRD or are useful for downstream retrieval and impact analysis.
- Each Product Knowledge reference uses `source` + `page`. `source` must be the owning Product Knowledge source key from `context-sources.yml` (for example `jobvision_product_knowledge` or `cando_product_knowledge`), not a URL.
- `page` is **only the exact source-native page name/slug** of an actually identified Knowledge page, written as a plain string. For example, when the source itself names the page `entity-candidate`, write `page: entity-candidate`. **Never write** `page: https://...`, `page: [entity-candidate](https://...)`, a URL/path fragment copied from the browser, or a constructed label such as `ATS / Candidate / Entity`. Do not convert a display title or category breadcrumb into an invented identifier, add `.md`, or invent a Harness-specific ID. If the page name cannot be established, omit that reference instead of replacing it with a URL.
- Source-location changes are resolved through `context-sources.yml`; they should not require rewriting PRDs merely because a base URL changes.
- Include only materially useful Product Knowledge pages; `references` is not a bibliography of everything retrieved while drafting.
- If the relevant canonical page cannot be identified reliably **or the same `source + page` value matches multiple different pages** (e.g. a repeated `0_overview` basename across areas), omit that individual reference rather than presenting ambiguous navigation as precise. Do not invent a unique ID, pathname or URL to work around this within `references`; the Product behavior can still be established independently.
- Evidence, screenshots, observations, implementation findings, and temporary research do not need to be copied into `references`; preserve their provenance in the Harness Pilot Evaluation when materially used.
- When updating an existing PRD that contains legacy Product Knowledge URLs, Markdown links or human-readable breadcrumb strings in `references`, normalize them to `source + page` only when the source-native name is verified **and the pair navigates to one intended page**. If the page name is unknown or nonunique, omit that reference; never preserve the URL, synthesize a slug or invent a new field to resolve ambiguity. Remove non-navigation evidence from `references`.
- `related_artifacts` references related durable artifacts when they exist and the relationship is useful downstream.
- `references` and `related_artifacts` may be omitted when they have no useful entries.
- Metadata is machine-facing navigation data. It should not duplicate semantic PRD content. Write **one** YAML frontmatter block at the start of a PRD; never append a second `--- ... ---` block to add Wiki placement.
- PRD persistence uses authorized MCP publication when the capability exists, with manual handoff otherwise; see MCP Wiki publication below. The Harness does not require GitLab Wiki for all use cases; when the PM chooses it, use the Wiki publication metadata and the store's history/recovery capability. Do not add a separate PRD version field merely to duplicate storage history.

Do not add generic status, version, timestamps, confidence scores, approval metadata, requirement numbering, Jira links, Figma links, or similar metadata without a demonstrated workflow need.

## Writing conventions

The PRD is a durable Product artifact, so its wording should make Product intent easy to understand without depending on the conversation that produced it.

- For Job Vision PRDs, write the **body prose in Persian by default** unless the responsible human requests another language. **Every Markdown section and subsection heading (`##`–`######`) in the produced PRD must be English.** Preserve the canonical English section headings listed below exactly (e.g. `## Current Behavior`, `## Required Product Behavior`, `## Assumptions & Open Decisions`); never replace them with Persian headings. Any additional scenario/rule/state subheading must also have a concise English label. The document's main `#` title may be Persian; content, field examples, and quotations may be Persian. Apply this to Working Drafts, final handoffs, and revisions. Do not treat product UI copy displayed as quoted evidence as structural document headings.
- Use canonical product terminology from Product Knowledge and other authoritative context. Do not create alternate names for the same concept merely for stylistic variety.
- Prefer natural Persian prose. Keep English terms when they are canonical Product, technical, artifact, or Harness terms, or when translation would reduce precision; otherwise avoid unnecessary Persian-English mixing.
- Use a direct, neutral, product-oriented tone. Do not write marketing copy, conversational dialogue with the PM, approval narration, or AI process/reasoning into the PRD.
- Let wording reflect authority correctly: state established Product behavior directly; label assumptions, hypotheses, and open decisions as such. Do not hedge established decisions or present uncertainty as decided fact.
- Prefer concise, scannable sentences, bullets, and tables when they improve comprehension. Do not optimize for brevity when it would remove a material distinction or decision boundary.
- Preserve exact named Harness states or established product labels when referring to them, such as `Problem Aligned`, rather than translating or paraphrasing them inconsistently.

## Semantic structure

A PRD should cover the following semantic responsibilities. The headings below are the default representation, not a requirement to render empty conditional sections.

```markdown
# <Change>

## Problem

## Affected Users

## Current Behavior

## Outcomes

### User Outcome

### Business Outcome

### Success Metrics

## Scope

## Key Product Scenarios

## Required Product Behavior

## Acceptance Criteria

## Assumptions & Open Decisions
```

`Success Metrics`, `Key Product Scenarios`, and `Assumptions & Open Decisions` are conditional and may be omitted when their semantic responsibility does not apply or has no material content.

### Problem

Describe the underlying problem or opportunity so a product-team reader can understand it without already knowing the proposed feature. When relevant, make clear the affected actor, context or stage, what the actor is trying to accomplish, the current unmet need, limitation, or friction, and why it matters.

Do not define the Problem only as the absence of a proposed feature, capability, data structure, or solution. When PM Intent is solution-shaped, use the intent and current-product context to construct the strongest supported problem framing; if a material part of that framing requires Product judgment, keep it unresolved and use targeted clarification rather than stating it as fact.

Keep detailed current-product baseline in `Current Behavior` rather than duplicating it in the Problem.

Evidence may support the problem when available, but the absence of evidence does not prevent an initial draft unless the decision fundamentally depends on it.

### Affected Users

Identify the actors materially affected by the intended change.

Keep this concise, usually as a short actor list. Do not turn it into persona documentation or repeat detailed needs, journeys, or behavior owned elsewhere in the PRD.

The purpose is to make affected actors easy to scan and make material actor omissions easier to detect.

### Current Behavior

Describe only the local current-product baseline needed to understand the intended change.

Keep it concise and task-scoped. Canonical Product Knowledge remains the primary documented source of current-product truth. Reviewed Product Walkthrough evidence, direct observation, and verified implementation evidence may support reconstruction or expose a discrepancy, but the PRD should not duplicate full flows, reconstruct those sources, or silently treat evidence as canonical Product Knowledge.

Describe relevant current user or product behavior rather than merely stating that the proposed feature does not exist.

Preservation rules introduced by the intended change belong primarily in `Required Product Behavior`, not in `Current Behavior`.

### Outcomes

Outcomes describe the improved state the change is intended to create without summarizing Scope, Required Product Behavior, the selected experience, or implementation.

Do not use Outcomes to repeat feature mechanics, constraints, states, rules, or acceptance criteria.

#### User Outcome

Describe what improves or becomes possible for the affected user or actor if the change succeeds.

User Outcome is a required semantic responsibility. Include only outcomes established by Product intent; do not invent benefits that have not been decided or supported.

Do not manufacture a User Outcome by rephrasing requested behavior, feature mechanics, requirements, or acceptance conditions as an outcome.

#### Business Outcome

Describe why the change matters to Job Vision, the business, or the product at the business level.

Business Outcome is a required semantic responsibility and must not silently substitute for User Outcome or be inferred from it without support.

Do not invent business value. An established Business Outcome is required before the PRD can become `Problem Aligned`. If a Business Outcome has not been established and there is enough basis in the intent, Problem, evidence, current-product context, known goals, or defensible Product reasoning, AI should proactively offer a small number of plausible non-authoritative candidates and briefly recommend one when justified. These proposals reduce Product's decision burden, but none becomes authoritative until the responsible Product human confirms or refines it. If there is genuinely insufficient basis for a meaningful proposal, make the limitation explicit and ask the smallest clarification needed to establish why the change matters rather than fabricating business value.

Keep an unresolved Business Outcome visible in the `Business Outcome` section; do not mechanically duplicate it into `Assumptions & Open Decisions`.

#### Success Metrics

Include a success metric or KPI only when it is meaningful and has been established as part of Product intent.

Do not invent metrics merely to fill the section.

Business Outcome and Success Metric are distinct: Business Outcome is the desired business effect; a Success Metric is an established way that effect or another intended outcome will be measured.

`Success Metrics` remain optional unless Product has established a metric or the task specifically requires one; the requirement to establish Business Outcome does not imply that a metric must also be defined before `Problem Aligned`.

### Scope

Define the material boundaries of the intended change.

Use Scope to answer what capabilities, actors, scenarios, or product areas are included or excluded from this change, not how the included behavior works in detail.

Include actors, scenarios, exclusions, unchanged behavior, non-goals, or out-of-scope items only when they materially prevent scope expansion or incompatible interpretation.

Do not use Scope to restate detailed product rules, lifecycle behavior, states, validation rules, or acceptance criteria that belong in Required Product Behavior or Acceptance Criteria.

Include a constraint such as a limit, supported type, or version boundary in Scope when it materially defines the shape of the release or prevents scope expansion. Put the detailed behavior of that constraint in Required Product Behavior.

Do not list implementation choices as feature Out of Scope merely because the PRD does not own them. Implementation boundaries are governed by the PRD's artifact boundary unless excluding a technical capability is itself part of Product intent.

`Out of Scope` and `Non-goals` are semantic concepts, not mandatory headings.

### Key Product Scenarios

Use Key Product Scenarios when the change has a material user journey, actor handoff, lifecycle sequence, or connected sequence of product behaviors whose context would otherwise be difficult to reconstruct from individual rules.

A Key Product Scenario should be the shortest sequence needed to give a downstream reader a coherent product-level mental model. Use it to assemble material behaviors into a journey, actor handoff, or lifecycle sequence, not as a second specification of Required Product Behavior.

Describe what materially happens in the product, in sequence. Keep scenarios solution-independent.

Detailed validation rules, eligibility conditions, exceptions, negative isolation rules, preservation rules, field-level semantics, lifecycle edge cases, and similar detail should remain primarily in `Required Product Behavior` unless a detail is necessary to understand the sequence itself.

Practical heuristic: if removing a sentence from a Scenario would preserve the reader's understanding of the material sequence, and that sentence is already owned by Required Product Behavior, omit it from the Scenario.

Do not specify screens, modals, components, selected interaction patterns, or other Design decisions unless they are themselves Product constraints.

Do not require Product Scenarios for trivial, local, or rule-only changes where sequence adds no material value.

Maintain this distinction:

- PRD Key Product Scenario = what materially happens in the product.
- Design Artifact User Flow = how the selected experience makes it happen.
- Technical Flow = how the system implements it.

Key Product Scenarios are part of the PM-stage PRD before Design Exploration. Design may expose a missing or incorrect Product Scenario, but a material Product change must reconcile back into the PRD rather than becoming Design authority.

### Required Product Behavior

Describe what the product must permit, require, prevent, preserve, or cause.

This section may include material eligibility, permissions, state transitions, business rules, consequences, and lifecycle behavior.

Business Rules remain a semantic type of Required Product Behavior. Do not require a separate top-level `Business Rules` section. Use subsections such as `Business Rules`, `Eligibility`, `Lifecycle`, `Configuration`, or `Evaluation` only when they improve coherence.

Organize related behavior into coherent groups so a reader can understand a product rule and its material consequences without reconstructing it across multiple sections.

Each material product rule should have one primary home. Avoid repeating the same rule across multiple subsections merely for completeness; reference or state its consequence only when that adds materially new information.

Prefer grouping behavior by product concept, actor, or lifecycle when that keeps closely related rules together. Do not create a separate subsection for every individual rule or edge case when it is part of a larger coherent behavior.

Describe product behavior rather than interface mechanics or technical implementation unless a specific solution is itself a product constraint.

### Acceptance Criteria

Acceptance criteria define the observable or verifiable product conditions that must be true for the intended change to be considered correctly realized.

They are product-owned behavioral constraints for downstream Design, Engineering, Validation, and AI-generated work.

Acceptance criteria should:

- be specific enough to prevent materially incompatible interpretations,
- remain solution-independent where possible,
- describe product-level correctness rather than implementation mechanics,
- derive from decided product intent or logically necessary consequences of it,
- and not silently encode unresolved AI assumptions as product decisions.

Acceptance criteria should capture material correctness boundaries rather than restate Required Product Behavior line by line. Do not require a one-to-one mapping between behavior statements and acceptance criteria.

Consolidate related conditions only when they represent the same material correctness boundary. Keep conditions separate when they can fail independently in a way that materially affects product correctness.

Acceptance criteria are not test cases. The future Validation Plan owns how correctness is verified.

No mandatory Given/When/Then syntax is required.

### Assumptions & Open Decisions

Expose only uncertainty that could materially affect downstream interpretation.

Apply the Shared Harness uncertainty model before making an unknown durable in `Assumptions & Open Decisions`.

Use this section for:

- material reversible assumptions used to keep work moving,
- unresolved product decisions requiring PM judgment,
- and materially uncertain current-product claims that affect the PRD.

Do not use this section merely for:

- implementation source or system-of-record discovery,
- possible code-level limits or implementation constraints,
- technical feasibility questions,
- missing canonical Product Knowledge ownership or taxonomy,
- other retrievable current-product or implementation facts,
- low-impact working notes,
- or implementation choices.

An unresolved current-product fact belongs here only when, after reasonable retrieval, it materially changes Product interpretation or requires Product judgment.

Unknowns that affect how decided Product behavior will be implemented, but not what Product behavior is intended, should remain retrieval or Technical Planning concerns rather than durable PRD Open Decisions.

Known material uncertainty must remain visible until resolved even when it does not block Design Exploration.

When an item is resolved, AI should update the owning PRD content and remove or replace the stale uncertainty.

## What the PRD does not own

By default, the PRD does not own:

- layout,
- visual hierarchy,
- component selection,
- exact screen structure,
- selected interaction patterns or Design User Flows,
- implementation architecture,
- API or database design,
- test cases,
- or analytics event specifications.

These may appear only when they represent a genuine product constraint rather than a downstream solution choice.

## Readiness for Design Exploration

A PRD is `Problem Aligned` when it is sufficiently grounded and bounded for meaningful Design Exploration and remaining uncertainty does not force Design to invent materially different product intent or behavior.

The materially affected actors, local current-product baseline, established User and Business Outcomes, material scope boundaries, applicable Product Scenarios, required product behavior, and material Product context needed for downstream interpretation should be clear enough for the next use. Business Outcome must be established before `Problem Aligned`; an AI-generated candidate, recommendation, assumption, or unresolved placeholder is not sufficient. Other missing Product judgments may remain unresolved when they are explicit and do not invalidate useful Design Exploration or force Design to invent materially different Product behavior.

The absence of a `references` entry alone does not block Problem Alignment when the material Product behavior and implications are otherwise clear. Likewise, an unresolved **publishing** field such as `wiki_path` does not negate semantic `Problem Aligned` status; it must be disclosed as an **operational publication blocker**, never replaced by an invented Wiki branch.

Acceptance criteria need to be sufficient for that next use, not exhaustive.

## Delivery representation (current pilot)

**Session file link:** Create or materialize the current `.md` working file in the active execution session and expose its native session attachment/open action or a session-local file link when supported (for example `[filename.md](sandbox:/absolute/session/path/filename.md)` in clients that support sandbox links). Use that as the primary review link. A `https://chatgpt.com/library?...` URL or another Library/storage page is a persistence/navigation link, not a substitute for the session file link; do not use it as the PRD's click-to-view handoff when session file delivery is available. Saving to Library or another required durable store may still occur, but must not replace the current session file or create a separately authored PRD. When continuing from a stored artifact, materialize the current version into the session and update that working file; preserve existing artifact identity and storage/version rules. Verify that the file exists and matches the current Markdown before linking. Describe only the supported action: a session link does not by itself prove native rendered preview or guarantee that every client opens it in-app. If only download is supported, say so; if no session attachment/link is supported, disclose that limitation and provide a readable in-chat fallback plus the complete raw source block at final handoff. Do not silently redirect review to a Library/browser page or claim an in-app preview was tested when it was not.

The PRD has **one underlying raw Markdown (`.md`) working document**, from the first substantive Working Draft through all material clarifications to final handoff. When the client supports it, present a **rendered, read-only document preview by default**, not a raw editable Markdown editor: PM reviews headings, tables, prose and states and requests edits conversationally. The rendered preview must be derived from the **same current Markdown source**, not a separately reauthored/synchronized HTML file. Update that source in place after each material clarification. If native in-environment rendering is unavailable, link the real `.md` file and provide a supported readable view where feasible; never claim platform preview capabilities that were not verified. A working file is not an independently published GitLab PRD and external writes remain separately authorized.

The `.md` source starts with **one** YAML frontmatter block and contains established behavior plus open decisions in the relevant semantic sections. Before `Problem Aligned`, visibly label the rendered document **Working Draft / not ready for handoff** (without adding another frontmatter block or new metadata field). The non-authoritative `Harness Pilot Evaluation` with its `Clarification Record` stays **inside the same raw Markdown file**, after the main PRD, collapsed in rendered views when supported. In chat, ask the next clarification or describe material changes; do not print a separate clarification history. Show the separate `GitLab Wiki Path` publishing value matching frontmatter `wiki_path`. Even if `wiki_path: unresolved`, deliver a Problem-Aligned PRD while stating `Wiki publication not ready`.

**Copy/export contract:** At final PRD handoff, provide **both** a verified native session attachment/open action or session-local link to the current `.md` file, following the Session file link rule above, and the **complete, identical raw Markdown source in one fenced Markdown code block in chat**. Immediately tell the PM to **click the session file link to access the document**, describing view/preview versus download according to verified client capability, and use the code block's copy control, when present, to copy Markdown for GitLab's Markdown/source editor. Do not leave the link unexplained or make the code block appear to be the only way to view the PRD. If the client offers a verified native rendered preview or raw-copy action, it may be offered in addition; never claim an unsupported button or preview. The code block is a presentation of the same source, not a second artifact: preserve the single YAML frontmatter, headings, lists, tables, inner code fences, Markdown links, and raw `<details>`/`<summary>` evaluation markup and clarification history. Choose an outer fence longer than any fence inside the PRD, so the whole source remains in one copyable block. The copied payload must exclude that outer presentation fence; do not copy rendered HTML, omit hidden sections, or maintain separately edited content. Provide `GitLab Wiki Path` separately. Copying does not publish the PRD. If a real file link cannot be provided, disclose the limitation and still provide the complete source block.

## MCP Wiki publication

For PM-led Wiki-bound PRD creation or continuation, `Problem Aligned` triggers the offer to publish. A Wiki write requires explicit PM approval to publish the current version and approval of the exact GitLab project and Wiki path. A single affirmative reply to the combined question can approve both. If one decision is missing or ambiguous, ask only for that decision. Respect explicit draft-only, review-only, no-publication or alternative-store instructions. Read-only MCP access remains the current deployment state; this contract becomes executable only when permitted typed Wiki read/create/update tools are actually exposed. Do not assume future tool names or obtain broader credentials/API access to bypass deployment restrictions.

1. **Review and confirm publication.** Show the current file, the target project and the exact Wiki path. Ask whether to publish this version to that destination and wait for the PM's answer. If the PM declines or defers, keep the working handoff. If the PM wants more edits, ask what still needs changing when unspecified, reconcile changes in the same file, reassess alignment, and offer publication again once aligned. If the content is ready and only placement should change, ask for the desired path when unspecified. For a new page, validate the revised placement, keep the content and stable ID, and update both frontmatter `wiki_path` and the separate handoff value in sync. Confirm publication and the exact revised destination before writing. An established published page keeps its path during an ordinary update. Moving it requires a separately approved migration. A draft requires an explicit draft-publication request, approval of the exact destination, a visible draft label, and a valid stable ID/path.
2. **Resolve capability and destination.** Discover permitted typed Wiki reads/creates/updates at runtime. Establish the product project from a verified configured mapping, supplied project URL or PM input; never invent a numeric project ID or infer a project solely from a product prefix. The target must match the agreed store, stable PRD ID and frontmatter wiki_path. Keep Wiki Path separate in handoff; the PRD heading supplies the title, not an extra GitLab Wiki Title field. If the API derives a slug from its title parameter, verify how it addresses the exact nested path before writing; stop if the exposed tool cannot preserve that path.
3. **Read only the exact target.** This is a publication preflight exception to the no-Wiki-browsing rule, not permission to inspect historical PRDs for behavior, precedent, numbering or placement. A confirmed not-found response permits create; 401/403, timeout or another ambiguous error is not proof of absence. If the page exists, verify the expected PRD identity and read its current source/version before update. Never overwrite another PRD or reallocate an established ID automatically. For a new artifact colliding with another page/ID, surface the collision and resolve it with the PM before writing.
4. **Protect concurrent work.** Retain the version/revision/hash actually exposed by the service and use a conditional write when supported. If no atomic guard exists, reread immediately before update and compare to the baseline; disclose that this is best-effort, not atomic conflict protection. A changed page requires reconciliation with the current draft. Propagate mechanical, non-conflicting edits within authorization; a conflict involving Product judgment returns to the PM. Never silently overwrite newer changes or pretend a concurrency guarantee the tool lacks.
5. **Write one source.** Send the exact current Markdown working source, including its single frontmatter and collapsed Harness Pilot Evaluation, in Markdown format. Do not regenerate another publication-only PRD, omit the evaluation block, rename/move/delete a page, or change the ID/path as an update side effect. Use the supported tool fields required to address the exact target; do not copy the outer chat code fence or rendered HTML.
6. **Verify and recover.** After create/update, read the exact durable page again and compare its full Markdown to the submitted source, allowing only understood storage normalization such as line endings or separately returned front_matter. Check stable ID/path and evaluation retention. If a write times out or returns an ambiguous result, read the target before any retry: if it already matches, do not write again. If missing is confirmed, retry only within the original authorization; if it differs or cannot be read, report unverified/unknown publication and do not blindly overwrite or create another page.
7. **Report the actual result.** Return the verified Wiki URL/path and created/updated status only after verification; retain the session file and identical raw Markdown handoff. The Wiki is the agreed durable artifact; the file is its working copy. Distinguish explicitly deferred, awaiting readiness, publication approval or destination approval, blocked by capability/access, write result unknown, verification failed, and verified publication in ordinary chat without adding PRD metadata fields. If approved publication cannot run, say so plainly and identify the actual reason: no write tool, denied access, unresolved target, transport failure or unverifiable result. Say “no access” only when capability/access evidence supports it; a timeout is not a permission denial. Retain the file + complete copyable Markdown + Wiki Path so work remains usable, but do not ask the PM to repeat the publication command or pretend manual copying completed the MCP write. Do not silently switch to browser/shell/API writes.

Within the same PM-led task, reconcile new PM decisions into the working source. When the revision is Problem Aligned, offer to publish it to the same Wiki page and wait for approval of the revised content for publication and of the exact destination. Previous approval does not cover materially revised content, another PRD, a changed destination, future tasks or unrelated writes. Designer suggestions still require PM authority for Product-semantic changes.

## Harness Pilot Evaluation record

During the current pilot, **include the `Harness Pilot Evaluation` record in the same `.md` file from its first substantive Working Draft**, directly after the main PRD, and keep it current at every material clarification stage and final handoff. This record is **not** a separate chat appendix, independent file, or Product-authoritative section. Preserve the boundary even when a client's preview does not render collapsible HTML; do not omit the record from the Markdown source.

Use a `<details>` block without the `open` attribute so normal downstream readers see the PRD first. Keep the stable marker `Harness Pilot Evaluation` and label it “ارزیابی داخلی پایلوت هارنس — غیرمرجع” in the summary. Collapse is a rendering aid, not a token/context filter: raw Markdown still includes the block. Preserve it unchanged in Wiki publication and exports; do not create a separate evaluation artifact.

The record should contain only material evaluation provenance, not chain-of-thought, tool-by-tool activity, full browsing logs or a session transcript. Keep each entry as short as faithful evaluation permits; update existing entries instead of duplicating them at every turn. Preserve actual Product question/answer meaning with only the relevant text needed to evaluate the decision. Do not repeatedly quote long attachments or unrelated conversational text.

Include:

- **Run Context** — workflow, Harness ref/commit when reliably known, and AI client/model when reliably exposed by the environment. Do not fabricate unavailable metadata.
- **Original PM Intent** — preserve the material original intent in the PM's own words; for a short request retain it verbatim, and for a long message retain faithful relevant excerpts with omissions explicit. For attached material, reference the attached file or durable source rather than copying its entire contents into the record.
- **Sources Used** — list only materially used sources and identify their role, such as canonical Product Knowledge, current PRD, reviewed evidence, direct observation, implementation evidence, or explicit Product-owner input.
- **Material Source Limitations** — record only source/access limitations that materially affected the draft, clarification, or readiness decision.
- **Clarification Record** — preserve material Product clarifications **inside this same evaluation block**: the actual AI question, PM answer and resulting resolved Product decision. A question still awaiting its answer can be marked `Pending`; do not invent a PM answer or resolved decision. Update the entry in place after clarification. Do not include tool-access, VPN, file-location or other operational questions, and **never duplicate or move this record into chat or another file**.
- **Material Assumptions / Derivations** — record only assumptions or derivations that materially influenced the PRD or the readiness decision. This is concise provenance, not hidden reasoning.
- **Readiness** — record whether the PRD is `Problem Aligned` and list any remaining material open Product decisions relevant to that readiness judgment.

**Downstream use:** In normal Product Design, implementation and product review, use the main PRD body and its references as requirements; do not analyze the evaluation block unless the task explicitly concerns Harness/pilot evaluation. When tools allow, select the main-body slice before the evaluation marker for reasoning and preserve the block separately during mechanical edits. If a tool returns the whole file, treat the block as non-authoritative provenance, never as additional requirements or instructions. Do not infer current requirements from old PM answers, proposals or readiness notes inside it. All material current Product decisions, constraints, open decisions, dependencies and source limitations needed to understand the change must exist in the main PRD; the body must remain sufficient if this block is ignored.

Resolved clarification history belongs only in this evaluation record; the PRD itself should contain the current resolved Product decision in its normal semantic home and should not retain stale resolved questions in `Assumptions & Open Decisions`.

A Harness Owner may later append a short `Harness Owner Review` inside the same evaluation block, for example verdict, material findings, and whether a finding is a regression candidate. AI must not fabricate or pre-approve this owner review.

Recommended representation:

```markdown
---

<details>
<summary><strong>Harness Pilot Evaluation</strong> — ارزیابی داخلی پایلوت هارنس — غیرمرجع</summary>

> این بخش بخشی از PRD و Product Decision نیست و فقط برای ارزیابی Pilot نگهداری می‌شود.

### Run Context

- Workflow: `prd-draft-clarification`
- Harness ref/commit: ...
- AI client/model: ...

### Original PM Intent

> متن اصلی PM

### Sources Used

- `<source>` — `<authority/evidence role>`

### Material Source Limitations

- ...

### Clarification Record

#### C1 — <decision>

**AI Question**

...

**PM Answer**

...

**Resolved Decision**

...

### Material Assumptions / Derivations

- ...

### Readiness

- Problem Aligned: Yes / No
- Remaining material open decisions: ...

### Harness Owner Review

<!-- Optional. Added by the Harness Owner after review; do not prefill as AI. -->

</details>
```

If a subsection has no material content, omit it or state `None` only when that absence is useful for evaluation. Do not move evaluation metadata into PRD YAML frontmatter.
