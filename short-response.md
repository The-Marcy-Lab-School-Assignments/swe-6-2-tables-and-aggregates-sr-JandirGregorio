# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:** A data type refers to what kind of data the table column will accept (e.g. `INT` or `TEXT`). It's important to add a type to a column because it dictates the data structure your application expects, hence the **contract**. If this condition is not met, the database could store or read the data incorrectly.

For example, we could have a `price` column without a specific assigned data type and someone inserts text to it, then the database may reject the insert, or return errors on arithmetic operations or sorting.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:** A constraint is a restrictive rule applied on a column to add more logic or prevent undesired behavior. Here are two common constraints used in **SQL**:
1. `NOT NULL` prevents *null* values from being inputted to the table.
2. `DEFAULT <value>` gives a default behavior to columns when they are not provided in the `VALUES` insertion.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:** `WHERE` comes *before* `GROUP BY` and `HAVING` comes *after* it. `WHERE` only filters individual rows (e.g. `SELECT * FROM games WHERE platform = 'PC'`). Since `HAVING` appears after the grouping, it allows you to filter out groups using aggregate functions. You can combine them to provide more complex filtering logic.

For instance, let's assume we have `games` table with `name`, `genre`, and `rating` columns:
```sql
SELECT name, COUNT(*)
FROM games
WHERE genre LIKE '%action%'
GROUP BY name
HAVING AVG(rating) > 5;
```

`WHERE` keeps the records that match **action** and `HAVING` filters out the grouped games that have averaged more than 5.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:** A **seed file** is a file used during development to populate a database with default data. This makes it easier for developers to recreate the same database environment and enables a known state to come back to. It's especially important in a team setting because the seed file serves as a contract everyone can use without any major conflicts. However, if not done carefully, this practice could break the application if the `DROP DATABASE/TABLE IF EXISTS` query is pushed to production.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
SELECT customer_name, SUM(total)
FROM orders
GROUP BY customer_name
HAVING SUM(total) > 100;
```
