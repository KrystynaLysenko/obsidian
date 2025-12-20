A *relational database* is a database that organizes information into one or more tables.
[SQL](https://www.codecademy.com/resources/docs/sql?page_ref=catalog) is a *programming language* designed to *manipulate and manage data* stored in relational databases.
A _statement_ is text that the database recognizes as a valid command (always end with `;`).
==Line breaks don’t mean anything specific in SQL==. We could write this entire query in one line, and it would run just fine.
### Data types
Some of the common data types are:
- `INTEGER`, a positive or negative whole number
- `TEXT`, a text string
- `DATE`, the date formatted as YYYY-MM-DD
- `REAL`, a decimal value
- `bigserial`: auto-increments when a row is added to the database (good for `id`s, *specific* for PostgreSQL) 

### Comments
- Single-line comments must start with `--`.
- Multi-line comments must be surrounded with `/*` and `*/`.
### Quotes
- `""` for table names, column names, schemas, etc.
- `''` for literals, like stings and dates.

### Constraints
`Constrains` are added after `data type` to specify how the column can be used. They can be used to tell database to *reject* certain data that does not adhere to certain restrictions.
Example:
![[Pasted image 20240723152759.png]]
1. `PRIMARY KEY` can be used to uniquely identify the row. Are unique to each row.
2. `UNIQUE` have a different value for every row. Similar to `PRIMARY KEY`, except a table can have *many unique columns*.
3. `NOT NULL` must have a value.
4. `DEFAULT` columns with default value, will be applied if new record doesn't have any value in that column.