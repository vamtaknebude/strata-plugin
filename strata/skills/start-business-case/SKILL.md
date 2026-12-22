---
name: start-business-case
description: Elicit, preview, confirm, and create an initial Uprali business case (title, objective, and the confirmed template) from a short decision brief.
---

# Start Business Case

Create one Uprali case from a brief (title and decision description) and confirmed template. Creation pins configuration, records its first revision and lists unanswered needs; it saves no framing, alternatives, drafts, evidence, or decisions. Use approval tools.

Use only user messages and named Uprali tools. Do not use shell, filesystem, environment, web, resource listing, or UUID tools.

When the Uprali tools are unavailable, Uprali is not connected in this client. Stop before any other step and ask the user to connect it to `https://strata-utrtwerwt.sprava.ai/api/mcp`: in Claude on the web, open the `strata` plugin's connector page and select Connect; in the Claude desktop app, open Customize, Connectors; in the Claude Code CLI, run `/mcp`; in another client, its own MCP sign-in.

Creation invariant: after `strata_record_case_intake` (chat) or `strata_review_case_creation` (MRTR) creates a case, stop tool use. On MRTR `created`, report `data.case` (`title`, `decision`, `templateName`) as final; do not re-ask. Report only `caseKey`, `caseRevisionNumber` from `data.receipt` or `data.intake.receipt`; omit `authorUserId`, `changeReason`, `idempotencyKey`, `replayed`, and invented/replayed receipts. On panel completion, acknowledge name and ID without re-confirming or re-calling `strata_record_case_intake`.

## Organization

Call `strata_connection_context` first only when the active organization is unset; do not verify explicit organization and user context.

For company facts, call `strata_read_company_profile` first; report missing facts as missing.

The server derives the authenticated user as owner and author. Never ask for owner/author, tenancy, case, revision, configuration, or idempotency fields, or display them except post-creation `caseKey` and `caseRevisionNumber`. A sponsor is not the initial owner.

## Build the normalized draft

Read [the normalized draft rules](references/normalized-draft.md) before drafting. Use [the intake contract](references/coherent-initial-case.md) for payloads, previews, and reporting.

## Ask one focused question at a time

Before routing, ask one single-line question with one ? about the top missing or ambiguous gap; no bundles or repeats:

1. decision the case is about (`brief.description`);
2. short case name (`brief.title`), when neither supplied nor inferable (disclose inferences).

Never ask separately why the member is starting the case or for a change reason. Keep volunteered reasons, constraints, deadlines, or alternatives in `brief.description` (max 2,000 chars); preserve wording, invent no facts, leave unanswered framing unset, and say details can be added after creation. Re-evaluate after each answer; route only when both brief fields are clear.

## Route the template

When clear, route once via `strata_record_case_intake` with `brief`, internal nonblank `changeReason`, and a directly constructed UUID `idempotencyKey`; omit `answers`, `routing`, and case IDs. No case is created.

Check `structured_content.data.routing`:

- `kind: "no-fit"`: stop; tell the member in plain business language that no Uprali case type fits; omit technical routing details.
- `kind: "proposal"`: confirm every proposal regardless of confidence. Keep numeric confidence, raw `templateKey`, and `judgmentId` out of user text; retain `judgmentId` and `templates` internally. With no known pending review or review-call replay, immediately call `strata_read_case_intake` with `templateKey`, `brief`, and complete `routingResult` (`structured_content.data.routing`). Use the surface the member actually sees; do not infer panel visibility from host name or Apps advertisement.

## Preview and confirm

**Pending review:** Resume the same review call with original arguments before any new-proposal read or surface choice; never confirm or write directly again.

**MCP App (panel visible):** Use the panel as preview. Point to name edit and **Create business case**; do not duplicate the preview, give code, or ask chat confirmation. Name edits do not re-route. For a template switch, call `strata_read_case_intake` with selected `templateKey`, unchanged `brief`, and full `routingResult`. Decision edits re-route; refresh the proposal.

**No panel or member reports missing:** Follow `chatNext`. For `mrtr`, open review with original arguments first. On `input_required`, continue form review of the latest proposal. On `created`, report `data.case` (`title`, `decision`, `templateName`) and safe receipt IDs. Ask in chat only on `use_current_chat`. For `current_chat`, show the existing preview and ask once. Apps alone do not prove visibility. A routing replay is new unless this interaction opened review.

**Current chat:** Use [format](references/coherent-initial-case.md#plain-language-preview): lead, `Name:`, `Decision:`, `Type of case:` (copy selected `strata_read_case_intake.template.name` verbatim), edit note, and `Shall I create it?`. Omit schemas, keys, confidence, internals, and retry rules; list options/needs only if asked. Name edits rerender; template edits reread; decisions reroute. Create only after confirmation.

**Profile prefill (current chat only):** Follow [profile prefill](references/coherent-initial-case.md#company-profile-prefill): confirm `prefilled` figures without re-entry, explain withheld `prefillCandidates`, and report unavailable matching. Never adopt an unconfirmed figure.

**Safe stops and on-demand questions:** Cancellation or hesitation creates no case; reply in plain business language. Answer explicit pre- or post-creation questions about template options or absent alternatives in plain language using published option names per [option lifecycle](references/coherent-initial-case.md#intake-selection-and-lifecycle), without code blocks, persistence internals, or disabling an active panel.

## Create from chat and report

After confirming the latest current-chat preview, selected initially or reached through `use_current_chat`:

1. Construct a UUID `idempotencyKey` directly.
2. Call `strata_record_case_intake` once with confirmed `brief`, internal nonblank `changeReason`, `answers` (`{}` plus member-given figures), `routing: { "templateKey": "<confirmed>", "templateRoutingJudgmentId": "<judgmentId>" }`, and `idempotencyKey`.
3. Verify `structured_content.data.receipt.operation` is `case.intake.recorded` and `structured_content.data.templateKey` matches the confirmed key; otherwise do not report creation.
4. Follow [receipt rules](references/coherent-initial-case.md#report-the-creation-receipt) and [option lifecycle](references/coherent-initial-case.md#intake-selection-and-lifecycle), then stop tool use.

## Recovery

Read [recovery rules](references/recovery.md) when a Uprali call fails or the user stops.

## Scope and same-turn-read rules

Use the product for evidence-aware business-case work (drafting, delegation confirmation, approval, outcome review, explanation and export) and feedback on Uprali, its plugin and connector. Answer every other question without the product's tools and views.

Company profile facts, the tenant's own company facts used for business-case work, are in scope.

Read in the same turn before any statement about case, card, delegation, or approval status.
