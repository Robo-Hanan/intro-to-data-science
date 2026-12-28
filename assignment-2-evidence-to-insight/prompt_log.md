## AI use and prompt log

**Tool:** AI chat assistant, used as a copilot, as the handout permits.

**Prompts (summarised, in order)**

| # | What I asked | Why |
|---|---|---|
| 1 | Read the Assignment 2 brief and the `shop.db` schema. What is the "grain" (what one row means) of each table? | To understand the data structure and avoid fan-out errors before writing any SQL. |
| 2 | In Q1, I see two different customers named "Hamza Baig". How do I ensure I don't mix their revenue? | To correctly group by `customer_id` instead of `name` so two different people aren't merged. |
| 3 | For Q2, some `discount` values are missing. How do I calculate the line revenue without the query crashing? | To use `COALESCE(discount, 0)` in the SQL math. |
| 4 | In Q6, how do I write a query that intentionally calculates the wrong total to demonstrate "fan-out"? | To show how joining `orders` to `order_items` and summing `total_amount` accidentally multiplies the revenue. |
| 5 | How do I verify that my category, monthly, and city totals all match the master total? | To write the final `assert` checks that prove the numbers add up correctly across all questions. |
| 6 | Review my findings and limitations. Am I confusing revenue with profit, or claiming to know *why* revenue dropped? | To ensure the final business insights are honest and strictly supported by the data. |

**What the AI did:** 
- Explained the concept of table "grain" and how it causes fan-out in SQL joins.
- Provided the SQL syntax for `COALESCE` and `strftime`.
- Helped draft the Pandas `pivot_table` and `pct_change` code.
- Reviewed the final findings to ensure no overclaiming (e.g., reminding me that revenue is not profit, and we can't explain the February drop without more data).

**What I did:**
- Set the requirements: read-only SQLite connection, strict SQL + Pandas workflow, and honest business insights.
- Ran the notebook in Colab and manually verified that the "wrong join" in Q6 actually tripled the total, confirming the fan-out concept.
- Checked the final `assert` statements to ensure all revenue calculations matched the master total exactly.
- Wrote the findings and limitations myself, ensuring I didn't claim we knew *why* revenue dropped in February, only *that* it dropped.
- Reviewed each SQL query and interpretation. I can explain each one and I am fully responsible for it. 