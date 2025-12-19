## Intro
- *Aggregation* is the analysis and summary of data.
- *Aggregation Stage* is an aggregation operation performed on the data. Doesn't permanently alter the data. Some of common built-in stages are:
	- `$match` - filters the data that matches criteria (expect the same syntax as a `filter` method)
	- `$group` - groups documents based on criteria
	- `$sort` - puts the documents in a specified order
	- `$project` - changes the shape of data
- *Aggregation Pipeline* is a series of stages completed one at a time in order. In a pipeline data can be:
	- filtered - `$match`
	- sorted - `$sort`
	- grouped - `$group`
	- transformed - `$project`

Example of structure of an aggregation pipeline:
```
db.collection.aggregate([
    {
        $stage1: {
            { expression1 },
            { expression2 }...
        },
        $stage2: {
            { expression1 }...
        }
    }
])
```

## `$match` and `$group` stages
`$match`:
- Takes an argument that is a *query* and passes it to the next stage.
- Should be placed in the pipeline as early as possible, so it can use *indexes*.
- Reduces the number of docs.
- Lessens processing required.
`$group`:
- Groups docs according to a *group key*.
- Output is *one doc* for each unique group key.
- Has *group key* and usually includes one or more f*ields with an accumulato*r. Example:![[Pasted image 20250115160353.png]]
Example of `$match` and `$group` used together:
```
db.zips.aggregate([
{   
   $match: { 
      state: "CA"
    }
},
{
   $group: {
      _id: "$city",
      totalZips: { $count : { } }
   }
}
])
```
This pipeline finds all cities in CA, and counts how many zip codes are in each city of the state.

## `$sort` and `$limit` stages
`$sort` method sorts all input documents and passes them through pipeline in sorted order. We use `1` to indicate an *ascending* order (lesser values come first), while `0` means *descending* order (greater values come first).
`$limit` limits the number of documents that are passed on to the next aggregation stage.

## `$project`, `$count` and `$set` stages
`$project` determines output shape, similar to `find()` operations, should be the last stage to format operations, can be inclusion or exclusion. New fields can also be specified thru projection:
![[Pasted image 20250117153117.png]]
`$set` adds or modifies fields in a pipeline, can change excising fields or add new fields to be using in the next stages of our pipeline.
![[Pasted image 20250117153439.png]]`$count` counts the number of the docs in the pipeline and returns the documents total count in our pipeline at this particular moment.
![[Pasted image 20250117153639.png]]


> [!NOTE] 
> In the `field_name` we specify the name of the field that will hold our count value. The common name is just `count`, so, for example, `count: 1` format is returned.

## `$out` stage
`$out` writes the documents that are *returned by an aggregation pipeline into a collection*. Must be *the last stage*. Creates a new collection if it does not already exist, or replaces an existing collection.
![[Pasted image 20250118070504.png]]
another way to use it is only to provide collection name:
![[Pasted image 20250118070551.png]]

