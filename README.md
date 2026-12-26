# Binary Search Tree (BST) in Python

A clean, from-scratch Python implementation of a **Binary Search Tree (BST)** data structure featuring core tree operations and recursive in-order traversal.

## Features

- **Insertion (`insert`)**: Recursively inserts new keys while maintaining the Binary Search Tree property.
- **Search (`search`)**: Searches for a specific key in the tree and returns the matching node (or `None` if not found).
- **Deletion (`delete`)**: Handles all three BST deletion cases:
  - Deleting a leaf node (no children).
  - Deleting a node with a single child.
  - Deleting a node with two children using the in-order successor (`_min_value`).
- **In-Order Traversal (`inorder_traversal`)**: Returns all keys in ascending sorted order.

## Project Structure

```text
binary-search-tree-python/
├── main.py      # TreeNode & BinarySearchTree classes + usage example
└── README.md    # Project documentation
```

## Getting Started

### Prerequisites
- Python 3.x

### Running the Code
Clone this repository and run `main.py`:

```bash
git clone https://github.com
cd binary-search-tree-python
python main.py
```

## Example Usage & Output

```python
bst = BinarySearchTree()
nodes = [50, 30, 20, 40, 70, 60, 80]

for node in nodes:
    bst.insert(node)

print('Search for 80:', bst.search(80))
print('Inorder traversal:', bst.inorder_traversal())

bst.delete(40)

print('Search for 40:', bst.search(40))
print('Inorder traversal after deleting 40:', bst.inorder_traversal())
```

**Console Output:**
```text
Search for 80: 80
Inorder traversal: [20, 30, 40, 50, 60, 70, 80]
Search for 40: None
Inorder traversal after deleting 40: [20, 30, 50, 60, 70, 80]
```
