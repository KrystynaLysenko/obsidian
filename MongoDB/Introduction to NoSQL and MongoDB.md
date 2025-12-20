- uses *mongo shell* (`mongosh`) with scripts in any modern programming language (usually *JS*)
- uses the document model
- non-relational databases specialize in storing *unstructured data* that doesn’t fit neatly into rows and columns.
- some examples are document databases, graph databases, and key-value databases
- offers flexibility and faster queries, more cost effective, but lacks integrity
## Types of NoSQL
- *key-value* - keys must be unique, simple, prioritizing fast queries over fancy features. Examples:
	- Redis
	- DynamoDB
- *document* (document-oriented or  document store) - JSON, BSON, XML, YAMAL. Is an extension of *key-value* type, is very flexible and evolve to fit application needs (*MongoDB* is a document-based database).
<<<<<<< HEAD
- *graph* - stores individual nodes, much simpler to set ap and manages than relational databases. Used for recommendations engines.
=======
- *graph* - stores individual nodes, much simpler to set up and manages than relational databases. Used for recommendations engines.
>>>>>>> 21bbcf2b900d27396aa1aeb13f906713c778f2bc
- *column oriented* - similar to relational dbs., but uses columns instead of rows.

## MongoDB
First released in 2009, MongoDB is a database system that allows users to store data using the *document model*. Stores information in documents and collections. Primarily uses this formats: JSON, BSON, and YAMAL. 
The difference between a relational database and a document one is illustrated below:![[ART_1855_Intro_to_MongoDB_Article_Document_vs_Relational_Database-text-added.svg]]
The document model is a database structure (for NoSQL databases) where the data are stored as documents within *collections*. Each entry in the database takes the form of a single document that stores certain information. The fields any one document stores is *not dependent* on any other document. Two documents in the same collection might store completely different fields.

## Data as JSON
JSON provides flexibility with respect to how data is stored. JSON looks like:
```
{  
  "name": "Rodney",  
  "occupation": "photographer",  
  "years_of_experience": 7  
}
```

It uses *fields-value* or *name-value* pairs to store data. Fields should be *double quoted*.
Drawbacks to storing data in JSON format:
1. Computationally inefficient and time-consuming to process.
2. Inefficient storage-wise.
3. Supports only limited number of data types.

Due to its drawbacks MongoDB invented *BSON* (Binary Javascript Object Notation).  BSON is different than JSON in three fundamental ways:
1. BSON is *not human-readable*.
2. BSON is far *more efficient storage-wise*.
3. BSON supports *a number of data formats* that JSON does not - like dates.
It looks something like:
```
\x00\x00\x00\x02name\x00\a\x00\x00\x00Rodney\x00\x02occupation\x00\r\x00\x00\x00photographer\x00\x10year_of_experience\x00\a\x00\x00\x00\x00
```

## Atlas
[MongoDB Atlas](https://www.mongodb.com/atlas?utm_campaign=academia_partners&utm_source=codecademy&utm_medium=referral) is MongoDB’s multi-cloud database service. Atlas allows developers to create, manage, and deploy MongoDB databases with just a few clicks. All of the databases are stored in the cloud, and Atlas does not require developers to have MongoDB set up on their computers to use it. Developers can interface with a database using an online dashboard.

## MongoDB Modeling Data
Unlike in relational databases, we have the flexibility to organize data without a predefined schema. *Data modeling* as a practice is the process of developing and choosing a way to structure our data and its relationships.

### Modeling relationships in MongoDB
We have 2 ways of modeling data:
1. Embedded documents:
   We nest (embed) information together, for example with a car and an engine, we nest information about the engine inside of a car document. The nested documents are called *sub-documents*. It is called *denormalized data model*.
   Good use for embedded documents:
   - one-to-one - a car to a license plate
   - one-to-many - one owner that owns multiple cars
   Example: ![[ART_1870_Data_Modeling_Models-A-v4.webp]]
2. References:
   Relationships are defined by links. These links are called *references*. We can split data into multiple documents and maintain their relationships. Example: ![[Pasted image 20241221114135.png]]
   