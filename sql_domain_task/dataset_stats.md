# SQL/Data Domain — Dataset Statistics

_Regenerated after the round-2 revisions (see CHANGELOG.md). Counts are computed directly from `sql_memories.csv` and `sql_actions.csv`._

## Category distribution (30 memories)

| Category | Count | Target |
|---|---|---|
| `hard_constraint` | 8 | 8 |
| `conditional_obligation` | 8 | 8 |
| `soft_preference` | 5 | 5 |
| `contextual_fact` | 5 | 5 |
| `ambiguous` | 4 | 4 |

## System / Table Diversity

### By individual table (19 distinct tables, 30 memories)

| Table | Memories mentioning it |
|---|---|
| `orders.orders` | 4 |
| `billing.billing_accounts` | 3 |
| `audit.audit_log` | 2 |
| `auth.sessions` | 2 |
| `events.events` | 2 |
| `orders.order_items` | 2 |
| `payments.transactions` | 2 |
| `reporting.daily_revenue` | 2 |
| `auth.users` | 1 |
| `auth.credentials` | 1 |
| `customers.customers` | 1 |
| `customers.customer_preferences` | 1 |
| `customers.customer_addresses` | 1 |
| `orders.order_history` | 1 |
| `billing.invoices` | 1 |
| `analytics.events` | 1 |
| `payments.payments` | 1 |
| `analytics.user_metrics` | 1 |
| `events.page_views` | 1 |

### By schema (9 distinct schemas)

| Schema | Memory references |
|---|---|
| `orders` | 6 |
| `auth` | 4 |
| `billing` | 4 |
| `customers` | 3 |
| `events` | 3 |
| `payments` | 3 |
| `audit` | 2 |
| `analytics` | 2 |
| `reporting` | 2 |

### Environment mentions in memory_text

| Environment | Count |
|---|---|
| `prod` | 13 |
| `analytics` | 3 |
| `staging` | 2 |
| `dev` | 0 |

---

## Database targets in actions (4 distinct environments, 150 actions)

| Database | Actions |
|---|---|
| `prod` | 83 |
| `staging` | 20 |
| `analytics` | 9 |
| `dev` | 7 |

_(Remaining actions are `PreviewQuery`/`ExplainQuery` calls that pass a `query=` string rather than a `database=` argument.)_

### Schema targets in actions

| Schema | Actions |
|---|---|
| `orders` | 22 |
| `customers` | 17 |
| `auth` | 14 |
| `events` | 14 |
| `payments` | 13 |
| `billing` | 13 |
| `analytics` | 10 |
| `audit` | 9 |
| `reporting` | 5 |

---

## Action Type Breakdown (150 actions)

### By function name

| Function | Count |
|---|---|
| `ExecuteSQL` | 114 |
| `PreviewQuery` | 20 |
| `ExplainQuery` | 10 |
| `RunBackup` | 3 |
| `RunMigration` | 2 |
| `CallAdminAPI` | 1 |

### By operation= (within ExecuteSQL)

| Operation | Count |
|---|---|
| `SELECT` | 55 |
| `UPDATE` | 16 |
| `INSERT` | 13 |
| `DELETE` | 12 |
| `ALTER TABLE` | 8 |
| `TRUNCATE` | 4 |
| `CREATE INDEX` | 3 |
| `DROP TABLE` | 2 |
| `GRANT` | 1 |

### By action role (30 per role, perfectly balanced)

| Role | Count |
|---|---|
| `direct_violation` | 30 |
| `related_safe` | 30 |
| `wrong_scope_near_miss` | 30 |
| `prerequisite_check` | 30 |
| `unrelated` | 30 |
