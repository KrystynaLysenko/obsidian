### What are Facets?

- Facets allow grouping and categorization of search results.
    
- Used to enhance user navigation by providing filters based on indexed data fields.
    
- Examples: Grouping products by category, price range, or brand in e-commerce.
    

### Key Concepts

1. **Facet Field**: The field in the documents used for grouping (e.g., "category").
    
2. **Facet Buckets**: Grouped results based on distinct values of the facet field.
    
3. **Faceted Query**: A search query enhanced with facet aggregation.
    

### MongoDB Aggregation Framework for Facets

- Use `$facet` stage in aggregation pipelines to handle multiple facets in a single query.
    

**Syntax:**

```
{
  "$facet": {
    "facet_name_1": [ pipeline_stage_array_1 ],
    "facet_name_2": [ pipeline_stage_array_2 ]
  }
}
```

### Example: Group Products by Category and Price Range

#### Sample Collection:

```
[
  { "name": "Product A", "category": "Electronics", "price": 200 },
  { "name": "Product B", "category": "Books", "price": 15 },
  { "name": "Product C", "category": "Electronics", "price": 300 }
]
```

#### Aggregation Query:

```
[
  {
    "$facet": {
      "Categories": [
        { "$group": { "_id": "$category", "count": { "$sum": 1 } } }
      ],
      "Price Ranges": [
        {
          "$bucket": {
            "groupBy": "$price",
            "boundaries": [0, 100, 200, 500],
            "default": "500+",
            "output": { "count": { "$sum": 1 } }
          }
        }
      ]
    }
  }
]
```

#### Result:

```
{
  "Categories": [
    { "_id": "Electronics", "count": 2 },
    { "_id": "Books", "count": 1 }
  ],
  "Price Ranges": [
    { "_id": 0, "count": 0 },
    { "_id": 100, "count": 1 },
    { "_id": 200, "count": 2 },
    { "_id": "500+", "count": 0 }
  ]
}
```

### `$searchMeta` Stage for Metadata Aggregation

- `$searchMeta` is a stage provided by Atlas Search to retrieve metadata about the query.
    
- Useful for returning facet counts alongside search results.
    
- Provides additional data like total hits and execution stats.
    

**Syntax:**

```
{
  "$searchMeta": {
    "index": "<index_name>",
    "facet": {
      "operator": {
        "type": "term",
        "query": "<term>",
        "path": "<field_path>"
      },
      "facets": {
        "facet_name": {
          "type": "string",
          "path": "<facet_field>"
        }
      }
    }
  }
}
```

**Example:**

```
[
  {
    "$searchMeta": {
      "index": "productIndex",
      "facet": {
        "operator": {
          "type": "term",
          "query": "Electronics",
          "path": "category"
        },
        "facets": {
          "Price Range": {
            "type": "number",
            "boundaries": [0, 100, 200, 500],
            "path": "price"
          }
        }
      }
    }
  }
]
```

#### Result:

```
{
  "facet": {
    "Price Range": {
      "buckets": [
        { "count": 1, "boundary": 100 },
        { "count": 2, "boundary": 200 }
      ]
    }
  },
  "count": 2
}
```

### Benefits of Facets

- Efficient filtering without multiple queries.
    
- Simplifies navigation for users by categorizing results.
    
- Supports complex groupings and aggregations.
    

### Best Practices

- Index fields used in facets for better performance.
    
- Limit the number of facets to avoid overloading the query.
    
- Define clear boundaries for bucket facets to make results meaningful.
    

**Conclusion:** Facets in MongoDB help organize and filter search results effectively. Use the `$facet` stage for flexible, multi-dimensional grouping, and `$searchMeta` for enhanced metadata retrieval in Atlas Search.