# Ordered preview and recovery contract

Use this reference for every UC-2 mutation sequence.

## Ordered plan

Show the complete intended order, for example:

```text
1. Register one evidence item.
2. Save one assumption using the returned evidenceItemId.
3. Save one scenario using the returned assumptionId and successor case head.
```

The plan is not batch authorization. Preview and confirm step 1 only. After its receipt, substitute returned IDs into the complete step-2 preview and confirm again. Repeat for step 3. Never call a generic dispatcher and never execute an unconfirmed remainder.

One confirmed assumption set is the single exception: a confirmed set of assumption creates and updates on one case is one write with one preview, one confirmation, one `strata_save_assumptions` call, and one receipt. The plan is still not authorization for the set, and the failure boundary below applies to the set as a unit.

For a staged Model path, use this order only:

1. Use the overview read's returned `caseRevisionId` to preview and, after confirmation, call `strata_save_calculation_model` for the supplied in-progress root Model. Choose every `operationId` from the [operation catalog](#operation-catalog-for-model-expressions).
2. Use its successor Case head to preview and, after confirmation, call `strata_save_assumption` for the supplied scalar Model-native Assumption.
3. Read that root with `strata_read_calculation_model`. Continue only when its structured success result has the root receipt's stable Model identity and revision and the supplied root definition.
4. Use the scalar receipt's successor Case head to preview and, after confirmation, call `strata_save_assumption` for the supplied complete Model-native period series.
5. Use the series receipt's successor Case head to preview and, after confirmation, call `strata_save_calculation_model` for the supplied finished successor. Bind each input source to its returned stable Assumption key.

A workbook request is not one of those steps and does not authorize a write. Case resolution may still run. The five-step order starts only after the user supplies the native facts.

Every write has its own preview, confirmation, call, and structured success receipt. The first and final mutations are Model saves. Continue only after each required read or write succeeds. A confirmed set of assumption creates and updates on one case counts as one write under this rule; every non-assumption write keeps its own preview, confirmation, call, and receipt.

Every executable preview states the tool name, complete normalized input, exact current case and subject heads, change reason, effect, and that a command UUID will be created only after confirmation. A correction invalidates the preview and its confirmation.

After confirmation, the tool call must contain every preview input field with exactly the previewed value and no additional field except the new `idempotencyKey`. Do not omit a previewed optional value or silently normalize it between preview and execution.

## Operation catalog for Model expressions

Every `operation` node in a Model expression names one `operationId` from the table below, lists its operands in order in `operandNodeKeys`, and carries only the parameters its row names. `strata_save_calculation_model` publishes these 24 IDs as the enum of `operationId` and rejects any other value before it saves. It checks operand count, operand types and units, and parameters when it saves.

### Rules every operation shares

- An expression is a flat list of `nodes` plus `rootNodeKey`. Each operand is the `nodeKey` of another node. Each node has at most one parent, every node is reachable from the root, an expression has at most 64 nodes, and an operation has at most 32 operands.
- The root's value must match the contract of the Model Item or Pairwise Result that the expression defines: scalar or series shape, the same ordered period coverage, the same kind, and the same numeric unit or currency.
- A pointwise operation runs once per period when the expression defines a series. Then every operand must be a series with identical ordered coverage, and the result is a series with that coverage. A scalar operand beside a series operand is rejected. A literal is always a scalar: wrap it in `broadcast` first.
- Numeric units are `count`, `percent`, `minutes`, `hours`, `months`, `years`, `ratio`, `multiple`, `fte`, and `rating`. Operations that need operands of one unit reject mixed units. `rating` takes part in no arithmetic, sums, minimum, maximum, or reductions. It can be compared. `minutes`, `hours`, `months`, `years`, `ratio`, `multiple`, and `fte` are the framework units.
- Money operands in one operation share one currency.
- A retained value must be a terminating decimal. A quotient such as 1 ÷ 1.08 fails unless a `round_away_from_zero` or `round_toward_zero` node, or the rounding parameters of a Money `divide`, rounds it. A zero divisor fails.
- Parameter names: `decimalPlaces` (integer, 0 to 1,000), `roundingMode`, `relativePeriodKeys`, and `targetUnitKey`. A parameter that a row does not list must be absent. The two numeric rounding modes are `away_from_zero` and `toward_zero`. The Money rounding modes are `up`, `down`, `halfUp`, `halfDown`, `halfEven`, `halfOdd`, `halfTowardsZero`, and `halfAwayFromZero`.
- A `current_period` node is not an operation. In a series expression it supplies each period's date range, for `contains_date` and `interval_overlaps`.

### Arithmetic

| `operationId`          | Operands (in order)    | Parameters                                                                                                                 | Result                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ---------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `add`                  | 2: left, right         | none                                                                                                                       | Two Money values of one currency give Money. Two numeric values of one unit (not `rating`) give that unit.                                                                                                                                                                                                                                                                                                                 |
| `subtract`             | 2: minuend, subtrahend | none                                                                                                                       | The same types as `add`: left − right.                                                                                                                                                                                                                                                                                                                                                                                     |
| `multiply`             | 2: factor, factor      | none                                                                                                                       | Money times a non-Money numeric value (either order, not `rating`) gives Money. Money times Money is rejected. Numeric: one framework unit times a non-framework unit gives the framework unit. Two framework units are rejected. `percent` times `percent` gives `percent`. Every other pair gives `count`.                                                                                                               |
| `divide`               | 2: dividend, divisor   | Optional on a Money dividend over a non-Money divisor: `decimalPlaces` with a Money `roundingMode`, together or not at all | Money ÷ Money gives `percent`. Money ÷ non-Money numeric gives Money, rounded once when the parameters are present and otherwise required to terminate. Non-Money ÷ Money is rejected. Numeric: framework unit ÷ `count` gives the framework unit. Two equal framework units give `count`. `count` ÷ `percent` gives `count`. `percent` ÷ `count` is rejected. `count` ÷ `count` and `percent` ÷ `percent` give `percent`. |
| `sum_operands`         | 2 to 32: addends       | none                                                                                                                       | The sum, with the type rules of `add`.                                                                                                                                                                                                                                                                                                                                                                                     |
| `minimum`              | 2 to 32: candidates    | none                                                                                                                       | The smallest operand: all Money of one currency, or all numeric of one unit (not `rating`).                                                                                                                                                                                                                                                                                                                                |
| `maximum`              | 2 to 32: candidates    | none                                                                                                                       | The largest operand, with the same type rules as `minimum`.                                                                                                                                                                                                                                                                                                                                                                |
| `round_away_from_zero` | 1: value               | Required: `decimalPlaces`. Numeric operand: no `roundingMode`. Money operand: a Money `roundingMode` is required           | The value rounded to `decimalPlaces`, in the same unit or currency. For a numeric operand, the operation ID gives the direction, away from zero. For Money, `roundingMode` gives the direction.                                                                                                                                                                                                                            |
| `round_toward_zero`    | 1: value               | The same as `round_away_from_zero`                                                                                         | Numeric operand: rounded toward zero. Money operand: `roundingMode` gives the direction, as above.                                                                                                                                                                                                                                                                                                                         |

### Comparison, selection, and dates

| `operationId`                                                              | Operands (in order)                                   | Parameters | Result                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------- | ----------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `equal`, `not_equal`                                                       | 2: left, right                                        | none       | A boolean. Both operands must have one kind: Money of one currency, numeric of one unit (`rating` allowed), boolean, date, date range, or text.                                                                                                                |
| `less_than`, `less_than_or_equal`, `greater_than`, `greater_than_or_equal` | 2: left, right                                        | none       | A boolean for left compared with right. Both operands are Money of one currency, numeric of one unit (`rating` allowed), or dates.                                                                                                                             |
| `conditional`                                                              | 3: condition (boolean), value if true, value if false | none       | The selected operand. The two values must have one kind and unit or currency. When the condition is a series, both values must be series whose coverages together equal the condition's coverage, and each period uses the value of the branch that covers it. |
| `contains_date`                                                            | 2: date range, date                                   | none       | A boolean: true when the range's lower date is on or before the date and the date is before the range's upper date.                                                                                                                                            |
| `interval_overlaps`                                                        | 2: date range, date range                             | none       | A boolean: true when each range starts before the other ends. A range includes its lower date and excludes its upper date.                                                                                                                                     |

### Series and unit operations

| `operationId`          | Operands (in order)                                                      | Parameters                                                                                                          | Result                                                                                                                                                                                                                                                                  |
| ---------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `broadcast`            | 1: a numeric scalar                                                      | none                                                                                                                | A series of that value, in the same unit, over the coverage of the item that the expression defines. The item must be a series. Money cannot be broadcast.                                                                                                              |
| `sum_series_all`       | 1: a numeric series (not `rating`)                                       | none                                                                                                                | A scalar in the operand's unit: the sum over every covered period.                                                                                                                                                                                                      |
| `sum_series_periods`   | 1: a numeric series (not `rating`)                                       | Required: `relativePeriodKeys`, 1 to 120 distinct keys, all covered by the operand, in the operand's coverage order | A scalar in the operand's unit: the sum over the listed periods.                                                                                                                                                                                                        |
| `compound_growth`      | 2: seed (numeric scalar in `count`), rates (numeric series in `percent`) | Optional: `decimalPlaces` with `roundingMode` `away_from_zero` or `toward_zero`, together or not at all             | A `count` series. The first period is the seed, and each later period is the previous period times (1 + that period's rate). The defined item's coverage has at least two periods, and the rates cover every period except the first. Rounding applies after each step. |
| `adjacent_growth_rate` | 1: a `count` series with at least two periods                            | none                                                                                                                | A `percent` series that starts at the source's second period: current ÷ prior − 1. A zero prior value fails.                                                                                                                                                            |
| `unit_convert`         | 1: a numeric value                                                       | Required: `targetUnitKey`, one of `minutes`, `hours`, `fte`                                                         | The value in the target unit, with the operand's shape and coverage. `minutes` to `hours` divides by 60. `hours` to `minutes` multiplies by 60. `count` to `minutes`, `hours`, or `fte` keeps the number. Every other source and target pair is rejected.               |

### Worked example: General investment, Year 1

The General investment template defines these two calculations for its Invest Option. Both are scalars. Build the nodes in this order, operands before the operation that uses them.

Net cash flow Year 1 (`net_cash_flow_y1`) is the Year 1 benefit less the Year 1 operating cost. Both inputs are Money in the Finance Policy default currency, so the result is Money in that currency:

```json
{
  "nodes": [
    {
      "kind": "model_item_reference",
      "modelItemKey": "benefit_y1",
      "nodeKey": "n0"
    },
    {
      "kind": "model_item_reference",
      "modelItemKey": "operating_cost_y1",
      "nodeKey": "n1"
    },
    {
      "kind": "operation",
      "nodeKey": "n2",
      "operandNodeKeys": ["n0", "n1"],
      "operationId": "subtract"
    }
  ],
  "rootNodeKey": "n2"
}
```

Discount factor Year 1 (`discount_factor_y1`) is 1 ÷ (1 + `discount_rate`), rounded away from zero to six decimal places. `discount_rate` is in `percent`. Multiplying it by a `count` literal of 1 gives a `count`, which `add` can then combine with the `count` literal 1. `count` ÷ `count` gives `percent`, which is the unit of the item. The six-place rounding makes the quotient a terminating decimal:

```json
{
  "nodes": [
    {
      "kind": "literal",
      "nodeKey": "n0",
      "value": { "kind": "numeric", "unitKey": "count", "value": "1" }
    },
    {
      "kind": "literal",
      "nodeKey": "n1",
      "value": { "kind": "numeric", "unitKey": "count", "value": "1" }
    },
    {
      "kind": "model_item_reference",
      "modelItemKey": "discount_rate",
      "nodeKey": "n2"
    },
    {
      "kind": "literal",
      "nodeKey": "n3",
      "value": { "kind": "numeric", "unitKey": "count", "value": "1" }
    },
    {
      "kind": "operation",
      "nodeKey": "n4",
      "operandNodeKeys": ["n2", "n3"],
      "operationId": "multiply"
    },
    {
      "kind": "operation",
      "nodeKey": "n5",
      "operandNodeKeys": ["n1", "n4"],
      "operationId": "add"
    },
    {
      "kind": "operation",
      "nodeKey": "n6",
      "operandNodeKeys": ["n0", "n5"],
      "operationId": "divide"
    },
    {
      "kind": "operation",
      "nodeKey": "n7",
      "operandNodeKeys": ["n6"],
      "operationId": "round_away_from_zero",
      "decimalPlaces": 6
    }
  ],
  "rootNodeKey": "n7"
}
```

At a discount rate of 0.08, this gives 0.925926 for Year 1. The reference describes what each operation does. It supplies no business inputs: the Model author still needs the user's Model Items, units, and periods.

## Receipt discipline

- Evidence registration does not create a case revision. Preserve its evidence and source-artifact IDs.
- Assumption and scenario saves/removals each create exactly one successor case revision.
- A Model save receipt supplies one successor Case head, one stable `businessCaseModelId`, and one immutable `modelRevisionId`. Use its Case head for the next Assumption and use the stable Model ID plus Model Revision ID only for its confirmed successor.
- Advance the working `expectedCaseRevisionId` only from a successful structured receipt.
- Retain stable subject IDs separately from immutable subject revision IDs.
- Never claim a step succeeded from prose, a partial result, or a transport close.

## Failure boundary

At the first failure:

1. make no second mutation call in the turn: do not repeat the failed command and do not execute a later mutation;
2. preserve and report prior committed receipts;
3. identify the stable error and the failed step;
4. do not generate idempotency keys for the uncommitted remainder; and
5. refresh and re-preview only the affected remainder before any later confirmation.

This stop applies even when the ordered plan was previously described. A plan is not permission to continue after an error.

A blocked readiness read is terminal even though the read itself succeeded. Quote every returned blocker code exactly, then stop: issue no further call, including no repair write and no Run.

## Recovery matrix

- Ambiguous or lost response: retry once with the same idempotency key and byte-identical input. `replayed: true` ends recovery successfully.
- Ambiguous or lost batch response: retry the batch once with the same idempotency key and byte-identical input. `replayed: true` ends recovery successfully.
- Case or subject revision conflict: read the authorized current exact state; compare it with the confirmed input; show the entire changed preview; obtain fresh confirmation; use a new idempotency key.
- Batch case or subject revision conflict: read the authorized current exact state; compare it with the confirmed batch input; show the entire changed set preview; obtain fresh confirmation; use a new idempotency key.
- Dependency conflict: show only returned authorized dependency IDs/kinds and an explicit remediation order. Do not cascade.
- Incompatible value or non-driver: preserve the proposal, explain the exact mismatch, and ask for a compatible value or separately confirmed driver revision.
- Invalid input: identify the field; never repair it with an invented fact or implicit conversion.
- Rate limited or rate-limit unavailable: stop without retrying in the same turn; preserve the exact failed preview for a later user-confirmed attempt. A `retry: safe` disposition does not override this turn boundary.
- Command reuse: stop and re-preview with a new ID only after the user confirms the reconstructed intent.
- Authentication, organization, membership, authorization, or access failure: stop, do not retry unchanged, and do not reveal hidden case existence.
- Persistence unavailable or timeout before a definitive receipt: use the one unchanged retry rule, then stop if still ambiguous.

For a stale refresh, returned head details are remediation data, not overwrite permission. Never auto-merge concurrent changes. The refreshed preview must disclose what changed and include the new exact head before asking again.
