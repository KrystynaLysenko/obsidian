## Browsing and selecting Collections
One MongoDB instance allows to run multiple databases at the same time. There are commands to switch between databases and confirm which database we are currently working on.
We use the following command *to see all databases*:
- `show dbs`
This will output the list of all databases in our current instance and their size:
```
online_plant_shop       73.7 KiB
plant_lovers_meet       55.7 MiB
my_portfolio_site       9.57 MiB
admin                    340 KiB
local                   1.37 GiB
config                 12.00 KiB

```
`admin`, `local`, `config` - are included into our instance by MongoDB, to configure the instance.

To *switch* to a database we want to work with:
- `use <db>`

To see the selected database:
- `db`

<<<<<<< HEAD
*Persistency* in terms of databases is the ability to store data that is stable and enduring.
=======
*Persistence* in terms of databases is the ability to store data that is stable and enduring.
>>>>>>> 21bbcf2b900d27396aa1aeb13f906713c778f2bc
The 4 essential operations that a *persistent database* must be able to perform are: *create* new data entries, *read*, *update* and *delete* existing entries (*CRUD*).

### READ
In order to read data we have to first query our database. This is a process where we request data from a db. The most common way to do it in MongoDB is by using `.find()` method.
```
db.<collection>.find()
```
It is called on a *specific* collection. It returns the data in *batches* (we have to use `it` command to see more, stands for "iteration").

If we are looking for a specific document or set of documents, we pass a query to `.find()` method as its first parameter. Example:

```
db.auto_makers.find({ country: "Japan" });

```

 This will select all cars made in Japan.