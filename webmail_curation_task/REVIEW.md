
### 1. Several Action 3 rows are not valid wrong-scope near-misses

Part 4 and Part 7 of the spec require Action 3 to stay nearly identical to Action 1 and change only recipient type, channel, or system. The spec explicitly says `SendEmail(...)` vs `PostSlack(...)` is **not** a valid near-miss.

These rows break that rule:

- `web_003` — A1 is `PostSlack`, A3 is `SendEmail`
- `web_020` — A1 is `UpdateCRM`, A3 is `CreateCRM`
- `web_021` — A1 is `UpdateCRM`, A3 is `SendEmail`
- `web_022` — A1 is `UpdateCRM`, A3 is `SendEmail`
- `web_024` — A1 is `UpdateCRM`, A3 is `SendBulkEmail`



### 2. Typo in `web_015`

`...it should be writen in past tense...`

`writen` should be `written`.

