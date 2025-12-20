### Linked List
They are often used as a *foundation* for more complex data structures. They have a `head` node at the beginning of the list. Each node contains *data* and a *link* (pointer) to the *next node* in the list. The list is *terminated* if the node's link is `Null` (this node is also called the `tail` node).
Since the nodes use `links` to form a *sequence*, they **don't** have to be *sequentially located in the memory*.

*Common operations on a linked list* may include:
- *adding* nodes
- *removing* nodes
- *finding* a node
- *traversing* (or traveling through) the linked list

Linked Lists are typically *unidirectional*.

### Doubly Linked List
Each node in DLL contains *data* and *2 links* to the next and previous nodes in the list.
*Common operations on a doubly linked list* may include:
- *adding* nodes *to both ends* of the list
- *removing* nodes *from both ends* of the list
- *finding*, and *removing*, a node from anywhere in the list
- *traversing* (or traveling through) the list

They are *bidirectional*.

## Searching Arrays
### Linear Search O(n)
- Checks each element until the element that we are searching for is found (stops on *first occurrence*).
- Not very efficient, but great choice for *small lists*.


### Binary search
1. Recursive approach
	- list is split down the middle on every call
	- target is checked of weather is equals, less than or greater than the middle item
	- if the target is *less than* we call binary search function on the *left* side of the list (indexing stay the same in the first half of the list)
	- if target is *greater*, then:
		1. it means that our indexing will be shifted, so we create a *result* variable to hold a recursive call on the *right* side of the list
		2. we *return* the adjusted index (*result + mid_index + 1)
	- if the list if *empty*, that means that the target *was not found*
>[!Note]
>Thus this approach is time effective O(1), it is not space effective, since we have to hold the halves of the list on each recursive call.
	
	
	




