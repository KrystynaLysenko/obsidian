{# Insert
 There 2 methods to *insert documents* into db:
 1. `insertOne()` - inserts a single document into our db. We append it to `db.` and the name of the collection we want to insert into:
```
db.<collection>.insertOne()
```
Example of inserting a student (and their data) into *grades* collection:
```
db.grades.insertOne({
  student_id: 654321,
  products: [
    {
      type: "exam",
      score: 90,
    },
    {
      type: "homework",
      score: 59,
    },
    {
      type: "quiz",
      score: 75,
    },
    {
      type: "homework",
      score: 88,
    },
  ],
  class_id: 550,
})
```
> [!Keep in mind]
> If the name of the collection we used doesn't exist yet, *MongoDB* creates the collections automatically. This might lead to creation of unnecessary collections.

 2. `insertMany()` - insert multiple documents. We pass in an array of docs, separated by a comma and put into `[]`, cause it is an array.
 Example of inserting multiple students into *grades* collection (docs are separated by commas):
 ```
 db.grades.insertMany([
  {
    student_id: 546789,
    products: [
      {
        type: "quiz",
        score: 50,
      },
      {
        type: "homework",
        score: 70,
      },
      {
        type: "quiz",
        score: 66,
      },
      {
        type: "exam",
        score: 70,
      },
    ],
    class_id: 551,
  },
  {
    student_id: 777777,
    products: [
      {
        type: "exam",
        score: 83,
      },
      {
        type: "quiz",
        score: 59,
      },
      {
        type: "quiz",
        score: 72,
      },
      {
        type: "quiz",
        score: 67,
      },
    ],
    class_id: 550,
  },
  {
    student_id: 223344,
    products: [
      {
        type: "exam",
        score: 45,
      },
      {
        type: "homework",
        score: 39,
      },
      {
        type: "quiz",
        score: 40,
      },
      {
        type: "homework",
        score: 88,
      },
    ],
    class_id: 551,
  },
])
```
 
# Find
To find a document in the collection, we use the `find()` method:
- `db.<collection_name>.find({_id: 1})` - finds a document with `_id` of 1.
Also, we can use `$in` to find all the documents with values matching the values in the array:
- `db.<collection_name>.find({city: {$in: ["PHOENIX", "CHICAGO"] })}`

## Comparison operator
### $gt

Use the `$gt` operator to match documents with a field **greater than** the given value. For example:

```
db.sales.find({ "items.price": { $gt: 50}})
```

### $lt

Use the `$lt` operator to match documents with a field **less than** the given value. For example:

```
db.sales.find({ "items.price": { $lt: 50}})
```

### $lte

Use the `$lte` operator to match documents with a field **less than or equal to** the given value. For example:

```
db.sales.find({ "customer.age": { $lte: 65}})
```

### $gte

Use the `$gte` operator to match documents with a field **greater than or equal to** the given value. For example:

```
db.sales.find({ "customer.age": { $gte: 65}})
```