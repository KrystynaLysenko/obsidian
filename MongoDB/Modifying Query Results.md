## Sorting and Limiting Query Results in MongoDB
### Cursor methods
> [!NOTE]
> *Cursor* is a pointer to the result set of a query. `find()` method returns a *cursor* that points to the docs that match that query.
> Cursor methods are *chained to queries* and perform actions on the result set.

#### `cursor.sort()`

![[Pasted image 20250115092011.png]]
This **MongoDB query with a sort operation** returns only documents where the category is `music` and then *sorts* the result set by `name` in *ascending order*. Here:
- `db.companies.find({category_code: "music"})` - this is a cursor
- `sort({name: 1})` - sorting function, code `1` means that the set will be sorted in *ascending order*, `-1` - `descending order`.

#### `cursor.limit()`
- limiting *can enhance performance* by avoiding unneeded data processing.
![[Pasted image 20250115093256.png]]
This query with sorting and limiting operations returns documents with information about 3 companies in category music, that the have the biggest number of employees.

## Returning Specific Data From A Query
If we don't need a full document data, and we wanna work only on subset of that data, we can select which fields are returned by *projection*. Example:
![[Pasted image 20250115113921.png]]

`{business_name:1, results:1}` - is a projections, that limits our result set to `_id, business_name, results` fields. `_id` field is added automatically.
>[!Note]
>Setting fields to `1` is called an **inclusion approach**, while setting to `0` is an **exclusion approach**. They *cannot be combined* in most projections, but `_id` field is an *exception*.

We can also exclude the `_id` setting it to `0` like so:
![[Pasted image 20250115114248.png]]

## Counting the number of docs that match a query
`db.collection.countDocuments()` method counts documents and takes:
- *query* document
- *options* (optional)
If no *query* provided, this method counts *all the docs in the collection*.

