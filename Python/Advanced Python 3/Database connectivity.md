---
aliases:
---
How to connect to a database:
1. import `sqlite3` module
2. create a connection `con = sqlite3.connect(database.db)`
3. create a cursor object `curs = con.cursor()`
4. we can run the commands thru `curs.execute('''CREATE TABLE new_table''')`
5. we have to commit the changes `con.commit()`
6. once, we have committed the changes, we also have the close the connection (same as with I/O) `con.close()`
7. we can pull data with different `fetch` commands, like `curs.execure('''SELECT * FROM new_table''').fetchall()`