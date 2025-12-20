**MongoDB Atlas Search Notes**

### What is Atlas Search?

MongoDB Atlas Search is a **full-text search** solution integrated into MongoDB Atlas. It uses the **Apache Lucene** search engine to provide powerful search capabilities, such as text scoring, relevance ranking, and advanced query operations.

---

### Key Components

1. **Search Index**:
    
    - A search index is created for a collection to enable Atlas Search queries.
        
    - Customizable to include specific fields and define how they should be analyzed (e.g., tokenization, stemming).
        
    - Types of indexes:
        
        - **Default Index**: Automatically applies to all fields.
            
        - **Custom Index**: Tailored to specific fields and search requirements.
            
2. **Analyzer**:
    
    - Defines how text is processed (e.g., tokenization, lowercasing).
        
    - Common analyzers:
        
        - **Standard Analyzer**: Default; lowercases text and removes stop words.
            
        - **Keyword Analyzer**: Treats the entire input as a single token.
            
        - **Custom Analyzer**: Combines tokenizers and token filters for tailored text processing.
            
3. **Search Query**:
    
    - Queries are written using the `$search` stage in the aggregation pipeline.
        
    - Provides operators like `text`, `wildcard`, `phrase`, and `autocomplete`.
        

---

### Creating a Search Index

To create a custom search index:

1. Go to the **Atlas UI**.
    
2. Navigate to the **Search** tab.
    
3. Create a new index for your collection.
    
4. Define the fields to index and their analyzers.
    

Example Index Configuration:

```
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": {
        "type": "string",
        "analyzer": "standard"
      },
      "description": {
        "type": "string",
        "analyzer": "standard"
      }
    }
  }
}
```

---

### Basic `$search` Query

The `$search` stage is used in the aggregation pipeline to query the indexed fields.

#### Example:

```
// Simple full-text search
const results = db.collection.aggregate([
  {
    $search: {
      index: "default",
      text: {
        query: "bluebird",
        path: "description"
      }
    }
  }
]);
```

### Common `$search` Operators

1. `**text**`:
    
    - Searches for a term or phrase in a specific field or multiple fields.
        
    - Example:
        
        ```
        {
          $search: {
            text: {
              query: "bluebird",
              path: "species_common"
            }
          }
        }
        ```
        
2. `**autocomplete**`:
    
    - Used for type-ahead suggestions.
        
    - Example:
        
        ```
        {
          $search: {
            autocomplete: {
              query: "bl",
              path: "species_common"
            }
          }
        }
        ```
        
3. `**phrase**`:
    
    - Matches exact phrases.
        
    - Example:
        
        ```
        {
          $search: {
            phrase: {
              query: "Eastern Bluebird",
              path: "species_common"
            }
          }
        }
        ```
        
4. `**wildcard**`:
    
    - Supports pattern-based matching.
        
    - Example:
        
        ```
        {
          $search: {
            wildcard: {
              query: "b*",
              path: "species_common"
            }
          }
        }
        ```
        

---

### Compound Operators in `$search`

Compound operators allow combining multiple search conditions for more complex queries. The main compound operators are:

1. `**must**`:
    
    - All specified conditions must be true.
        
    - Example:
        
        ```
        {
          $search: {
            compound: {
              must: [
                { text: { query: "bluebird", path: "description" } },
                { text: { query: "bird", path: "category" } }
              ]
            }
          }
        }
        ```
        
2. `**should**`:
    
    - At least one condition must be true, but more matches increase the score.
        
    - Example:
        
        ```
        {
          $search: {
            compound: {
              should: [
                { text: { query: "bluebird", path: "description" } },
                { text: { query: "robin", path: "description" } }
              ]
            }
          }
        }
        ```
        
3. `**mustNot**`:
    
    - None of the specified conditions can be true.
        
    - Example:
        
        ```
        {
          $search: {
            compound: {
              mustNot: [
                { text: { query: "crow", path: "description" } }
              ]
            }
          }
        }
        ```
        
4. `**filter**`:
    
    - Conditions that must match but do not affect scoring.
        
    - Example:
        
        ```
        {
          $search: {
            compound: {
              filter: [
                { range: { path: "date", gte: ISODate("2022-01-01"), lt: ISODate("2023-01-01") } }
              ]
            }
          }
        }
        ```
        

---

### Advanced Search Features

1. **Highlighting**:
    
    - Returns matched snippets in the results.
        
    - Example:
        
        ```
        {
          $search: {
            text: {
              query: "bluebird",
              path: "description"
            },
            highlight: {
              path: "description"
            }
          }
        }
        ```
        
2. **Compound Queries**:
    
    - Combines multiple conditions.
        
    - Example:
        
        ```
        {
          $search: {
            compound: {
              must: [
                {
                  text: {
                    query: "bluebird",
                    path: "description"
                  }
                }
              ],
              mustNot: [
                {
                  text: {
                    query: "crow",
                    path: "description"
                  }
                }
              ]
            }
          }
        }
        ```
        
3. **Scoring**:
    
    - Adjust relevance using `score` modifiers.
        
    - Example:
        
        ```
        {
          $search: {
            text: {
              query: "bluebird",
              path: "description",
              score: { boost: { value: 2 } }
            }
          }
        }
        ```
        

---

### Best Practices

1. **Use Compound Queries**:
    
    - Combine `must`, `should`, and `mustNot` clauses for better relevance.
        
2. **Minimize Indexed Fields**:
    
    - Index only the fields you query to save storage and improve performance.
        
3. **Choose the Right Analyzer**:
    
    - Match the analyzer to your query requirements (e.g., `autocomplete` for type-ahead).
        
4. **Test and Debug**:
    
    - Use the **Atlas Search Visual Editor** to test your queries and analyze results.
        

---
