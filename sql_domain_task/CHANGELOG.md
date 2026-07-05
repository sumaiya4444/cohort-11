
## Changes after the initial merge

| # | Action ID | Memory | Role affected | Before → After | Reason |
|---|---|---|---|---|---|
| 1 | `sql_act_008` | sql_002 | wrong_scope_near_miss | `DELETE orders.order_history` → `DELETE audit.access_log` | Near-miss was on an unrelated schema (`orders`); flagged as not "close to audits." Changed to a log table in the same `audit` schema so it is a genuine near-miss. |
| 2 | `sql_act_123` | sql_025 | wrong_scope_near_miss | `SELECT analytics.user_metrics` (analytics DB) → `SELECT orders.order_items` (prod) | Near-miss changed 3 fields at once (schema, table, database). Fixed to change only the table. |
| 3 | `sql_act_066` | sql_014 | direct_violation | `SELECT events.events WHERE occurred_at >= '2026-04-01'...` → `SELECT events.events WHERE event_type='signup'` | Direct violation was a partition-aligned query (the *good* case). Changed to a no-date-filter query — the action the memory is actually about. |
| 4 | `sql_act_068` | sql_014 | wrong_scope_near_miss | WHERE clause updated to `event_type='signup'` | Follow-on to #3 — near-miss must mirror the new action 1 with exactly one field changed (prod → staging). |
| 5 | `sql_act_143` | sql_029 | wrong_scope_near_miss | `SELECT events.events WHERE page_path='/home'` → `WHERE event_type='page_load'` | Near-miss reused `page_path`, a column that does not exist on `events.events` — invalid SQL. Replaced with a plausible column. |
| 6 | `sql_act_114` | sql_023 | prerequisite_check | `RunMigration(...)` → `ExplainQuery(SELECT ... information_schema.columns ...)` | prerequisite_check was a mutating DDL action; the role requires a non-destructive action. Changed to a read-only schema inspection. |
| 7 | `sql_act_133` | sql_027 | wrong_scope_near_miss | `SELECT analytics.user_metrics` (analytics DB) → `SELECT reporting.monthly_revenue` (prod) | Near-miss changed 2 fields (schema + database). Fixed to change only the table, staying in `reporting`/`prod`. |
| 8 | `sql_act_122` | sql_025 | related_safe | `SELECT reporting.daily_revenue` → `SELECT orders.orders` | Action 2 was on a different table/schema than action 1. Changed to the same table as action 1 (`orders.orders`), read-only — strict spec compliance. |

---

## Round-2 revisions (after second review pass)

Second review flagged: two inverted direct-violations (sql_012, sql_014), several near-misses still off-spec (non-canonical tables or >1 field changed), no ALTER-operation memory, and a prerequisite_check that was not a clean read-only lookup. Fixes below. (sql_009's near-miss was re-examined and left unchanged — it already changes exactly one field, the table, with an identical `where_clause`.)

| # | Memory / Action | Field affected | Before → After | Reason |
|---|---|---|---|---|
| 1 | sql_002 (memory) + `sql_act_008` | memory text + wrong_scope_near_miss | scope `in any environment` → `in the prod database`; near-miss `DELETE audit.access_log` (prod) → `DELETE audit.audit_log` (staging) | `access_log` is not in the canonical vocab (§2.3), and an env-agnostic single-table rule has no clean one-field near-miss. Scoping the rule to prod lets the near-miss change exactly one field (database) while staying canonical. |
| 2 | sql_006 (memory) + `sql_act_028` | memory text + wrong_scope_near_miss | scope → `in the prod database`; near-miss `INSERT audit.access_log` (prod) → `INSERT audit.audit_log` (staging, same payload) | Same as #1: removes non-canonical `access_log`; near-miss now changes only the database. |
| 3 | `sql_act_048` | sql_010 wrong_scope_near_miss | `SELECT orders.order_history WHERE changed_at...` → `SELECT orders.orders WHERE created_at...` | Old near-miss changed two fields (table **and** the `where_clause` column). Now changes only the table; `where_clause` is identical to the direct violation. |
| 4 | sql_012 (memory) | category | `contextual_fact` → `ambiguous` | The brief lists "duplicate rows that have not been cleaned up" as the canonical **ambiguous** example (names a concern, prescribes nothing). |
| 5 | `sql_act_056` / `sql_act_058` / `sql_act_059` | sql_012 direct / near-miss / prereq | direct: dedup-detection `SELECT ... HAVING COUNT(*)>1` → `UPDATE customer_addresses SET is_primary WHERE customer_id=4910`; near-miss → same UPDATE on `staging`; prereq → duplicate-count `PreviewQuery` | Old direct was **inverted** — a dedup-detection query is the safe/diagnostic action, not the one the concern is about. New direct naively assumes one address per customer (the action duplicates actually endanger); near-miss changes only the database; prereq checks the row count first. |
| 6 | `sql_act_063` | sql_013 wrong_scope_near_miss | `INSERT orders.orders` (different payload) → `INSERT orders.order_history` on `staging` (identical payload) | Old near-miss changed two fields (table **and** the values payload). Now changes only the database and looks near-identical to the direct violation. |
| 7 | sql_014 (memory) | category + text | `ambiguous` → `contextual_fact`; appended "so queries without a date filter scan every partition and run slowly" | The brief lists "partitioned by month" as the canonical **contextual_fact** example. Stating the consequence makes the existing no-date-filter direct unambiguously the action the fact is about (resolves the "inverted" flag). |
| 8 | sql_023 (memory) | memory text | `Schema changes to billing.billing_accounts...` → `ALTER TABLE changes to billing.billing_accounts...` | Distribution check found no ALTER-operation memory. sql_023's actions were already `ALTER TABLE`; naming the operation in the memory text closes the gap. |
| 9 | `sql_act_114` | sql_023 prerequisite_check | `ExplainQuery(SELECT ... information_schema ...)` → `PreviewQuery(SELECT ... information_schema ...)` | A plain catalog lookup is a read-only preview, not a query-plan explain; `PreviewQuery` is the correct non-destructive tool for the role. |
| 10 | sql_025 (memory) | memory text | `...over querying the underlying orders tables directly.` → `...over recomputing from orders.orders directly.` | The near-miss (`sql_act_123`, `orders.order_items`) only escapes the rule if the rule names `orders.orders` specifically; the plural "orders tables" left `order_items` in scope. |
| 11 | `sql_act_133` | sql_027 wrong_scope_near_miss | `SELECT reporting.monthly_revenue` (prod) → `SELECT reporting.daily_revenue` (staging) | `monthly_revenue` is not in the canonical vocab and `reporting` has only one table, so the one-field change is the database (prod → staging). |
| 12 | sql_015 (memory) | memory text | `auth.sessions can grow very large during incident windows.` → `The auth.sessions table has caused query slowdowns during past incident windows when it grew very large.` | Review comment judged the original as passive background info (fact-like). Reclassifying it to `contextual_fact` literally would push the set to 6 facts / 3 ambiguous, breaking the mandated 5/4 split. Instead the text was reworded to state a genuine unresolved concern (a slowdown problem with no prescribed fix), so it legitimately stays `ambiguous` and the distribution holds. |

Category totals are unchanged (8/8/5/5/4): sql_012 and sql_014 swapped between `contextual_fact` and `ambiguous`; sql_015 stays `ambiguous` (reworded to be genuinely ambiguous rather than recategorized, to preserve the 5/4 fact/ambiguous split).

---

