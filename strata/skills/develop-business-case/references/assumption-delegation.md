# Assumption delegation

Use this reference when the user asks to delegate a prospective or existing Case Assumption to a named Organization member, to delegate a whole Assumption Card to a named member in one request, or to act on such a delegation: revise the request, find assigned, created, or adoptable work, save or submit a Response, return a Submission for correction, adopt a Submission, cancel a request, or inspect history.

Use only these thirteen catalogued tools: `strata_list_organization_members`, `strata_create_assumption_delegation`, `strata_update_assumption_delegation_request`, `strata_list_assumption_delegations`, `strata_read_assumption_delegation`, `strata_save_assumption_delegation_response`, `strata_submit_assumption_delegation_response`, `strata_return_assumption_delegation_submission`, `strata_adopt_assumption_delegation_submission`, `strata_cancel_assumption_delegation`, `strata_decline_assumption_delegation`, `strata_delegate_assumption_card`, and `strata_list_assumption_cards`. Copy every identifier byte-for-byte from a Uprali receipt into its matching ID field. Read [preview and recovery](preview-and-recovery.md) before any mutation: every delegation write follows that ordered plan, preview, confirmation, one-mutation, receipt, and recovery contract, and this reference states only the delegation-specific inputs and read sequences.

## Concepts

A delegation asks one Organization member, the assignee, to supply the Response for one Assumption. A request revision is one immutable version of the ask; a Response revision is one immutable draft or submitted answer under one request revision; a Submission is the submitted Response revision awaiting adoption; a Return sends a Submission back for correction; a Cancellation closes an open request. History keeps each entry distinct: drafts, Submissions, Returns, and the Cancellation each appear as their own ordered entries.

Any active member of the Organization may perform every operation: create, revise, save, submit, return, cancel, list, and read. Assignment controls responsibility, not access. A member who is neither the requester nor the assignee may still act. Show Response and Evidence content exactly as Uprali returns it; never mask content from another member of the same Organization.

## Resolve the assignee

Resolve the assignee before any other delegation call. Call `strata_list_organization_members` with the supplied name as `query`, which matches as a case-insensitive literal substring of display name or email. When the page holds several matches, present every match with its display name and email and wait for the user to select one. When a `nextCursor` is returned, continue with the same `query` to see the rest. Never invent a User ID, never ask the user for an internal ID, and never place a name where an ID field belongs. The selected member's returned `userId` is the `assigneeUserId`.

## Create or revise the request

Build the request only from returned identifiers: the Decision Cycle, the shared or Option scope, the Assumption key for a prospective Assumption or the exact current Assumption Revision for an existing one, the optional exact Model Item target, a nonblank question, and an optional due date. For a prospective Assumption the target names its key and scope; for an existing Assumption the target names its current Assumption Revision. A Model Item target names the exact Model Item definition. A revision keeps the original assignee: `strata_update_assumption_delegation_request` takes no assignee field, and a revised request requires a new Submission before adoption.

Preview the complete normalized request with `strata_create_assumption_delegation` or `strata_update_assumption_delegation_request` as the named tool, obtain confirmation, then call exactly once with a fresh key. Preserve the receipt's delegation and request revision IDs; they are the heads for the next step.

## Delegate a whole card

Delegate every current Assumption on one Assumption Card with one `strata_delegate_assumption_card` call, which creates one Assumption Delegation per current Assumption as one atomic batch. Resolve the assignee exactly as "Resolve the assignee" states. Read the current card entries with `strata_list_assumption_cards` and resolve the current Case head. Pin every present Assumption from that read: `investmentCaseId`, `cardKey`, `assigneeUserId`, the nonblank `question`, `expectedCaseRevisionId`, the complete `expectedAssumptionRevisions` pairs, the optional `dueDate`, and a fresh key.

Preview the complete batch before the call: the card, every Assumption key with its pinned revision, the assignee, and the question. Obtain confirmation, then call once. Preserve the receipt's `batchId`, `delegationIds`, and `caseRevisionId`; they are the heads for the next step.

When any card input is missing or already has an open delegation, the command creates nothing and identifies every blocking field key; report those keys and make no further write until the inputs are fixed. On a stale case head or a moved Assumption revision set, read fresh card and case state, show the entire changed preview, obtain fresh confirmation, and use a new key. Retry an ambiguous result only with the same key and byte-identical input; `replayed: true` ends recovery.

## Discover work and read history

Find assigned work with `strata_list_assumption_delegations` and `view` `assigned_to_me`. Its default lifecycle is `awaiting_response`; pass lifecycle `open` to list `awaiting_response` and `awaiting_adoption` together. Find created work with `view` `created_by_me`, and pending Submissions with `view` `awaiting_adoption`, optionally bounded by case or lifecycle. These reads need no confirmation and are safe to retry. Inspect one delegation with `strata_read_assumption_delegation`, which returns the current state with its `caseTitle`, lifecycle, available actions, blockers, and assignee status, plus the newest-first Request history and the selected Request's Response history. Start without a cursor to refresh; keep a cursor only to continue its page.

## Read the grouped inbox

`strata_list_assumption_delegations` with `view` `assigned_to_me` returns `groups`, one per Assumption group. Each group carries `batchId`, `caseKey`, `caseTitle` (the newest title of the decision cycle's case revisions), `decisionCycleId`, nullable `card`, `children`, `question`, `dueDate`, `requester`, and `recordedAt`. Each child carries `assumptionId`, `assumptionKey`, `delegationId`, `lifecycle`, `latestReturn`, `dueDate`, `overdue`, `submittedAt` (the instant of the latest Submission, or null before one exists), and `returned`. `returned` is true for an `awaiting_response` or `awaiting_adoption` child when the Delegation's latest Submission, over all its Request revisions, was returned; it is false when the Delegation has no Submission and for every other lifecycle. When present, `card` carries `key`, `title`, nullable `owner`, nullable `approver`, and `stage` (`Draft`, `Proposed`, `Challenged`, `Validated & Committed`, `Approved`, or `Monitored`). Each non-null `owner` or `approver` carries `userId`, nullable `displayName`, and `email`. Only the assignee inbox exposes grouped output; `created_by_me` and `awaiting_adoption` return flat `delegations`. These reads need no confirmation and are safe to retry.

## Save and submit a Response

Save incomplete or complete scalar and series drafts with `strata_save_assumption_delegation_response` against the exact current request head. A scalar draft carries the typed value when known; a series draft carries one point per requested relative-period key in requested coverage order, each point holding one compatible value or one Not Applicable reason. Name confidence, rationales, the sensitivity designation, and the ordered Evidence links when the user supplies them. Submit only complete content with `strata_submit_assumption_delegation_response`: one complete typed scalar value, or exact complete series coverage with a value or a reason for every point, plus confidence with its rationale, a general rationale, an explicit sensitivity designation, and 0-50 ordered Evidence links (a number can be sent without a source, so zero links are complete). Anything less reports `INCOMPLETE_RESPONSE` with no write. Preview the exact Request and Response heads, obtain confirmation, then call once.

## Return a Submission

Return the exact current Submission with `strata_return_assumption_delegation_submission`, a nonblank reason, and the exact Request, Response, and Submission heads. The returned Submission keeps its content, author, submitter, Evidence order, and history, but it can never be adopted. Correction requires a successor Response draft and another explicit Submission. Preview all three heads and the reason, obtain confirmation, then call once.

## Adopt a Submission

Discover adoptable work with `strata_list_assumption_delegations` and `view` `awaiting_adoption`. Read the exact delegation with `strata_read_assumption_delegation` immediately before every Adoption attempt.

Present the fresh `adoptionPreview`. It carries the exact submitted scalar value or series points with ordered Evidence, the fixed assignee with membership status, and the new target (Assumption key and scope) or the replacement target (current Assumption Revision). It carries the current Case head, the optional Model head, freshness and blockers with the available actions, the current binding, the requested baseline, and the intended stable Assumption. It states whether a Model Revision occurs: `modelContext: null` means the Submission is unlinked and no Model Revision occurs; `noModelRevisionRequired: true` means the binding is already correct and no Model Revision occurs; `false` means one Model Revision establishes or changes the binding. Omit the adopt command when any blocker is present.

Accept no edited Response and no caller-selected owner. The server derives the adopter from the authenticated member and keeps the fixed responsible assignee. Obtain one confirmation for the complete normalized input, construct a fresh RFC 4122 version 4 key only after confirmation, call `strata_adopt_assumption_delegation_submission` exactly once, and preserve the receipt including `modelRevisionId` (null when no Model Revision occurred). Retry an ambiguous result only with the same key and byte-identical input; `replayed: true` ends recovery.

Treat any stale Request, Response, Submission, Assumption, Option Revision, Case, Model, input trait, binding, currency, or series-coverage result as confirmation-invalidating: read fresh state, show the entire changed preview, obtain fresh confirmation, and use a new key. Never invent a correction and never silently change the target.

After the Adoption, report the card status from a `strata_list_assumption_cards` read in the same turn. Adoption produces new Assumption Revisions that count as confirmed; the card shows `confirmed` only when the current revision of every Assumption on it counts as confirmed.

Preserve the new and replacement, unlinked and Model-linked, Response author, submitter, fixed responsible assignee, adopter, Adoption, optional Review, and ordinary later editing distinctions. The optional Review stays advisory over the exact adopted Revision; see [decision review and learning](decision-review-and-learning.md). Later editing writes a successor that leaves the adopted Revision and its source intact; see the [evidence and assumption contract](evidence-and-assumptions.md).

Any active member of the Organization may adopt a Submission and inspect the same tenant content. Assignment controls responsibility, not access. This reference adds no approver, owner, assignee-only, requester-only, reviewer, role, group, notification, reminder, comment, masking, or separation rule.

## Cancel a request

Cancel an open request with `strata_cancel_assumption_delegation` at its exact current Request head and a nonblank reason. Preview the delegation, its head, and the reason, obtain confirmation, then call once.

## Decline a request

Decline an open request that this member cannot answer with `strata_decline_assumption_delegation` at its exact current Request head, with an optional note. Any active member of the organization may decline; no assignee or ownership check applies. The declined delegation is closed: the card counts as not assigned and the requester can ask another member. Preview the delegation, its head, and the note when present, obtain confirmation, then call once.

## Preserve value distinctions

Keep missing, zero, and Not Applicable distinct. An omitted draft field or series point is missing content, never a zero and never a reason. A numeric zero is an explicit `"0"` value. A Not Applicable point carries `notApplicableReason` and no value; a point must never carry both. Keep the requested value kind, the `count` or `percent` unit, and the series currency, which the series states once while a point never names its own currency. Cover a series with exactly one point per ordered requested key; omitted periods do not carry forward. Keep Evidence links unique, ordered, and each labeled with one Evidence role: `supporting`, `contradicting`, `contextual`, or `superseding`. A draft link carries only its evidence item and its role. Keep draft, Submission, Return, and Cancellation entries distinct in history with unchanged kind, unit, currency, series points, and Evidence order.

## Scope and same-turn reads

Use the product for evidence-aware business-case work (drafting, delegation confirmation, approval, outcome review, explanation and export) and feedback on Uprali, its plugin and connector. Answer every other question without the product's tools and views. Company profile facts, the tenant's own company facts used for business-case work, are in scope. Read in the same turn before any statement about case, card, delegation, or approval status.

## Recovery

- Invalid draft: identify the exact field and ask for a correction. Never invent a repair or convert the value.
- Stale batch heads: on `CASE_REVISION_CONFLICT` or `STALE_STATE` from `strata_delegate_assumption_card`, read fresh card and case state, compare it with the confirmed input, show the entire changed preview, obtain fresh confirmation, and use a new key.
- Rejected batch inputs: on `CARD_INPUT_REJECTED` report the named field keys and reasons (`missing`, `open_delegation`) and make no further write until the inputs are fixed.
- Incomplete Submission: report `INCOMPLETE_RESPONSE` and make no mutation call.
- Stale head: read fresh state with `strata_read_assumption_delegation`, compare it with the confirmed input, show the entire changed preview, obtain fresh confirmation, and use a new key.
- Stale adoption facts: on `ADOPTION_STALE` or `CASE_REVISION_CONFLICT` read fresh state with `strata_read_assumption_delegation`, compare it with the confirmed input, show the entire changed preview, obtain fresh confirmation, and use a new key.
- Adopted Submission: on `SUBMISSION_ADOPTED` stop; the Adoption already exists. Report it without a second mutation.
- Reused adoption key: on `COMMAND_REUSED` stop, reconstruct the command, preview, reconfirm, and use a new key. Never issue a second mutation after a definitive error.
- Inactive assignee or concluded Cycle: stop with the authorized error. Do not change the target or reroute the request.
- Ambiguous transport: retry once with the same key and byte-identical input. `replayed: true` ends recovery successfully.
- Changed input with a used key: stop on `COMMAND_REUSED`, reconstruct the command, preview, reconfirm, and use a new key. Never issue a second mutation after a definitive error.
