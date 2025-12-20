## Replacing
Some documents have placeholder or temporary data or missing data, that can be replaced while *keeping the same `_id`*.To replace a *single document* we use `replaceOne()` method. It has 3 arguments: *filter, replacement, options(not required)*.
- `filter`: A query that matches the document to replace. If multiple documents are matches, only the *first document will be changed*.
- `replacement`: The new document to replace the old one with.
- `options`: An object that specifies options for the update.
Example:
![[Pasted image 20250112164314.png]]

- `_id` is a *filter*, it is considered a good filter, cause it is always *unique*.
- In our replacement document, we provide the entire document that should be inserted in its place.
We also get information on how many docs matches the filter, and how many of them were modified.
## Updating
`updateOne()`
```
db.collection.updateOne(
	<filter>,
	<update>,
	{options} - also not required
)
```
> `replaceOne()` method replaces the *whole document* (unmentioned fields will be removed) while `updateOne()` replaces *specific fields* and other fields will remain the same

`$set`
- adds new fields to a document
- replaces the value of a field with a specified value
`$push`
- *appends* a value to an *array*
- if absent, it *adds the array field* with the value as its element

Example of  `$set`:
![[Pasted image 20250113121451.png]]

- this operation adds field `subscribers` and sets its value to`98562`.

`upsert` - "update or insert" *option*
- if the filter *does not match* any document, this `upsert` option allows us to *create a new document*. So if the document is found, it will be updated, but if it is not found, it will be inserted.

Example of `$push`:
![[Pasted image 20250113122116.png]]
Here the `$push` operator adds another host to an array of hosts, or creates a new field and a new array of hosts.

In the following example we are *pushing multiple values* onto a field (using the `$each` operator) vs *setting multiple values*:
```
db.birds.updateOne(
  { _id: ObjectId("6268413c613e55b82d7065d2") },
  { $push: { tags: { $each: ["geese", "herbivore", "migration"] } } }
);
-----------------------------------------------------------------------
db.birds.updateOne(
  { _id: ObjectId("6268413c613e55b82d7065d2") },
  { $set: { tags: ["geese", "herbivore", "migration"] } }
);
```

### `$inc` 
- is used to *increment* the value in a specific field by a *specified value*.
Example: 
```
db.birds.updateOne(
  { common_name: "Robin Redbreast" }, 
  { 
    $inc: { sightings: 1 }, - increment field "sightings" by one
    $set: { last_updated: new Date() } 
  },
  { upsert: true }
);
```

### findAndModify()
- updates and returns the same single document that had just been updated.
- if there is no document that matches filter found and we set `upsert` to `true`, then the new doc will be created.
- need to write explicitly field names: `query`, `update`, `new`.
- it is used instead of combination of commands `updateOne()` + `findOne()` which make two round trips to the server, while `findAndModify()` makes just one trip.
- guarantees that the correct version of the document will be returned without another thread modifying it.
 Example:
![[Pasted image 20250113132600.png]]
This operation modifies and returns the document with `downloads` incremented by 1. The modified document is returned, cause we set `new` to `true`.
> [!Behavior on the "new" field]
> - **When `new: false` (default)**:
>     - The operation returns the document as it *was before the modification*.
>     - This is the default behavior if `new` is not explicitly specified.
> - **When `new: true`**:
>     - The operation returns the document *after it has been modified*.
>     - This is useful when you need to retrieve the updated version of the document in the same operation.

### updateMany()
- updates *multiple documents* is a *single collection*.
- accepts a *filter*, *update* and *options* (not required) document (don't have to be spelled explicitly).
Example:
![[Pasted image 20250113140715.png]]
In this example, we set `status` for all the books *published before 2019* to `LEGACY`. We can see by looking at `matchedCount` and `modifiedCount` that they are the same, so that means that all matched docs were also modified.
Example 2:
```
db.grades.updateMany(
  {
    class_id: {
$in: [ 377, 259, 350 ]
    },
   },
  {
    $push: {
      scores: [ 
{ type : 'extra credit', score: 100 }
]
    }
  }
)
```
This operation will find documents `class_id`s 377, 259, 350 and 100 to the array of scores with type `extra credit`.
#### When to use `updateMany()`
- it is not all-or-nothing operation: if issue occurs, it will not roll the updates, and can only partially update them (we will have to run the commend again in this case).
- not isolated: updates are visible as soon as they are performed, so it is not appropriate for some use cases, such as financial transactions.


## Deleting
To delete a *single document*:
1. use `find()` to find a document we want to delete.
2. use `deleteOne()` method to delete the document (accepts a *filter* document and *options* object).
To delete a *multiple documents*:
1. use `find()` method to find multiple documents that we want to delete
2. use `deleteMany()` method to delete multiple documents by using the same *filter* documents we used inside the `find()` method.