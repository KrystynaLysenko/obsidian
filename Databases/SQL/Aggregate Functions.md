## Intro
*Calculations* performed *on multiple rows* of a table are called **aggregates**.
Some important *aggregates*:
- `COUNT()`: count the number of *rows*
- `SUM()`: the *sum of values* in a column
- `MAX()` / `MIN()`: returns *max/min value* in a column
- `AVG()`: the *average of values* in a column
- `ROUND()`: *rounds the values* in the column

## `COUNT()`
- takes the name of a column or `*` as an argument and _counts the number of *non-empty* values_ in that column.
```
SELECT COUNT(*)  
FROM table_name;
```

## `SUM()`
- takes the name of a column as an arg and *returns a sum of all values in that column*.
```
SELECT SUM(downloads)  
FROM fake_apps;
```
Is this example, the sum of downloads for all apps is returned.

## `MAX()`/ `MIN()`
- takes a column name as an arg, returns *the highest / the lowest value in a column*.
```
SELECT MAX(downloads)
FROM fake_apps;
```

## `AVG()`
- takes a column as an arg, and quickly *calculates the average value* in that column.
```
SELECT AVG(downloads)
FROM fake_apps;
```
In this example, the average number of downloads is returned.

## `ROUND()`
- makes the results *easier to read*.
- takes 2 args: 
	1. column name
	2. an integer
- it rounds the *values* in the column to decimal spaces *specified by the integer*.
```
SELECT ROUND(price, 0) -- rounds prices to 0 decimal places
FROM fake_apps;
```

```
-- selects name, and rounded price columns
SELECT name, ROUND(price, 0)
FROM fake_apps;
```

## `GROUP BY I`
- will `group rows together if they have the same values`, depending on a column.
```
SELECT year,  
   AVG(imdb_rating)  
FROM movies  
GROUP BY year  
ORDER BY year;
```
This will group films by *year*, and return *year* and *average rating* of movies made that year.

- `GROUP BY` is a clause in SQL that is used with [aggregate functions](https://www.codecademy.com/resources/docs/sql/aggregate-functions). It is used in collaboration with the [`SELECT`](https://www.codecademy.com/resources/docs/sql/commands/select) statement to arrange identical data into _groups_.

> [!NOTE]
> `GROUP BY` always *comes after any* `WHERE` statements, but *before* `ORDER BY` or `LIMIT`.

```
select price, count(*)

from fake_apps

group by price;
```
*Query Results* :

|price|count(*)|
|---|---|
|0.0|73|
|0.99|43|
|1.99|42|
|2.99|21|
|3.99|9|
|14.99|12|
## `GROUP BY II`
- we can also *group a calculation* based on the *column*.
- we can specify *number* of column (from `SELECT` statement) we want to *order* or *group by*.
	- `1` is the first column selected
	- `2` is the second column selected
	- `3` is the third column selected
- ```
```
SELECT ROUND(imdb_rating),  
   COUNT(name)  
FROM movies
-- group by ROUND(imdb_rating)
GROUP BY 1
-- group by ROUND(imdb_rating)
ORDER BY 1;
```

## `HAVING`
- we can select *which groups to include or exclude*.
For example, how many movies of diff genres were produced each year, but we only want to select years and genres with at least 10 movies.

> [!NOTE]
> We cannot use `WHERE`, cause it filters the rows, but we want to *filter the groups*.

`HAVING` is very similar to `WHERE`. In fact, all types of `WHERE` clauses you learned about thus far can be used with `HAVING`. `WHERE` is used to filter rows *before aggregation*, while `HAVING` is used to filter groups *after aggregation*.
```
SELECT year,
	genre,
	COUNT(name)
FROM movies
GROUP BY 1, 2
HAVING COUNT(name) > 10;
```

- When we want to limit the results of a query *based on values of the individual rows*, use `WHERE`.
- When we want to limit the *results of a query based on an aggregate property*, use `HAVING`.


> [!NOTE]
> `HAVING` always comes after `GROUP BY`, `ORDER BY`, or `LIMIT`.
