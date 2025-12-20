### Hash Maps
Hash maps map keys to their related values, and are one of the most efficient data structures when it comes to retrieving stored data.

> [!NOTE]
> When you come across a coding problem that requires you to store and retrieve data, keep in mind that hash maps can often be the most efficient data structure for that scenario.

As a container for hash maps, we often use *arrays of fixed size*, where they can be indexed by the value of key that was hashed with a *hash function*. The storage location at the index given by a hash is called the _hash bucket_.
#### Hash Functions
- Have to be simple and not heavy for a computer to perform repeatedly.
- Work for all data types.
- Take advantage of strings represented numerically.

#### Collisions
Hash functions might assign the same index to two different hash maps. A *collision* occurs when two different keys hash to the same index in the hash table. They can be resolved with following main strategies:
- **separate chaining** - avoids collision by updating the underlying data structure.
- **linear probing** - 
##### How Separate Chaining Works
- **Hash Table Structure**:
    - The hash table consists of an array (called the hash table) where each index can hold a reference to a collection (usually a linked list or another data structure).
    
- **Inserting Elements**:
    - When inserting a key-value pair, the key is hashed using a hash function to determine its index in the hash table.
    - If the index is empty, the key-value pair is stored there.
    - If there is already a key-value pair at that index (a collision), *the new key-value pair is added to the linked list at that index.*

- **Searching for Elements**:
    - To find a value associated with a key, the key is hashed to get the index, and then *the linked list at that index is traversed to find the key*.
    - If found, the corresponding value is returned; if not, it indicates that the key is not in the hash table.

- **Deleting Elements**:
    - To delete a key-value pair, the key is hashed to find the index, then the linked list is traversed to find and remove the key-value pair.

###### Example

Consider a hash table with a size of 5 and the following keys to insert: `10, 15, 20, 25`. Suppose the hash function is `hash(key) = key % 5`.

- **Inserting Keys**:
    - `10`: `hash(10) = 0` → Place `(10)` at index 0.
    - `15`: `hash(15) = 0` → Collision with `(10)`, so add `(15)` to the linked list at index 0.
    - `20`: `hash(20) = 0` → Collision, add `(20)` to the linked list at index 0.
    - `25`: `hash(25) = 0` → Collision, add `(25)` to the linked list at index 0.

The hash table looks like this:

| Index | Linked List               |
| ----- | ------------------------- |
| 0     | (10) → (15) → (20) → (25) |
| 1     |                           |
| 2     |                           |
| 3     |                           |
| 4     |                           |

###### Advantages of Separate Chaining
1. **Simplicity**: Easy to implement and understand.
2. **Dynamic Size**: Can handle more entries than the size of the hash table, as linked lists can grow as needed.
3. **Efficient for Certain Use Cases**: If the load factor (number of elements / number of slots) is kept low, average-case performance for search, insert, and delete operations can be efficient.

###### Disadvantages of Separate Chaining
1. **Memory Overhead**: Requires additional memory for linked lists.
2. **Performance Degradation**: If many collisions occur, linked lists can become long, leading to O(n) performance in the worst case for search, insert, and delete operations.

###### Conclusion
Separate chaining is a popular method for handling collisions in hash tables. By using linked lists (or other collections), it allows for efficient storage and retrieval of key-value pairs even when collisions occur.

