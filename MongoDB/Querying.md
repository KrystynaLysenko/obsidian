```
db.account.find({ products: "InvestmentStock})
```
it will return all documents that have a value *InvestmentStock* for a field products in collection named *accounts*. If it have an *array* of values for the field *products*, it will return the documents that have *InvestmentStock* as one of the values in that array.

## $elemMatch
`$elemMatch` - searches for every document with the field and the value we specified, we use it when:
- we need to match multiple conditions on the same array element.
- if there are nested objects within the array, and you wanna match based on specific field inside those objects.
- when you wanna return the documents if the value is *only* found inside of an array (used with `$eq` operator). 
```
db.account.find({
	products: {
		$elemMatch: {$eq: "InvestmentStock"}
		}
	})
```
- when a single array element matches multiple criteria.
```
db.sales.find({
	items: {
		$elemMatch: { name: "laptop", price: { $gt: 800 }, quantity: { $gte: 1 } },
	},
})
```