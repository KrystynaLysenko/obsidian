**1. Transactions Overview**

- Transactions ensure _ACID_ (Atomicity, Consistency, Isolation, Durability).
- Available in MongoDB 4.0+ for replica sets and 4.2+ for sharded clusters.
- Ideal for multi-document operations requiring consistency.

> [!NOTE]
> A _sharded cluster_ is a distributed database architecture in MongoDB that partitions data across multiple servers (shards) for scalability and performance.


**2. Commands for Transactions**

1. **Start Transaction**:
    ```js
    session.startTransaction();
    ```
2. **Operations in Transaction**:  
    Perform read/write operations using the session object.
3. **Commit Transaction**:
    ```js
    session.commitTransaction();
    ```

4. **Abort Transaction**:
    ```js
    session.abortTransaction();
    ```

**3. Example Workflow**
```js
const session = db.getMongo().startSession();
const dbSession = session.getDatabase("mydb");

try {
   session.startTransaction();
   dbSession.collection("coll1").insertOne({ a: 1 });
   dbSession.collection("coll2").updateOne({ b: 2 }, { $set: { b: 3 } });
   session.commitTransaction();
} catch (e) {
   session.abortTransaction();
   print("Transaction aborted:", e);
} finally {
   session.endSession();
}
```

**4. Key Features**
- **Timeout**: Default 1 minute (`transactionLifetimeLimitSeconds`).
- **Write Concern**: Must use `w: "majority"`.
- **Retryable Writes**: Use in failure scenarios.

**5. Restrictions**
- No support for capped collections.
- No cross-database operations (MongoDB 4.0).
- Affects all operations on the same session.

**6. Best Practices**
- Keep transactions short to avoid contention.
- Handle errors and retries effectively.
- Monitor transactions using logs and `db.currentOp()`.