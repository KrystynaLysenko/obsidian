## Basic commands
#### `CREATE TABLE` - creates a new table
Example:
```
CREATE TABLE table_name (  
   column_1 data_type,  
   column_2 data_type,  
   column_3 data_type  
);
```
1. `CREATE TABLE` is a *clause* or *command*. By convention, are written in capital letters.
2. `table_name`  name of the table
3. `(column_1 data_type, column_2 data_type, column_3 data_type)` is a *parameter*. It lists columns, data types or values that passed to a clause as an argument.

#### `INSERT INTO` - inserts a new row into the table. 
Use it when you want to add new records.
Example:
```
INSERT INTO celebs (id, name, age)  
VALUES (1, 'Justin Bieber', 29);
```
- [`INSERT INTO`](https://www.codecademy.com/resources/docs/sql/commands/insert-into?page_ref=catalog) is a clause that adds the specified row or rows.  
    
- `celebs` is the table the row is added to.  
    
- `(id, name, age)` is a parameter identifying the columns that data will be inserted into.  
    
- `VALUES` is a clause that indicates the data being inserted.  
    
- `(1, 'Justin Bieber', 29)` is a parameter identifying the values being inserted.

#### `SELECT` - fetches data from a database
Examples:
```
SELECT name FROM celebs;
```

This query returns all data in the `name` column from the `celebs` table.

```
SELECT * FROM celebs;
```

Selects all the data from table `celebs`.

>[!NOTE]
>`SELECT` statements always return a new table called the _result set_.


#### `ALTER TABLE` - adds a new column to a table
Example:
```
ALTER TABLE celebs
ADD COLUMN twitter-handle TEXT;
```
Result:

| id  | name            | age | twitter_handle |
| --- | --------------- | --- | :------------: |
| 1   | Justin Bieber   | 29  |       ∅        |
| 2   | Beyonce Knowles | 42  |       ∅        |
| 3   | Jeremy Lin      | 35  |       ∅        |
| 4   | Taylor Swift    | 33  |       ∅        |
`NULL` is a special value in SQL that represents missing or unknown data. Here, the rows that existed before the column was added would have `NULL` (*∅*) values for `twitter_handle`.

#### `UPDATE` - edits a row in a table.
Use it when you want to change the existing records.
Example:
```
UPDATE celebs
SET twitter_handle = '@tailorswift13'
WHERE id = 4;
```
1. [`UPDATE`](https://www.codecademy.com/resources/docs/sql/commands/update?page_ref=catalog) is a clause that edits a row in the table.  
2. `celebs` is the name of the table.  
3. `SET` is a clause that indicates the column to edit.
	- `twitter_handle` is the name of the column that is going to be updated
	- `@taylorswift13` is the new value that is going to be inserted into the `twitter_handle` column.
4. `WHERE` is a clause that *indicates which row(s) to update* with the new column value. Here the row with a `4` in the `id` column is the row that will have the `twitter_handle` updated to `@taylorswift13`.

#### `DELETE FROM` - deletes rows from a table
Use it when you want to delete the existing records.
Example:
```
DELETE FROM celebs
WHERE twitter_handle IS NULL;
```

1. `DELETE FROM` a command that lets you delete rows from the table
2. `celebs` name of the table we want to delete rows from
3. `WHERE` is a clause that lets you select the rows you want to delete. Here we want to delete all the rows that have `NULL` as a `twitter_handle`.
4. `IS NULL` is a condition in SQL, that returns *true* if the value is `NULL`, and *false* otherwise.


#### `CREATE DATABASE` - creates a new database outside on an existing one

## Queries
Queries allow us to communicate with the database by asking questions and returning a result set with data relevant to the question.

- We can select *multiple columns* with `SELECT`:
```
SELECT column1, column2  
FROM table_name;
```
##### `AS` is a keyword in SQL that allows you to _rename_ a column or table using an alias.
```
SELECT name AS 'Titles'  
FROM movies;
```
The columns are not being renamed in the table, ==they only appear this way in the result==.
##### `DISTINCT` is used to return *unique* values in the output, it filters out all the duplicates in the specified columns.
```
SELECT DISTINCT tools  
FROM inventory;
```
##### `WHERE` restricts our query results in order to obtain only the info we want.
```
SELECT *  
FROM movies  
WHERE imdb_rating > 8;
```
Comparison operators used with the `WHERE` clause are:
- `=` equal to
- `!=` not equal to
- `>` greater than
- `<` less than
- `>=` greater than or equal to
- `<=` less than or equal to

##### `LIKE` is used to compare similar values.
```
SELECT *   
FROM movies  
WHERE name LIKE 'Se_en';
```
Selects all movies that start with '*Se*' and end with '*en*'. 
The `_` means you can substitute any individual character here without breaking the pattern.
The percentage sign `%` is another wildcard character that can be used with `LIKE`.
```
SELECT *   
FROM movies  
WHERE name LIKE 'A%';
```
This will only return movies that *start with A*.
`%` is a wildcard character that matches zero or more missing characters in the pattern.
We can you it before, after or around the pattern:
- `LIKE c%` finds any values that start with the letter ‘c’.
- `LIKE %c` finds any values that end with the letter ‘c’.
- `LIKE %re%` finds values that have ‘re’ in any position.
- `LIKE _a%` finds any values that have the letter ‘a’ in the second index.
- `LIKE a_%_%` finds any values that start with ‘a’ and are at least 3 characters in length.
- `LIKE a%r` finds any values that start with ‘a’ and end with ‘r’.

##### `IS NULL` / `IS NOT NULL` checks whether the value is empty or not.
```
SELECT name FROM movies
WHERE imdb_rating IS NULL;
```
Returns *names* of movies that don't have a rating from the `movies` table.
##### `BETWEEN` is used to filter the result set within a range.
It is used in a `WHERE` clause.
```
SELECT *  
FROM movies  
WHERE year BETWEEN 1990 AND 1999;
```
Returns only the movies made from 1990 up to and *including* 1999.

> [!NOTE]
> If the values are *text*, `BETWEEN` sorts the result in the alphabetical order.

```
SELECT *  
FROM movies  
WHERE name BETWEEN 'A' AND 'J';
```
Above, `BETWEEN` results will include movies that begin with 'A' up to , *not including* the ones that begin with 'J'. Tho, if the name of the movie is 'J', it will match.

##### `AND` is used to combine multiple conditions in a `WHERE` clause.
```
SELECT *   
FROM movies  
WHERE year BETWEEN 1990 AND 1999  
   AND genre = 'romance';
```
With `AND`, _both_ conditions must be true for the row to be included in the result.
##### With `OR`, if _any_ of the conditions are true, then the row is added to the result.
```
SELECT *  
FROM movies  
WHERE year > 2014  
   OR genre = 'action';
```

##### `ORDER BY`  helps us sort our result
```
SELECT *  
FROM movies  
ORDER BY name;
```
Returns everything from the movies table *sorted alphabetically* by name.
```
SELECT *  
FROM movies  
WHERE imdb_rating > 8  
ORDER BY year DESC;
```
Sorts movies by *year* in *decreasing order*.

> [!NOTE] `DESC` vs `ASC`
> `DESC` is a keyword used in `ORDER BY` to sort the results in _descending order_ (high to low or Z-A).
>     
>  `ASC` is a keyword used in `ORDER BY` to sort the results in _ascending_ order (low to high or A-Z).

The column that we `ORDER BY` doesn’t even have to be one of the columns that we’re displaying.

> [!NOTE] Important!
> `ORDER BY` always goes after `WHERE` (if `WHERE` is present).

##### `LIMIT` caps the limit of rows in the result
```
SELECT *  
FROM movies  
LIMIT 10;
```
This will give us *maximum 10 rows* in the result.

>[!NOTE]
>`LIMIT` always goes at the very end of the query.

Makes our queries *faster*.
##### `CASE` allows us to create different outputs
SQL way to implement `if`-`then` logic.

For example, we to categorize movies into 3 categories in the output.
- _If the rating is above 8, then it is **Fantastic**._
- _If the rating is above 6, then it is **Poorly Received**_.
- _Else, **Avoid at All Costs**._
```
SELECT name, -- after the column name is ',' 
CASE  
  WHEN imdb_rating > 8 THEN 'Fantastic'  
  WHEN imdb_rating > 6 THEN 'Poorly Received' 
  ELSE 'Avoid at All Costs'  
END  
FROM movies; -- FROM is at the very end
```
`CASE` statement must end with `END`. Instead of `if` we use `WHEN`.

This will name the column in our result with whatever we put in our case. We can assign an *alias* to it (after `END`), to shorten it.
```
SELECT name,  
CASE  
  WHEN imdb_rating > 8 THEN 'Fantastic'  
  WHEN imdb_rating > 6 THEN 'Poorly Received' 
  ELSE 'Avoid at All Costs'  
END AS 'Review' -- assign alias after END
FROM movies;
```
