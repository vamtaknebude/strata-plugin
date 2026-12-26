# Evidence and assumption contract

Use this reference before previewing `strata_register_evidence` or `strata_save_assumption`. The tool declaration owns mechanical bounds; this reference owns semantic distinctions and completeness.

## Contents

- [Evidence qualification](#evidence-qualification)
- [Evidence preview](#evidence-preview)
- [Evidence input shape](#evidence-input-shape)
- [Assumption completeness](#assumption-completeness)
- [Typed values](#typed-values)
- [Evidence roles and estimates](#evidence-roles-and-estimates)
- [Assumption preview](#assumption-preview)
- [Assumption input shapes](#assumption-input-shapes)
- [Assumption batch preview](#assumption-batch-preview)
- [Assumption batch input shape](#assumption-batch-input-shape)
- [Batch pre-confirmation rejections](#batch-pre-confirmation-rejections)

## Evidence qualification

An evidence registration stores inert metadata only. It does not fetch, upload, parse, authenticate to, or validate the truth of a source.

For a URL source require:

- exact HTTPS `uri`;
- exact `capturedAt` instant with UTC offset;
- nonblank `citation` identifying what the user is citing; and

For a manual statement require:

- nonblank `manualDescription` naming the statement and its origin;
- exact `capturedAt` instant;
- nonblank `citation`.

Record `locator`, `excerpt`, `observedAt`, and `supersedesEvidenceItemId` only when supplied or resolved from authorized Uprali output. Do not treat an inaccessible URL, pasted title, or assistant summary as source content. Ask for the missing metadata instead of inventing it.

## Evidence preview

Render every field exactly:

```text
Next command: strata_register_evidence
Case: <authorized exact case identity>
Change reason: <exact text>
Source: <url + HTTPS URI + capturedAt, or manual_statement + description + capturedAt>
Citation: <exact text>
Locator / excerpt / observedAt / supersedes: <exact values or not recorded>
Effect: creates immutable inert evidence metadata; creates no case revision.
Idempotency key: generated only after confirmation; reused only for one unchanged ambiguous retry.
```

After success, retain `evidenceItemId` and `sourceArtifactId`. Link the evidence item, not the URL, to an assumption.

## Evidence input shape

The executable preview for a URL source has this exact nesting. The block is a non-executable shape template: replace every angle-bracket placeholder with authorized IDs and supplied values before previewing or calling a tool. Omit an optional evidence field rather than inventing it. The preview deliberately omits `idempotencyKey`; add that one field only after confirmation.

```json
{
  "investmentCaseId": "<investmentCaseId>",
  "changeReason": "<change reason>",
  "evidence": {
    "citation": "<citation>",
    "locator": "<locator when supplied>",
    "observedAt": "<instant when supplied>",
    "source": {
      "kind": "url",
      "uri": "<https URI>",
      "capturedAt": "<instant>"
    }
  }
}
```

For a manual statement, replace only `evidence.source` with `{"kind":"manual_statement","manualDescription":"<supplied description>","capturedAt":"<instant>"}`.

## Assumption completeness

One assumption preview must include:

- exact current `expectedCaseRevisionId`;
- `caseAssumptionId` and `expectedAssumptionRevisionId` together only for a revision;
- for a field-backed Assumption, `fieldKey` selecting the configured case field; or
- for a Model-native Assumption, the complete scalar or series value that matches its exact Model Item contract, without `fieldKey`;
- workbook uploads, cells, formulas, and translated expressions are not Assumption values or Model definitions;
- stable `assumptionKey`;
- `scope` as shared or one exact visible alternative ID;
- the authenticated Uprali user as the server-derived accountable owner, except when a save changes only `isSensitivityDriver`: then the assumption keeps its owner, provenance and derivation; `ownerUserId` is not a public tool input;
- one typed `value`;
- `applicablePeriod` with exact forward-ordered dates when the value is period-specific;
- `confidenceLevel` and concrete `confidenceRationale`;
- decision-use `rationale`;
- complete unique evidence links with roles; and
- explicit `isSensitivityDriver`.

Do not infer that every assumption is flexible. Driver designation is an explicit persisted fact. Do not link the same evidence item twice under different roles in one assumption.

For a series Assumption, use the exact `authoringModelRevisionId` returned by the in-progress Model receipt. List the first and last covered Relative Period keys and one point for every ordered covered key. A compact instruction is not executable input. Expand it in the preview before confirmation. Relative Period keys remain relative; do not derive dates from their durations or labels.

For a staged Model path, save an `in_progress` Model, scalar Assumption, complete series Assumption, and `finished` successor Model in that order. Advance the exact Case head from each receipt. Preserve Model Item and Assumption keys. Use the root receipt's stable Model identity and Model Revision for the successor, and bind it using the observed Assumption keys.

## Typed values

Use exactly one value kind. Monetary values come in two forms: the authored form that an input tool such as `strata_save_assumption` accepts, and the realized form that a read tool such as `strata_read_case` returns. The field names differ between the forms, so never send a realized field and never expect an authored field on read.

- `numeric`: decimal string plus `unitKey` of `count` or `percent`;
- `numeric_range`: lower and upper decimal strings with `unitKey` of `count` or `percent`, interval bounds chosen from `()`, `(]`, `[)`, `[]`, and lower below upper (equal endpoints only under `[]`);
- `money`: authored `{ "kind": "money", "amount": "<decimal in major unit>", "currencyCode": "<supported code>" }` on input; realized `{ "kind": "money", "amountCents": "<integer smallest-unit amount>", "currencyCode": "<supported code>" }` on read. Money carries no symbol, locale, or display precision;
- `money_range`: authored `{ "kind": "money_range", "lower": "<decimal in major unit>", "upper": "<decimal in major unit>", "bounds": "<one of () (] [) []>", "currencyCode": "<supported code>" }` on input; realized `{ "kind": "money_range", "lowerAmountCents": "<integer smallest-unit amount>", "upperAmountCents": "<integer smallest-unit amount>", "bounds": "<same bounds value sent>", "currencyCode": "<supported code>" }` on read, with lower below upper (equal endpoints only under `[]`);
- `text`: supplied text;
- `boolean`: literal true or false;
- `date`: exact `YYYY-MM-DD`;
- `date_range`: exact lower/upper dates with `[)` bounds and lower before upper.

Send only a currency code the tool schema publishes: the schema carries the supported-code enum, and a code outside that set is rejected. Do not list codes from memory.

Never convert “about one million,” fiscal quarters, local currency labels, percentages expressed as fractions, or date phrases without confirmation of the exact persisted representation. Preserve the user's unit and currency semantics; a number without its intended unit, or money without its currency code, is incomplete.

## Evidence roles and estimates

Each evidence link has one role:

- `supporting`: directly supports using the value;
- `contradicting`: materially challenges the value;
- `contextual`: informs the assumption without directly proving it; or
- `superseding`: replaces earlier evidence for this assumption.

Infer a role only when the user's language is unambiguous and disclose the inference. Preserve contradicting evidence; do not omit it to make the assumption look stronger.

An estimate may be usable when the user explicitly labels it and provides manual-statement metadata, citation, confidence rationale, and decision-use rationale. Never turn an unlabeled estimate, assistant guess, or unsupported conversion into evidence.

## Assumption preview

```text
Next command: strata_save_assumption
Case head: <exact current revision>
Subject: <create, or assumption ID + exact current subject revision>
Change reason: <exact text>
Field / stable key / scope / owner: <exact values>
Value (unit or currency included) / period: <complete typed representation>
Confidence / confidence rationale: <exact values>
Decision-use rationale: <exact text>
Evidence links, in order: <every evidence item ID + role>
Sensitivity driver: <true or false>
Effect: creates one successor case revision containing the complete assumption.
```

Render the owner as “authenticated Uprali user (assigned by the server).” When a revision changes only `isSensitivityDriver`, render the owner as “current owner (kept by the server)” instead. Do not put `ownerUserId` in the executable preview JSON or tool call.

A successful receipt supplies the stable assumption ID, exact assumption revision, and successor case head. Use those exact IDs in later reads and scenarios.

## Assumption input shapes

Assumption fields are never top-level tool arguments. The block is a non-executable shape template; never send its angle-bracket placeholder text. The create preview must use the exact `assumption` wrapper below and omit `idempotencyKey` until confirmation:

```json
{
  "investmentCaseId": "<investmentCaseId>",
  "decisionCycleId": "<decisionCycleId>",
  "expectedCaseRevisionId": "<current caseRevisionId>",
  "changeReason": "<change reason>",
  "assumption": {
    "fieldKey": "<configured field key for a field-backed Assumption>",
    "assumptionKey": "<stable key>",
    "scope": { "kind": "shared" },
    "value": {
      "kind": "money",
      "amount": "<decimal in major unit>",
      "currencyCode": "<supported code>"
    },
    "applicablePeriod": { "start": "<YYYY-MM-DD>", "end": "<YYYY-MM-DD>" },
    "confidenceLevel": "<low, medium, or high>",
    "confidenceRationale": "<rationale>",
    "rationale": "<decision-use rationale>",
    "evidence": [
      { "evidenceItemId": "<evidence item ID>", "role": "supporting" }
    ],
    "isSensitivityDriver": true
  }
}
```

Use the selected typed-value shape in place of the money example. For a Model-native Assumption, omit `fieldKey` and use the complete scalar or series contract-bearing value for its exact Model Item. For option scope, replace `scope` with `{"kind":"option","optionId":"<visible alternative ID>"}`. A revision uses the same complete `assumption` object and adds these two top-level fields together:

```json
{
  "caseAssumptionId": "<stable assumption ID>",
  "expectedAssumptionRevisionId": "<current assumption revision ID>"
}
```

Those two revision fields extend the create shape; they do not replace or enter the `assumption` object.

## Assumption batch preview

Preview one confirmed set with the shared head once and one block per entry:

```text
Next command: strata_save_assumptions
Case head: <exact current revision>
Change reason: <exact text>
Entry 1 of <n>:
  Subject: <create, or assumption ID + exact current subject revision>
  Stable key / scope / owner: <exact values>
  Value (unit or currency included) / period: <complete typed representation>
  Confidence / confidence rationale: <exact values>
  Decision-use rationale: <exact text>
  Evidence links, in order: <every evidence item ID + role>
  Sensitivity driver: <true or false>
Entry 2 of <n>: <the same block>
Effect: creates one successor case revision or none.
```

Render every entry block completely: the preview names every entry the call will save. Render each block's owner by the single-save owner rule, applied to that entry alone.

When every entry cites already-registered evidence, the whole batch is one write: preview every entry together and confirm once. For example, 11 assumptions citing one registered Finance estimate take one preview of all 11 and one confirmation. When entries cite unregistered evidence, register each new evidence item first with its own preview and confirmation, then preview the batch and confirm it once: one confirmation per new evidence item plus one for the assumption batch. For example, one new evidence item takes two confirmations in total. The batch call commits all accepted entries together and creates exactly one successor case revision. Give an exact confirmation count only once the reads show which cited items are already registered. If the product gains a combined register-and-save, rewrite this two-confirmation example to match it.

## Assumption batch input shape

The batch preview uses the shared case head once plus `entries`, an array of 1..25 items. Each entry holds the complete `assumption` wrapper from the create shape above; an update entry adds `caseAssumptionId` with `expectedAssumptionRevisionId` together, exactly as a single-save revision does. The block is a non-executable shape template; never send its angle-bracket placeholder text. The preview omits `idempotencyKey`; add that one field only after confirmation:

```json
{
  "investmentCaseId": "<investmentCaseId>",
  "decisionCycleId": "<decisionCycleId>",
  "expectedCaseRevisionId": "<current caseRevisionId>",
  "changeReason": "<change reason>",
  "entries": [
    {
      "assumption": {
        "fieldKey": "<configured field key for a field-backed Assumption>",
        "assumptionKey": "<stable key>",
        "scope": { "kind": "shared" },
        "value": {
          "kind": "money",
          "amount": "<decimal in major unit>",
          "currencyCode": "<supported code>"
        },
        "applicablePeriod": { "start": "<YYYY-MM-DD>", "end": "<YYYY-MM-DD>" },
        "confidenceLevel": "<low, medium, or high>",
        "confidenceRationale": "<rationale>",
        "rationale": "<decision-use rationale>",
        "evidence": [
          { "evidenceItemId": "<evidence item ID>", "role": "supporting" }
        ],
        "isSensitivityDriver": true
      }
    }
  ]
}
```

An update entry adds these two fields beside `assumption`, together:

```json
{
  "caseAssumptionId": "<stable assumption ID>",
  "expectedAssumptionRevisionId": "<current assumption revision ID>"
}
```

Those two revision fields extend the entry; they do not replace or enter the `assumption` object.

## Batch pre-confirmation rejections

Reject before confirmation with entry-level feedback:

- An empty set means no call: when no entry remains, make no `strata_save_assumptions` call and create no revision.
- A set above 25 states the limit: refuse the set, name the 25-entry limit, and never auto-split it into smaller batches.
- A set naming one assumption twice names the duplicate: refuse the set and name the duplicated assumption and its positions.
- Entries referencing unregistered evidence register that evidence first: confirm and call each `strata_register_evidence` write separately, then preview the batch.
