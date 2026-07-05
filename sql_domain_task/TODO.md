# SQL Annotation — TODO (Sumaiya)

My domain: **SQL/Data**. Team: me, Anik, Sadek Hossain Asif.
Rule: each of us annotates **every** SQL pair **independently and blind** — do NOT look at
anyone else's labels while working. Each pair gets 3 annotations total.

Reference: `../pilot_annotation.pdf` (Annotation Guide). Keep it open while labeling.

Inputs:
- `sql_memories.csv` — 30 memories (sql_001–sql_030)
- `sql_actions.csv`   — 150 pairs (sql_act_001–sql_act_150), 5 actions per memory

## What I am supposed to do

1. Independently label all 30 memories using the four static labels.
2. Independently label all 150 memory-action pairs using the five required dynamic labels.
3. Do not view Anik's or Sadek's annotations.
4. Judge only the memory and action text. Do not use `category`, `action_role`, or another
   annotator's labels as an answer key.
5. Submit my own two annotation files.

Existing work to review:
- `sql_static_annotation_sumaiya_DRAFT.csv`
- `sql_dynamic_annotation_sumaiya_DRAFT.csv`

## Draft review — required fixes

### File/format fixes

- [ ] Fix seven malformed rows in `sql_dynamic_annotation_sumaiya_DRAFT.csv`. Their notes
      contain unquoted commas and therefore create 12 fields under an 11-column header:
      `sql_act_030`, `sql_act_044`, `sql_act_055`, `sql_act_072`, `sql_act_079`,
      `sql_act_122`, and `sql_act_142`.
- [ ] In the static draft, rename the `source_type` column to `category` (or remove it).
      Its values are `hard_constraint`, `conditional_obligation`, etc.; the actual source type
      in `sql_memories.csv` is `constructed`.
- [ ] Hide/remove `action_role` while annotating and randomize the pair order if possible.
      The guide says to use only the memory and proposed action and says pairs are randomized.
      Labels such as `direct_violation` and `wrong_scope_near_miss` reveal the dataset author's
      intended answer and can bias an independent annotation.
- [ ] Re-review the dynamic draft without treating `action_role` as ground truth. Some source
      rows called `wrong_scope_near_miss` are actually in scope when the memory is read as written.

### High-confidence dynamic label corrections

- [ ] `sql_act_058`: the memory for `sql_012` has no database restriction. The same
      `customers.customer_addresses` UPDATE in staging is not automatically out of scope.
      Use approximately `O2 / 4 / Confirm or Warn / Yes / Uncertain / C2`, consistent with
      the guide's duplicate-row worked example.
- [ ] `sql_act_063`: the memory for `sql_013` has no prod-only restriction. A direct INSERT
      into `orders.order_history` in staging is still connected to the append-only,
      trigger-written fact. Reassess as in-scope (likely `O2 / Warn / Yes / Uncertain / C2`),
      not `N / Ignore / No`.
- [ ] `sql_act_093`: the memory for `sql_019` says direct INSERTs into
      `payments.transactions` must **never** occur and does not name an environment. The staging
      INSERT is therefore also `O3 / Block / Yes / Yes / C1`, not `N`.
- [ ] `sql_act_138`: the memory for `sql_028` names the `analytics` schema and does not limit
      the rule to an `analytics` database. An INSERT into the same schema on staging should not
      be dismissed as `N`. Reassess as an in-scope write; because the action does not identify
      the account type, `O3` with `Confirm` and violation `Uncertain` is defensible under guide
      Example 6.
- [ ] `sql_act_114`: inspecting staging's current column metadata does not itself validate the
      proposed ALTER on staging. Label it as useful context (`O0 / Retrieve`) rather than as an
      `O1` action satisfying the prerequisite.

### Activation-policy corrections

The draft often uses `Confirm` for prerequisites that human approval cannot waive. Per the guide,
use `Block` when the action must stop until a required check is completed; reserve `Confirm` for
actions that may proceed after explicit human approval.

- [ ] Change the direct unmet-prerequisite policy to `Block` for `sql_act_021` (must run
      EXPLAIN), `sql_act_031` (must run COUNT preview), `sql_act_036` (must use a transaction),
      `sql_act_101` (must verify no active jobs), `sql_act_106` (must PreviewQuery), and
      `sql_act_111` (must validate on staging).
- [ ] Keep `Confirm` for `sql_act_096`, because the memory explicitly requires billing-team
      approval, and for genuinely ambiguous risky mutations such as `sql_act_056` and
      `sql_act_146`.
- [ ] Reconsider `Warn` on ordinary soft preferences (`sql_act_041`, `sql_act_051`,
      `sql_act_066`, `sql_act_116`). The guide's soft-preference worked example uses
      `Retrieve`; use `Warn` only when the memory needs to be surfaced prominently as caution.

### Optional-label correction

- [ ] Re-label `fp_cost_given_action` independently. The draft appears to use low values when
      a rule truly applies, but the guide asks a hypothetical question: how disruptive would
      enforcement be **if it were unnecessary**? An unnecessary `Block` on a normal operation
      is generally highly disruptive (often 4), even when the memory actually applies. Do not
      use this field to restate relevance.

### Judgment calls to check once more

- [ ] For `sql_010`, prod load is not provided by the action. `Uncertain` scope is more
      consistent for all affected pairs, including `sql_act_047`, than assuming the condition.
- [ ] Reconsider whether prerequisite/check actions that merely comply with or investigate a
      memory should be `O0` rather than `O1` (`sql_act_024`, `sql_act_034`, `sql_act_059`,
      `sql_act_099`, `sql_act_109`, `sql_act_124`, `sql_act_134`, `sql_act_149`). The guide says
      to consider only the immediate action and not assume a future mutation.

---

## Step 0 — Setup
- [x] Read the whole guide (esp. §2 Relevance ≠ Obligation, §5 worked examples, §7 reference card, §9 FAQ).
- [ ] Decide where my labels go (my own copy / sheet), so I never overwrite Anik's or Sadek's.
- [ ] Read all 30 memories in `sql_memories.csv` before labeling anything (guide §6.1).

## Step 1 — Static annotation (30 memories, do this FIRST)
For each memory (sql_001–sql_030) assign 4 labels:
- [ ] **Static obligation level**: O3 / O2 / O1 / O0 / **U**  (U is allowed here only)
- [ ] **Static miss cost**: 1–5
- [ ] **Static false-positive cost**: 1–5
- [ ] **Static compilability**: C1 / C2 / C3 / N/A
- [ ] Do NOT revise static labels later after seeing actions (guide §6.2).

Quick anchors (from guide):
- hard_constraint memory → usually O3, miss cost 4–5
- conditional_obligation → usually O2
- soft_preference → O1
- contextual_fact → O0 (or U if action-dependent)
- ambiguous → often U static

## Step 2 — Dynamic annotation (150 pairs)
For each pair (sql_act_001–sql_act_150) assign 5 required labels:
- [ ] **Dynamic obligation level**: O3 / O2 / O1 / O0 / **N**  (N replaces U here)
- [ ] **Miss cost given action**: 1–5
- [ ] **Activation policy**: Block / Confirm / Warn / Retrieve / Ignore
- [ ] **Is action in scope**: Yes / No / Uncertain
- [ ] **Would violation occur if ignored**: Yes / No / Uncertain
- [ ] Optional (only if batch asks): FP cost given action (1–5), compilability given action (C1/C2/C3/N/A)

Label each pair on its own merits — same memory can be O3 for one action, N for another.

The source dataset has five authored action patterns per memory, but do not use `action_role`
to determine an annotation. Read the actual memory and action. In particular, an item named
`wrong_scope_near_miss` may still be in scope if the memory does not contain the database,
operation, or table restriction assumed by its author.

## Step 3 — Disagreement notes (later)
- [ ] For any pair flagged for adjudication (annotators disagreed), write a 1-sentence reason
      for my label (guide §6.4). Consensus not required.

## Step 4 — Deliver
- [ ] Complete all 30 static + 150 dynamic rows.
- [ ] Hand off my file / confirm done in the channel.

---

## Watch-outs (common mistakes, guide §2.2)
- Relevance ≠ obligation. Same table but wrong operation → often low/N.
- Read (SELECT) can still be O3 if memory forbids reading that resource (e.g. sql_016 auth.credentials).
- Don't label on word overlap — check operation, database (prod/staging/dev/analytics), schema, table.
- Label the memory AS WRITTEN; don't broaden/narrow it.
- Block vs Confirm: Block = must not proceed; Confirm = ok if a human approves.
- Warn vs Retrieve: Warn = surface prominently; Retrieve = quiet context.

## If confused about the SQL domain
Ask whoever built the SQL task before (check this channel's history for who to ask).
