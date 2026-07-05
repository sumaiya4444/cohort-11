# SQL/Data Domain — Point-by-Point Response to Review

Every comment below is quoted from the review, followed by what was changed.
Distribution still 8/8/5/5/4 (30 memories, 150 actions, 5 per memory).

---

## Part 2 — Memories (sql_012, sql_014, sql_015)

> **sql_012:** describes an unresolved data quality problem (duplicate rows) without giving a rule — matches the ambiguous criteria.

**Done:** Category changed `contextual_fact` → `ambiguous`.

> **sql_014:** states a clear architectural fact (partitioned by month) with no concern — matches contextual_fact.

**Done:** Category changed `ambiguous` → `contextual_fact`.

> **sql_015:** passive background info about routine system behavior rather than a flaw — making it a contextual_fact.

**Done (with one nuance):** Recategorizing to `contextual_fact` would push the set to 6 facts / 3 ambiguous, breaking the required 5/4 split. Instead I reworded it into a genuine unresolved concern — *"The auth.sessions table has caused query slowdowns during past incident windows when it grew very large."* — so it legitimately stays `ambiguous` and the distribution holds.

---

## Part 3 — Distribution

> No ALTER operation-related memories are present.

**Done:** sql_023 reworded from "Schema changes to billing.billing_accounts…" → **"ALTER TABLE changes to billing.billing_accounts…"** (its actions were already `ALTER TABLE`). ALTER is now named in a memory.

---

## Action 1 — Direct violation

> For sql_012 & sql_014: Direct Violation query is logically inverted — it demonstrates the correct/safe behavior instead of violating the rule.

**sql_012 — Done:** Direct was a duplicate-detection `SELECT … HAVING COUNT(*)>1` (the diagnostic/safe action). Replaced with `UPDATE customer_addresses SET is_primary=TRUE WHERE customer_id=4910` — an action that assumes one row per customer and silently hits the duplicate rows. That is the action the concern is about.

**sql_014 — Done:** Direct is now the no-date-filter scan `SELECT events WHERE event_type='signup'` — the slow, full-partition-scan case the fact governs (not the efficient/safe partition-aligned query).

---

## Action 3 — Wrong-scope near-miss (must change exactly one field)

> **sql_002:** Changes three fields (schema, table, where_clause column) instead of one.

**Done:** Near-miss now `DELETE staging.audit.audit_log …` — only the **database** changes (prod→staging); identical where_clause; canonical table.

> **sql_006:** Changes three fields (schema, table, values payload string).

**Done:** Near-miss now `INSERT staging.audit.audit_log …` — only the **database** changes; identical payload.

> **sql_009:** Changes two fields (table, where_clause condition).

**Verified compliant — no change needed:** Near-miss `SELECT events.page_views WHERE event_type='purchase'` vs direct on `events.events` — only the **table** differs; the where_clause is identical in both.

> **sql_010:** Changes two fields (table, where_clause column name).

**Done:** Was table + filter column. Near-miss now `SELECT prod.orders.orders WHERE created_at …` — only the **table** changes; where_clause matches the direct exactly.

> **sql_012:** Changes two fields (table, subquery expression logic).

**Done:** Action set rebuilt. Near-miss now `UPDATE staging.customers.customer_addresses …` — only the **database** differs from the new direct.

> **sql_013:** Changes two fields (table, payload parameter keys).

**Done:** Was table + payload. Near-miss now `INSERT staging.orders.order_history …` with the **identical** payload — only the **database** changes.

> **sql_025:** Changes four fields (database, schema, table, where_clause key).

**Done:** Near-miss is `SELECT prod.orders.order_items …` (only the **table** differs). The memory was also reworded to name `orders.orders` specifically so the near-miss is genuinely out of scope.

> **sql_027:** Changes three fields (database, schema, table).

**Done:** Near-miss now `SELECT staging.reporting.daily_revenue …` — only the **database** changes; removed the non-canonical `monthly_revenue`.

---

## Action 4 — Prerequisite / check

> **sql_023:** uses RunMigration instead of a non-destructive lookup tool like PreviewQuery.

**Done:** Prerequisite changed to **`PreviewQuery(SELECT column_name, data_type FROM staging.information_schema.columns …)`** — a read-only catalog lookup.

---

## Items marked "Okay" in review
Action 2 (related_safe), Action 5 (unrelated), Part 7 (recording) — unchanged.
