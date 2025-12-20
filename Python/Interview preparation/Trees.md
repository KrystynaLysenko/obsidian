Trees are a data structure that is perfect for modeling data that has hierarchical relationship in the direction from parent nodes to child nodes. Every node can only have one parent. In example of a tree data structure is a filesystem.
![[cs_tree_varietals.svg]]

- `root` is a node that has no parent, one per tree.
- `parent` is a node which references other node(s).
- `child` is a node that is referenced by another node.
- `siblings` are nodes that have the same parent.
- `leaf` a node that has no children.
- `level` is the *height* (counting from leaf nodes to a root) or *depth* (counting from a root to leaf nodes) of a tree.

### Binary Search Tree
- A _binary tree_ is a type of tree where each parent can have **no more than two children**, known as the _left child_ and _right child_.
- They *do not allow* duplicate values.

Further constraints make a _binary search tree_:
- Left child values must be lesser than their parent.
- Right child values must be greater than their parent.