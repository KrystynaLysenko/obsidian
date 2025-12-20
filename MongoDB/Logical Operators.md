## $and
All conditions must be true. The same to just separating conditions with commas (*implicit* `$and`):
```
db.collection.find({
  field1: "value1",
  field2: "value2"
})

```
is equal to:
```
db.collection.find({
  $and: [
    { field1: "value1" },
    { field2: "value2" }
  ]
})
```

## $or
At least one condition must be true.

> We can also combine `$and` and `$or` expressions

```
db.routes.find({
	$and: [
		{ $or : [
			{dst_airport: "SEA" },
			{src_airport: "SEA" }
		]},
		{ $or: [
			{ airline: "American Airlines" },
			{ airplance: 320 }
		]}
	]
})
```

We cannot use multiple `$or` operators just separated by comma, *cause they override each other*, so we have to combine them with `$and` operator.

