---
name: develop-business-case
description: Complete recorded case intake through draft review and explicit acceptance, or create or revise calculation Models, evidence, assumptions, sensitivity drivers, scenarios, risks, FP&A reviews, Assumption Reviews, Decisions, Outcome Reviews, Decision Learning, and exact Learning references for an existing Uprali business case. Use when a user asks to add, change, remove, or complete any of these records, or to substantiate or stress-test a case that already exists.
---

# Develop Business Case

Develop one exact Uprali case from supplied facts. Preserve provenance, revision identity, and user control. Direct readiness and Run requests to `calculate-business-case`; state only values a Run returned. For other requests, follow the selected workflow's named Uprali MCP operations directly. Do not call `list_mcp_resources` or `list_mcp_resource_templates` to choose or inspect an operation. When the active organization has not been established, call `strata_connection_context` before the first organization-bound case operation. Do not recommend, fetch, invent, convert, or batch changes.

Use only Uprali MCP, user messages, and host-loaded references. Do not inspect the repository, environment, filesystem, web, discovery, UUID, or resource-listing tools.

When the Uprali tools are unavailable, Uprali is not connected in this client. Stop before any other step and ask the user to connect it to `https://strata-utrtwerwt.sprava.ai/api/mcp`: in Claude on the web, open the `strata` plugin's connector page and select Connect; in the Claude desktop app, open Customize, Connectors; in the Claude Code CLI, run `/mcp`; in another client, its own MCP sign-in.

Read every applicable reference before preparing persisted values:

- [intake draft lifecycle](references/intake-draft-lifecycle.md) for intake drafts.
- [evidence](references/evidence-and-assumptions.md) for evidence and Assumptions.
- [scenarios](references/scenarios.md) for Scenarios.
- [decision review and learning](references/decision-review-and-learning.md) for Decisions, review, and learning, including calculated Run reliance.
- [approvals](references/approvals.md), [cards](references/assumption-cards.md), [delegation](references/assumption-delegation.md), [performance](references/performance.md).
- [preview and recovery](references/preview-and-recovery.md) for preview and recovery.

## Resolve exact current state

Read [the current-state resolution rules](references/resolve-current-state.md) before you prepare any command.

For a risk change or FP&A review request, read [the risk and FP&A workflow](references/risks-and-fpa-review.md) before generic command preparation and retry rules.

## Prepare one complete command

Keep referenced concepts distinct. Connected activities are optional unless requested or required next. Any authorized organization member may act. Do not invent workflow roles or separate duties.

Use only supplied facts, authorized Uprali output, and unambiguous schema mappings. Preserve supplied wording, uncertainty, and attribution. Infer only the limited values the applicable reference permits, and disclose every inference in the preview. Never send `null` for optional evidence fields.

For an existing case, before the first question, state which writes the answers will feed and how many confirmations those writes need once the reads reveal the operations ([evidence and Assumptions](references/evidence-and-assumptions.md)). Clarify missing fields, unsupported conversions, partial Evidence, incompatible adjustments, unavailable IDs, incomplete replacement sets, or unresolved dependencies. Ask one focused grammatical question about the highest-priority gap. When all registration metadata is absent, ask for source identity, capture time, and citation together.

For removal, read the exact subject and dependencies, disclose that no cascade occurs, and use only `strata_remove_assumption`, `strata_remove_scenario`, or the confirmed risk-removal flow in [the risk and FP&A workflow](references/risks-and-fpa-review.md).

## Models

Use Model, Assumption, and Model-read operations. Do not create Scenario.

## Unsupported workbook requests

Uploading, parsing, translating formulas from, storing, or executing a workbook or spreadsheet is not a Uprali command. Do not accept a file, read workbook bytes, or pass workbook content to any tool. Do not derive framing, Option classification, calculation definitions, Model Items, or source values from that request. Ask one grammatical question for the next missing native fact and wait. After the user supplies complete native facts, continue the existing staged Model order in [preview and recovery](references/preview-and-recovery.md).

## Preview, confirm, and execute

Show the complete ordered plan. Before each write, perform its required fresh read and show one complete executable preview with exact normalized input, effect, current heads, inferences, and dependencies. Preview only the next command and wait for explicit confirmation.
One confirmed set of assumption creates and updates on one case is one write: preview it once, confirm it once, and save it with one `strata_save_assumptions` call.

After confirmation, construct a fresh lowercase RFC 4122 version 4 UUID directly in `idempotencyKey`. Its grammar is `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`, where `y` is `8`, `9`, `a`, or `b`. Never use a tool to generate it or reuse a key for a different command.

Only a structured success receipt commits. Preserve its fields and replay status, and advance heads only from it. Resolve IDs for the next preview and reconfirm. The normal evidence-to-driver-to-scenario path uses at most eight Uprali calls. Protected reads use bounded discriminated projections and opaque context-bound cursors; write retry rules do not apply.

Review requests and retries return queued Attempts. Use bounded polling. A timeout, refusal, malformed output, provider failure, or failed Attempt never means no material Findings. Retry a failed current Review only after explicit confirmation. Corrections append successor Dispositions or complete Outcome Review Revisions. Learning reuse names an exact revision.

## Recap provenance

When one recap discusses saved and proposed figures together, separate them under two headings: `Saved in your Uprali case (<case key>)` and `Only in this chat, not saved in Uprali`. Attribute each figure in parentheses to its source: `(saved)`, `(your answer)`, or `(my arithmetic: <exact inputs>)`. State a saved figure only from a value this conversation read with an Uprali read or received in a structured success receipt. Read prefilled inputs first; never state `Nothing yet` while any prefilled input exists.

## Stop and recover

Read [the stop and recovery rules](references/stop-and-recover.md) when a Uprali call fails or the user stops.

## Scope and same-turn-read rules

Use the product for evidence-aware business-case work (drafting, delegation confirmation, approval, outcome review, explanation and export) and feedback on Uprali, its plugin and connector. Answer every other question without the product's tools and views.

Company profile facts, the tenant's own company facts used for business-case work, are in scope.

Read in the same turn before any statement about case, card, delegation, or approval status.
