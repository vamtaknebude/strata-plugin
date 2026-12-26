# Intake input and preview contract

Use this reference for internal `strata_record_case_intake` and `strata_read_case_intake` inputs, host-specific previews, plain-language explanations, and post-creation reporting. The tool declarations remain authoritative for mechanical bounds.

## Contents

- [Brief and internal change reason](#brief-and-internal-change-reason)
- [Weak-input diagnostics](#weak-input-diagnostics)
- [Intake selection and lifecycle](#intake-selection-and-lifecycle)
- [No-fit routing](#no-fit-routing)
- [Plain-language preview](#plain-language-preview)
- [MCP App panel preview and edits](#mcp-app-panel-preview-and-edits)
- [Company-profile prefill](#company-profile-prefill)
- [Behind-the-scenes creation behavior](#behind-the-scenes-creation-behavior)
- [Exact tool input](#exact-tool-input)
- [Retry identity](#retry-identity)
- [Report the creation receipt](#report-the-creation-receipt)

## Brief and internal change reason

`brief.title` is a short noun phrase identifying the case (1–200 characters).

`brief.description` is the decision brief in the member's words (1–2000 characters). Routing reads it to propose a template, and creation saves it on the initial revision. Preserve concrete measures, thresholds, service levels, and volunteered extra details (reasons for starting the case, constraints, deadlines, or alternatives) within 2000 characters without inventing facts or metrics. Leave unanswered framing details unset until post-creation editing.

`changeReason` is a nonblank internal string (1–1000 trimmed characters) required by the tool input schema. Never ask the member for a change reason or display it in any preview or report. Supply a clear nonblank internal value behind the scenes in routing and creation calls (for example `"Propose template for initial business case intake"` for routing and `"Create initial business case from confirmed brief"` for creation).

The authenticated Uprali user is the server-derived owner and author. Keep identity, tenancy, and internal schema labels strictly behind the scenes; never substitute a named sponsor or stakeholder, and never display owner/author, change-reason, schema-field, raw identifier, confidence, or retry labels to the member.

## Weak-input diagnostics

Ask one focused question when any of these conditions holds:

- `brief.description` names a topic without a decision;
- `brief.title` is absent and the description supports no concise inferred title; or
- `brief.description` exceeds 2000 characters (including volunteered details) or `brief.title` exceeds 200 characters.

Placeholders such as "to be determined" and "etc." are not facts. Do not ask separate questions for optional details such as framing statements, deadlines, constraints, or alternatives; tell the member in plain language that extra details can be added after the case is created.

## Intake selection and lifecycle

After `kind: "proposal"`, resume any known pending review or review-call replay with its original arguments before reading a new proposal; a routing replay alone is new. With no pending review, call `strata_read_case_intake` with the chosen `templateKey`, the original `brief`, and the complete `routingResult`. Match `answers.options` to published `options` (`label ?? optionType`) when you need published option names. With no pending review, call `strata_read_case_intake` again with the updated `templateKey`, unchanged `brief`, and complete `routingResult` if the offered template changes.

Unless the member explicitly asks before creation which template options creation selects, keep non-App pre-creation previews limited to the items in [Plain-language preview](#plain-language-preview). Do not output option dumps, selection rules, or remaining-needs lists in the default preview.

When the member explicitly asks before creation which template options creation selects, or asks after creation why no saved alternatives appear yet, answer in ordinary plain business language using the published option names from `strata_read_case_intake`:

- **Automatic option selection:** Multi-product (`Status quo`, `Forecast`) and the two-option templates automatically select every published option; no repeated option selection is needed. Multi-option investment toggles its user-named options explicitly.
- **Support-AI (`Status quo`, `Buy`, `Build`):** creation from chat (`answers: {}`) leaves option selection unanswered until remaining intake questions are completed, whereas the MCP App creation panel pre-selects `Status quo` and `Buy` unless changed in the panel.
- **Draft-acceptance lifecycle:** initial intake selections become saved case alternatives—and the template's assumptions and calculation model are adopted, enabling calculation—only once a draft is reviewed and explicitly accepted. Zero saved alternatives before draft acceptance is expected and does not indicate lost options or a broken case; do not invent repair steps or ask again for an already satisfied selection.
- When answering an on-demand question while an MCP App creation panel is visible, answer in ordinary chat text (never a code block), expose no internal persistence steps, and do not disable or replace the active creation panel.

Offer supported next steps (completing remaining questions or requesting and reviewing a draft) only after creation, without starting that next task in the same turn.

## No-fit routing

- `kind: "no-fit"` with a non-null `judgmentId`: the member picks a published template from `strata_list_case_templates`; then call `strata_read_case_intake` with that `templateKey`, the `brief`, and the complete `routingResult`.
- `kind: "no-fit"` with a null `judgmentId`: stop; tell the member in plain business language that no Uprali case type fits; omit technical routing details.

## Plain-language preview

Use this format only when `chatNext.path` is `current_chat`, or when `strata_review_case_creation` returns `use_current_chat`, and no panel is visible. For `chatNext.path` `mrtr`, call the review tool before asking for confirmation in chat. A member's report that the panel is missing also selects the `chatNext` path; a host name or Apps advertisement does not establish visibility. Present one preview in ordinary chat text—never inside a code block—containing only:

1. a short lead naming the case that will be created in Uprali (for example, `Here is the business case I will create in Uprali:`);
2. `Name: <case name>`;
3. `Decision: <decision text>`;
4. `Type of case: <the selected template's exact name from strata_read_case_intake.template.name, without raw keys or confidence scores>`; copy the returned name verbatim, without shortening or rewriting it;
5. when `prefilled` is not empty, one plain line per figure, `<label>: <value> (from your company profile)`, and a note that the member can confirm or give a different value;
6. a plain sentence noting that the member can change the name and decision text after the case is created (plus, when the member volunteered reasons, constraints, deadlines, or alternatives, that extra details can be added after creation); and
7. a confirmation question such as `Shall I create it?`.

Do not include owner/author, change reason, brief schema labels, objective-mapping notes, raw template or judgment identifiers, routing confidence scores, internal persistence lists, or idempotency and retry rules.

**Corrections on the current-chat path:**

- If the member changes the case name or picks another template offered by routing, update the preview without re-running routing. After rereading for a template change, use a visible panel as the sole confirmation surface; if no panel is visible, follow the proposal's existing `chatNext` and, on `current_chat` or after `use_current_chat`, re-render the full chat preview and ask again.
- If the member gives a different value for a prefilled figure, or confirms a withheld figure, re-render the preview with that value; do not re-run routing.
- Create only after explicit confirmation of the latest preview.

**Decision edits after rerouting:** Re-run routing with the updated brief. On `kind: "no-fit"` with a non-null `judgmentId`, the member picks a published template from `strata_list_case_templates`; on `kind: "no-fit"` with a null `judgmentId`, stop in plain language. A known pending review or review-call replay takes precedence; resume its original arguments before a new-proposal read or surface choice. A routing replay alone is a new advisory. With no pending review, call `strata_read_case_intake` with the selected `templateKey`, updated `brief`, and complete `routingResult`; use the panel when visible, otherwise follow its new `chatNext`. For `mrtr`, review before any chat confirmation; show the complete preview only on `current_chat` or after `use_current_chat` when no panel is visible.

## MCP App panel preview and edits

Neither `strata_connection_context` nor `strata_read_case_intake` returns an App-support flag, so rely on host-level panel visibility and member feedback.

After `strata_record_case_intake` returns `kind: "proposal"`, first resume any known pending review or review-call replay with its original arguments. A routing replay alone is a new advisory. With no pending review, call `strata_read_case_intake` with `templateKey`, `brief`, and the complete `routingResult` so MCP App hosts render the creation panel with **Case name** prefilled and **Create business case** active.

When the host renders the creation panel:

- Treat the creation panel as the preview. Send at most a brief plain-language pointer to review or edit the case name (or change the template) and click **Create business case** in the panel.
- Emit no duplicate chat preview and no code block, and ask for no typed chat confirmation.
- Edits to the case name made directly in the panel require no routing re-check.
- If the member asks in chat to switch to another template offered in `routingResult.templates`, refresh the panel by calling `strata_read_case_intake` with that `templateKey`, the `brief` unchanged, and the complete `routingResult`.
- If the member asks in chat to change the decision text before creating, first resume any known pending review or review-call replay with its original arguments; a routing replay alone is new. With no pending review, re-evaluate template routing with `strata_record_case_intake`, then refresh the panel via `strata_read_case_intake` on `kind: "proposal"`. On `kind: "no-fit"` with a non-null `judgmentId`, the member picks a published template from `strata_list_case_templates` and the panel is refreshed by calling `strata_read_case_intake` with that `templateKey`, the `brief` unchanged, and the complete `routingResult`. On `kind: "no-fit"` with a null `judgmentId`, stop in plain language.
- When the panel reports completion, acknowledge the saved case name and case identity in plain business language without asking for another confirmation or calling `strata_record_case_intake` again.

## Company-profile prefill

`strata_read_case_intake` (preview) and `strata_record_case_intake` (creation) return `prefilled`, `prefillCandidates`, and `prefillStatus`. Never show these field names, `fieldKey`, `reason` codes, or `prefillJudgmentId` to the member.

- **Current-chat creation only:** show each `prefilled` entry by `label` and `value` for confirmation or override; do not ask the member to type a shown figure again. A confirmed figure stays out of `answers`; the server fills omitted keys. Put each member override in `answers.keyInputs` as `{ "key": "<prefilled key>", "value": <member value> }`. Send `answers.offeredPrefillKeys` = keys of every shown `prefilled` figure. Send `answers.clearedPrefillKeys` = keys of shown figures left out (neither confirmed nor overridden), so the server leaves them unfilled.
- For current-chat creation, explain `prefillCandidates` with `status` `uncertain` in plain language: the profile holds `<fact.label>: <fact.value>` but may not apply to this decision (reason `missing_establishing_context`, `ambiguous_applicability`, `conflicting_candidates`, or `applicability_check_unavailable`); ask whether to use it or supply another value. With `status` `incompatible`, say the figure does not fit the field (`incompatible_value_kind`, `incompatible_unit`, `incompatible_currency`, or `incompatible_period`) and ask for a value in the field's terms. Put a confirmed or supplied value in `answers.keyInputs` with `fieldKey` as `key`. Never enter a candidate without confirmation.
- On an eligible no-panel MRTR path, open the review form before any chat confirmation. The review request has no `answers` field, so do not solicit profile-figure confirmation or overrides in chat before opening it. Follow the returned state. If an edit produces another `input_required`, continue the same review so the member can approve the revised proposal. Report creation when the review returns its creation receipt. Ask for chat confirmation only on `use_current_chat`.
- `prefillStatus` `unavailable` in a current-chat preview: call `strata_read_company_profile`, tell the member automatic matching was unavailable, and offer exact-label `uncertain` facts for explicit confirmation; handle `incompatible` candidates as above. Adopt nothing silently or invent a default. In a creation result, report the receipt, say automatic matching was unavailable, and make no further tool call.
- `prefillStatus` `skipped_empty`: say nothing about prefill.
- MCP App host: list the `prefilled` figures in the brief panel pointer and say they can be corrected after creation. For `prefillCandidates`, explain in plain language why the figure was not prefilled and say it can be added after creation; do not ask the member to confirm or supply it in chat, because the panel submits only option selections.
- After creation, compare the previewed figures the member neither overrode nor confirmed from `prefillCandidates` against `structured_content.data.prefilled` for current-chat creation or `structured_content.data.intake.prefilled` for MRTR; report any such figure that was not applied or that changed.

## Behind-the-scenes creation behavior

Keep these server mechanics internal; never show a persistence list or database object breakdown to the member:

- Routing records one template routing judgment and creates no case.
- Creation atomically writes the case identity, initial revision (`brief.title` and `brief.description`, with decision question, materiality statement, counterfactual left `null`, and empty constraints until later edits), pinned template configuration, initial intake answers (auto-selecting published options for Multi-product and the two-option templates, and filling omitted key inputs only from company-profile facts the server judges applicable, reported in `prefilled`, while withheld facts return in `prefillCandidates`), and the `case.intake.recorded` receipt with remaining `needs`.

## Exact tool input

Both writes use `strata_record_case_intake`. For a fresh proposal with no known pending review or review-call replay, call `strata_read_case_intake` with `templateKey`, `brief`, and the complete `routingResult` between routing and confirmation.

Routing call:

```json
{
  "idempotencyKey": "<new UUID>",
  "changeReason": "<internal nonblank reason>",
  "brief": {
    "title": "<short case name>",
    "description": "<decision brief>"
  }
}
```

Use this direct-create payload only when no panel is visible, the member has explicitly confirmed the latest chat preview, and the path is either `current_chat` or `use_current_chat` returned by review. For eligible no-panel `mrtr`, call `strata_review_case_creation` before any chat confirmation. Continue any pending form round with the original review arguments. Use this direct-create payload only if review returns `use_current_chat` (`answers` per [Company-profile prefill](#company-profile-prefill); `{}` only if no `prefilled` figure shown and no override given; an unconfirmed withheld candidate stays out of `answers` entirely — no `keyInputs` entry and no `clearedPrefillKeys` entry, per the candidates bullet above):

```json
{
  "idempotencyKey": "<new UUID>",
  "changeReason": "<internal nonblank reason>",
  "brief": {
    "title": "<confirmed short case name>",
    "description": "<confirmed decision brief>"
  },
  "answers": {
    "offeredPrefillKeys": ["<shown prefilled key>"],
    "clearedPrefillKeys": ["<left-out shown key, if any>"]
  },
  "routing": {
    "templateKey": "<templateKey from the routing result>",
    "templateRoutingJudgmentId": "<judgmentId from the routing result>"
  }
}
```

The routing call omits `answers` and `routing`. The creation call requires `answers` (per Company-profile prefill; `{}` only if no `prefilled` figure shown and no override given; an unconfirmed withheld candidate stays out of `answers` entirely — no `keyInputs` entry and no `clearedPrefillKeys` entry) and `routing`. Neither call accepts a case identifier, an identity field, or `null` for any property. Send the brief confirmed in the latest preview.

## Retry identity

Keep retry identity strictly behind the scenes:

- An unchanged retry after timeout or a lost response uses the same UUID, fields, array order, array items, and omitted properties.
- A correction to the decision text changes intent. First resume any known pending review or review-call replay with its original arguments; a routing replay alone is a new advisory. With no pending review, rerun routing; on `no-fit` with a non-null `judgmentId`, the member picks a published template from `strata_list_case_templates`, and on `no-fit` with a null `judgmentId`, stop in plain language; then read the full proposal. Use its visible panel when present; only with no panel follow its new `chatNext`. For `mrtr`, review the original brief and change reason with that proposal’s `idempotencyKey` and `routingJudgmentId` before any chat confirmation; do not substitute a UUID. For `current_chat` or `use_current_chat`, show and reconfirm the complete preview. A template switch also requires a fresh intake read and the actual confirmation surface. Use a new UUID only for a genuinely new routing attempt or a confirmed direct-create path.
- `replayed: true` on creation means the original transaction already succeeded; report its safe receipt identifiers and stop retrying. A replayed routing result is only an advisory: read the complete proposal and continue on its actual confirmation surface; it is not a creation receipt.
- `COMMAND_REUSED` means the same UUID reached the server with different input; do not guess which version won.

For a stale later edit, `currentCaseHead` or `currentSubjectHead` is remediation data, not permission to overwrite. Read the current exact revision with `strata_read_case`, compare it with the member's intended change, show a plain-language edit preview, reconfirm, and use a new UUID behind the scenes.

## Report the creation receipt

When `strata_review_case_creation` returns `kind: "created"`, the member reviewed and approved the final values directly in the form (invisible to chat). Report the saved name, decision, and case type from `structured_content.data.case` (`title`, `decision`, `templateName`) as the member's confirmed choices. Any differences from the initial proposal are the member's own form edits; never question why they changed, treat them as a mismatch, ask for approval again, or offer to revert them.

After current-chat creation or MRTR creation succeeds, stop tool use and give a plain-language report that:

- states only the safe saved case identity (`caseKey` and `caseRevisionNumber` from `structured_content.data.receipt` for current-chat creation, or `structured_content.data.intake.receipt` for MRTR; never `authorUserId`, `changeReason`, `idempotencyKey`, or `replayed`);
- names any selected options using published option names from `strata_read_case_intake`, stating when options were selected automatically (Multi-product and the two-option templates) or noting when option selection remains unanswered (Support-AI created from chat);
- explains that initial intake selections become saved alternatives—and template assumptions and the calculation model are adopted, enabling calculation—only once a draft is reviewed and explicitly accepted;
- reports applied figures, withheld candidates, and remaining needs from `structured_content.data` for current-chat creation and `structured_content.data.intake` for MRTR; and
- offers supported next steps (completing remaining questions or requesting and reviewing a draft) without starting that next task in this turn.
