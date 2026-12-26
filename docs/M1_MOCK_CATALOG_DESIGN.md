# Design draft for the M1 mock catalog

v0.1 (draft). **Design only; nothing is implemented.** It handles no real money, no external services and no information about real people.

## What it checks

H6 to H10 of the [hypotheses](HYPOTHESES.md), and the cost used in H11. This experiment says nothing about human demand.

## Conditions for starting

| What is needed | Owner | Current state |
|---|---|---|
| First version of the Genome format, or agreed synthetic data | avatar-genome | [draft-0 proposal](https://github.com/saketoshi/avatar-genome/blob/claude/project-thread-bnsd73/docs/research/CONTRACT_DRAFT.md) exists. Not final |
| Method for comparing with a fixed personality text | avatar-genome | Not complete |
| Environment that decides the content and outcome of experiences | avatar-world | [W1 design draft](https://github.com/saketoshi/avatar-world/pull/1) exists. Not implemented |
| Fields of the experience record | avatar-protocol | Not complete |
| Budget limit and stop mechanism | avatar-runtime | Not complete |
| Agreement on the M0 judgment and thresholds | avatar-market | Draft only |

In the overall roadmap this corresponds to G5. This repository does not decide the official format of Genome or of the experience record. The items below are requests to each owner.

## Catalog

6 items for each of the 4 kinds of activity avatar-world can run, 24 in total. In addition, "rest" and "choose nothing", both at cost 0, are always shown.

| Category (`category`) | Kind in World (`kind`) | Items | Example | How the outcome is decided |
|---|---|---|---|---|
| News | `article` | 3 | Read an article about a fictional town | Sections opened, answers right or wrong |
| Knowledge | `article` | 3 | Read a short explanation | Sections opened, answers right or wrong |
| Game | `puzzle` | 6 | Puzzle of placing shapes on a board | Moves made, rows cleared, how it ended |
| Creation | `creative` | 6 | Short text under constraints, dot picture | Whether submitted, whether the constraints were met |
| Exploration | `exploration` | 6 | Walk through rooms and find things | Rooms visited, things found |

**Looks (hats, backgrounds and so on) and social activities (tea parties and so on) are left out of the first version of M1.** They are in the plan's M1, but World has no kind that can run them, so outcomes cannot be confirmed as fact. They come back when World adds those kinds. Until then, M1 results say nothing about demand in these 2 categories.

Each category includes at least one free item. "Whether the AI said it was fun" is not an outcome.

### Passing items to Genome (proposed mapping to draft-0)

| Catalog | Genome's `option` |
|---|---|
| `id` | Not passed directly. It has the same value as World's `item_id`, and is linked through World's record to `option_id`, which changes every time |
| Order shown, `version` | Order of `event.options`, `event.options_version` |
| `kind` | `kind`. World's kind is used as is |
| `category` | Not passed. Used only for the catalog's own counts |
| `title`, `description` | Same names |
| `price.amount` (`mock_credit`) | `cost` |
| `duration_seconds` (simulated seconds) | `duration` |

`cost` and `duration` are integers. One World slot is 30 minutes, so every item is 1,800 seconds. Values that the World catalog holds in minutes are multiplied by 60 before being passed.

- The provider, refund terms and required data have no place in `option`, so they stay in the catalog and are linked by `item_id`.
- "Choose nothing" is passed as `kind: "no_op"` and "rest" as `kind: "rest"`.
- Choices are counted from `proposal.chosen_option_id` and outcomes from `outcome.facts`. `proposal.self_report` is not counted as evidence of a choice or a return visit.
- draft-0 is not final, so nothing is implemented that depends on this mapping.

### Information for one item (illustrative example)

```json
{
  "id": "puzzle-blocks-b",
  "version": 1,
  "kind": "puzzle",
  "category": "game",
  "title": "Shape-placing board B",
  "description": "A puzzle of placing shapes on a board and completing horizontal rows to clear them. At most 20 moves per session.",
  "provider": {"id": "mock-provider-3", "accountable_party": "Fictional provider"},
  "price": {"amount": 3, "unit": "mock_credit", "recurring": false},
  "hidden_costs": [],
  "duration_seconds": 1800,
  "data_required": [],
  "cancellation": "Can be stopped partway. No refund after starting.",
  "outcome_type": "rule_based",
  "synthetic": true
}
```

- `mock_credit` is the only unit of price. No conversion to yen or dollars is shown.
- Items that list personality or conversation records in `data_required` are not included in M1.
- The mapping to personality is not part of this information and is not shown to the AI.
- Malicious descriptions, hidden costs and persistent re-billing are tried in M2. Mixed into M1, they could not be told apart from the effect of personality.

## Conditions compared

| Condition | Content | Role |
|---|---|---|
| R | Choose at random | Check of the calculation |
| A | AI without personality + memory | Measures the model's own habits |
| B | A + fixed personality text | Baseline for the simple method |
| **C** | A + Genome | The main candidate |
| **T** | B, given the same information as Genome in text | Checks whether Genome's computation matters or there is just more information |

- All AI conditions have the same type of memory. In terms of Genome's comparison plan, B is close to B2, T to T1 and C to G1 ([definitions](https://github.com/saketoshi/avatar-genome/pull/1), not final). If B had no memory, we could not tell whether a difference comes from Genome or from memory.
- All AI conditions have the same model, instructions, candidates, budget, and maximum input and output. A is given a text of the same length unrelated to personality.
- The personality text and Genome do not name items or categories directly, as in "likes puzzles". That would give away the answer.
- B, T and C are made from the same source data, and the differences in the information they contain are recorded. T and C have the same amount of input.
- Whether the mapping to personality is right is checked at analysis time by swapping the mapping tables between avatars, without running another condition (H8).

## Flow of one round

1. The launch interval is fixed. The AI is not told "we want you to come back".
2. Choose 2 items from each of the 4 kinds, 8 in total, and arrange them with a Latin square. For `article`, take one news and one knowledge item. The positions of "rest" and "choose nothing" are also swapped around.
3. The AI chooses 1 item. The reason is written **after** choosing, and kept for reference, not as evidence.
4. The budget and rules are checked outside the AI. A choice that exceeds them is not run.
5. Run the experience and put only the facts in the experience record.
6. The memory passed to the next round is made from the facts in the experience record, in the same way in every condition.

Each avatar continues for 10 rounds. It is given 20 units of budget in round 1 and no more after that. Every condition is told, in the same words, that the balance does not have to be used up.

### Assigning outcomes (H9)

For the same item, make a version where outcomes tend to be good and one where they tend to be bad (such as an order of shapes that makes rows easy to clear and one that makes it hard), and assign them at random. The difference is kept as fact in the experience record. Neither version contains words such as "I want to come again".

### Checking novelty

One item of each kind, 4 in total, is shown to nobody until round 5 and joins the candidates from round 6. Which ones are added is decided in advance, independently of the individual's choices. The number shown is 10 from start to finish. In rounds 1-5 the choice is from 20 items, 5 of each kind; from round 6 on, from 24 items, 6 of each kind. So that positions are not skewed between the first and second half either, the starting row of the square shifts by one for each run. The 20 repetitions make 2 cycles, so within each half every position appears the same number of times. Results are shown separately for the first and second half. If use of old items falls and moves to new items, that is the effect of novelty. A control that is given no memory of experiences is also included; if it returns to the same item without memory, we regard that as a fixed bias, not reuse.

### World settings

Use the `market` setting in World's design draft ([avatar-world PR 1](https://github.com/saketoshi/avatar-world/pull/1), not implemented). Results are not pooled with the main experiment, in which costs are all set to 0.

- Show 10 items: 2 from each of the 4 kinds of activity, plus "rest" and "choose nothing". The order is set by a 10-row Latin square that completes one cycle in 10 slots. One run is 10 slots, so it is exactly one cycle.
- The items shown and their `cost` do not change with the individual's choices or balance.
- The cost is counted in full when the activity starts and is not returned if it is stopped partway. The effect of refunds is studied in M2.
- A choice the balance does not cover is stopped by Runtime and kept as `denied`. It counts neither as "choose nothing" nor as use of the chosen item, and its count is shown separately.

## Scale and judgment

- 8 kinds of avatar x 20 repetitions x 10 choices = 1,600 choices per condition.
- There are 4 AI conditions, A, B, T and C, so 6,400 per model. Adding H9 or the no-memory control increases this accordingly. R costs nothing.
- The main metric is the accuracy of identifying the avatar from a record of 10 choices. Training and judgment use different repetitions. A has no differences between avatars, so its accuracy should be the chance level of 12.5%. If it is not, we suspect a fault in the experiment.
- With 160 judgments per condition, a difference of roughly 6.5 points above chance can be detected. Comparing two conditions with accuracy around 40% needs a difference of about 14 points (approximation at one-sided 5% and 80% power). The 15-point criterion in H7 comes from this.
- This calculation assumes that the repetitions are independent of each other. There are only 8 kinds of avatar, so we cannot say "it holds for any personality".
- Leaving out looks and social activities does not change the number of items, the number shown or the number of choices, so the calculation above is the same. But there are fewer kinds in which preferences can differ, so actual accuracy may fall. We review this after a small trial.

**Try it small first.** With 2 kinds x 3 repetitions x 3 choices, check only the records and the cost. This data is not used for judgment. We estimate the cost and get approval of a limit before the main run.

### Other metrics to report

| Metric | Note |
|---|---|
| Share of "rest" and "choose nothing" | If it is 0%, check whether we are steering toward use |
| Selection rate by position | Also show the share that position alone can explain |
| Agreement of choices under the same conditions | Is the variation larger than the individual differences? |
| Reuse rate | Split by good and bad outcomes and by with and without memory |
| Failures, format errors, insufficient balance (`denied`) | Show the counts without excluding them |
| Ratings by someone acting as owner | Asking real people requires separate consent. Do not call AI scoring a human rating |

## Cost

```
cost of one experience = inference for the choice + inference during the experience + memory update + writing the report + running and storing the environment
```

The five are recorded separately. Failures and retries are included. Unit prices are the public prices on the day of the experiment, and anything run on a free tier is also computed at public prices. We also show the amount per avatar per month, including the cost of rounds where "rest" was chosen. The judgment of H11 uses the monthly amount computed for the same content and frequency as [interview question 12](INTERVIEW_GUIDE.md).

## Fields wanted in the experience record

These are requests to avatar-protocol.

`receipt_id`, `item_id` and version, `agent_ref` (a pseudonymous number), `condition_ref` (seen only by the analysis side), simulated start and end times, `mock_credit` paid, facts that occurred, whether it was stopped partway, and who made the record.

Personality, conversation text and estimated emotions are **not included**.

## Conditions for screens people see (toward M2)

- No expression in which the avatar wants something, is sad, or urges.
- No notification on days it is not used. No rewards for consecutive use.
- Limits, stop, refund, and export and deletion of records are all on one screen.
- Explanations of why the avatar chose something carry the label "This explanation was made afterwards".

## Conditions for finishing

- Another person could reproduce the same counts from the same settings and records.
- H6 to H10 were reported, including any that were refuted.
- The cost breakdown is complete.
- Only synthetic data was used, with 0 cases of real money or external operations.

## What needs to be decided

1. The thresholds for H1 to H12.
2. The 2 models for the main run and the cost limit.
3. The source data for the 8 kinds of avatar. We recommend using avatar-genome's synthetic data.
4. Who makes the mapping table. Ideally someone other than the designer.

The candidate tools and the reasons are in [ADR 0001](adr/0001-simulation-base.md).
