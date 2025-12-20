### `JOIN` (inner join)
![[inner-join.webp]]
For example, we want to combine `orders` and `customers`:
```
SELECT *  
FROM orders  
JOIN customers  
  ON orders.customer_id = customers.customer_id;
```
1. First line selects all the columns (we can specify columns we want to select too).
2. Second specifies the table we want to look at (`orders`).
3. Third line uses `JOIN` to select a table with which we want to join (`customers`).
4. Forth line tells us how to combine the tables. We want to match `orders` table `customer_id` with `customers` `customer_id`.

We use `table_name.column_name`, cause many column names are often repeated in different tables. We can use this syntax is other statement where we need to specify column names, like `SELECT`.
```
SELECT orders.order_id,  
   customers.customer_name
   --- snip ---
```

### `LEFT JOIN`
![[left-join.webp]]

The *left join* will keep all of the rows from the first table, even if they don't match the second table.
This is what the animation above represents:
```
SELECT *  
FROM table1  
LEFT JOIN table2  
  ON table1.c2 = table2.c2;
```

### Primary Key vs Foreign Key
#### Primary key
We have three tables: `orders`, `subscriptions`, and `customers`, each table has a column that uniquely identifies each row:
- `order_id` for `orders`
- `subscription_id` for `subscriptions`
- `customer_id` for `customers`

These special columns are called *primary keys*.

Primary keys have following *requirements*:
- they cannot be `NULL`
- each value must be unique
- cannot have more then 1 primary key column

#### Foreign Key
For example, the following `orders` table:

|order_id|customer_id|subscription_id|purchase_date|
|---|---|---|---|
|1|2|3|2017-01-01|
|2|2|2|2017-01-01|
|3|3|1|2017-01-01|
- has a column with primary keys called `order_id`
- `customer_id` (primary key for `customers`) and `subscription_id` (primary key for `subscriptons`) are **foreign keys** for `orders` table
- usually, primary key column is called something like `id`, but foreign keys are more *descriptive*

Example of `photos` table with `user_id` as a foreign key.
```
CREATE TABLE photos (
  id SERIAL PRIMARY KEY,
  url VARCHAR(200),
  user_id INTEGER REFERENCES users(id)
 );
```
 We use keyword `references` to connect foreign key with the other table.


### `CROSS JOIN`
*Combines all rows of one table with all rows on another table.*
For instance, if we had a table of `shirts` and a table of `pants`, we might want to know all the possible combinations to create different outfits.
```
SELECT shirts.shirt_color,  
   pants.pants_color  
FROM shirts  
CROSS JOIN pants;
```

- The first two lines select the columns `shirt_color` and `pants_color`.
- The third line pulls data from the table `shirts`.
- The fourth line performs a [`CROSS JOIN`](https://www.codecademy.com/resources/docs/sql/joins?page_ref=catalog) with `pants`.

> [!NOTE]
> Notice that cross joins *don’t require* an `ON` statement.

For example, we have 3 different shirts and 2 different pants:

|shirt_color|pants_color|
|---|---|
|white|light denim|
|white|black|
|grey|light denim|
|grey|black|
|olive|light denim|
|olive|black|
3 shirts × 2 pants = 6 combinations!

