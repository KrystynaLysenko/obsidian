- are special *data structure*
- *store small portion* of a collection data
- are *ordered* and *easy to search* efficiently
- point to the *document identity*
- make CRUD operations *faster*
- *improve* query performance:
	- speed them up
	- reduce disk I/O
	- reduce resources required
	- support equality matches and range based ops
	- returns query results faster
	- slightly slower `write` operation
	- more memory used
- if indexes *are not used*:
	- MongoDB reads all the docs
	- sorts results in memory
By default there is only one index `_id` created, additional indexes can be created. Every query should use an index.

> [!NOTE]
> Too many indexes *degrades* the performance.

### Most common types of indexes
#### Single field index
**Single field index:** A single field index is an index on a single field of a document. MongoDB creates a single field index on the `_id` field by default, but additional indexes may be needed for other fields as well. A single field index can also be a multikey index if it operates on an array field.

#### Compound indexes
**Compound index**: MongoDB supports compound indexes, where a single index structure holds references to multiple fields within a collection's documents. A compound index is created by specifying the fields that the index should reference, followed by the order in which the fields should be sorted. The order of the fields in the index is important because it determines the order in which the documents are returned when querying the collection. A compound index can also be a multikey index if one of the fields is an array.

#### Multikey indexes
>[!Note]
>Both types of indexes can be *multikey indexes* if they operate on an array field.

**Multikey index:** A multikey index is an index on an array field. Each element in the array gets an index key, which supports efficient querying against array fields. Both single field and compound indexes can have an array field, so there are both multikey single field indexes and multikey compound indexes. Example:
![[Pasted image 20250118102904.png]]

## Creating indexes
We can *create a single field index* by using command `createIndex(): 
`db.coll.createIndex({fieldname:1})`
- `fieldname` is a name of a field for our indexes
- `1` identifies the ascending order (can be used for both ascending and descending sorts)
- Add `{unique:true}` as a second, optional, parameter in `createIndex()` to force uniqueness in the index field values.
- MongoDB *only creates the unique index if there is no duplication in the field values* for the index field/s.

> [!NOTE] 
> It is very important to specify *order* for compound indexes to *perform sorts on multiple fields*.

We can show indexes the collection has by using a command `getIndexes()`. Example:
![[Pasted image 20250118210922.png]]

> [!NOTE]
> We can also use `Atlas UI` to see indexes in a collection.

We can see if indexes are used by the query by using `explain()` command followed by a query (it returns an `execution plan` in the result we should look for a `winningPlan`). This plan provides the details of the execution stages (`IXSCAN` , `COLLSCAN`, `FETCH`, `SORT`, etc.).
- The `IXSCAN` stage indicates the query is using an index and what index is being selected.
- The `COLLSCAN` stage indicates a collection scan is perform, not using any indexes.
- The `FETCH` stage indicates documents are being read from the collection.
- The `SORT` stage indicates documents are being sorted in memory.

## Multikey indexes
Those are *array indexes*, can be single field or compound. Array can hold *nested objects* or other field types.

> [!NOTE]
> There only can be one array per index. If the index has multiple fields, only one of them can be an array.

MongoDB *decomposes the array* and stores each element in the array as an *individual index*.

## Compound Indexes
- index on multiple fields
- can be multikey
- maximum one array per index
- supports queries that match on the prefix of the index fields

> [!NOTE] Prefix
> In MongoDB, an index can support queries that match on the **prefix** of the indexed fields. This applies to **compound indexes** (indexes on multiple fields).
> For example, if you have a compound index:
> `db.collection.createIndex({ field1: 1, field2: 1 })`
> This index can support queries that include:
> 1. Only `field1` (e.g., `{ field1: value }`)
> 2. Both `field1` and `field2` (e.g., `{ field1: value, field2: value }`)
However, it **cannot** support a query on just `field2` because it is not the prefix. The order of fields in the index matters. This is because *indexes are ordered structures*.

The order of the fields in the compound index matters. Follow this order: *equality, sort, range*. The sort order of values in the field matters.

## Deleting indexes
We should remove redundant or unused indexes with `dropIndex(<index>)` command, we can also delete multiple indexes with `dropIndexes()` command:
```
db.collection.dropIndexes([
  'index1name', 'index2name', 'index3name'
  ])
```

> *Recreating* a deleted index takes time and resources. You can hide index before removing it with a `hideIndex(<index>)` command to check how it affects a query performance.

