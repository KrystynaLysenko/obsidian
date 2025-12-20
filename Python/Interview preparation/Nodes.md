*Nodes* are *fundamental building blocks* for many computer science data structures. They form the basis for *linked lists*, *stacks*, *queues*, *trees* and more.
A node *contains* **data** and **links** (***pointers***) to other nodes. Data structures add their own constrains or behaviors to these features.
To *remove a node* we simply remove a link to it. If the node's link is `Null`, that means we reached the end of the path.

#### Why do you think Nodes are so common?
Nodes are so common because they offer a flexible way to represent and manipulate data structures. They allow for **dynamic memory allocation**, which means the size of data structure can *shrink* and *grow* at runtime.

#### What do they add that isn’t built-in to a language?
They add the ability to implement complex data structures. These structures are not build in into most programming languages, because they can be implemented in various ways, depending on the specific application requirements.
Developers get the ability to customize data structures to their needs, optimizing performance, memory usage, and functionality.

## Nodes in Python
This is an example of implementing a simple node in Python:
```
class Node:

def __init__(self, value, link_node = None):

self.value = value

self.link_node = link_node
```
Here:
- each node can have only one link
- `link` is optional
- data is immutable

In order to access the nodes `data` and `link_node` we have to created *getters* for `Nodes` class. Since, our data is immutable, we have to create only one *setter*, for `link_node`.


