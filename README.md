# Python Algorithm & Data Structure Implementations

This repository contains a collection of classic algorithms and data structures implemented in Python. It is intended for educational purposes, providing clear and concise examples for students, developers, and anyone interested in learning more about fundamental computer science concepts.

## Algorithms & Data Structures Included

### General Algorithms

*   **`binarySearch.py`**: An implementation of the classic binary search algorithm.
*   **`KthSelect.py`**: Finds the k-th smallest element in an array using the Quickselect algorithm.
*   **`MedSelect.py`**: Calculates the median of an array, also leveraging Quickselect.
*   **`combinePermuate.py`**: Functions for generating combinations and permutations.
*   **`generate_subarrays.py`**: A script to generate all possible subarrays of a given array.

### Graph Algorithms

*   **`minimum_spanning_tree.py`**: An implementation of Kruskal's algorithm to find the Minimum Spanning Tree (MST) of a graph.
*   **`topological_sort.py`**: A script for performing a topological sort on a directed acyclic graph (DAG) using Kahn's algorithm.
*   **`find_uncyclic_vertices.py`**: A utility to find vertices that are not part of any cycle in a graph.
*   **`visit_tree.py`**: A script for traversing a tree structure.

### Data Structures

*   **`trie.py`**: An implementation of a Trie, a tree-like data structure for efficient string retrieval.
*   **`union_find.py`**: A standalone implementation of the Union-Find (or Disjoint Set Union) data structure.
*   **`union_find_rank.py`**: A more optimized version of Union-Find that uses the union by rank heuristic.

## Usage

Below are a few examples of how to use the scripts in this repository.

### Minimum Spanning Tree

To find the Minimum Spanning Tree of a graph using Kruskal's algorithm:

```python
# From minimum_spanning_tree.py
from minimum_spanning_tree import kruskals_mst

graph = [
    [None, 2, None, None, 3],
    [2, None, 4, None, 1],
    [None, 4, None, 5, 3],
    [None, None, 5, None, None],
    [3, 1, 3, None, None]
]

mst = kruskals_mst(graph)
for u, v, weight in mst:
    print(f"Edge: {u} - {v}, Weight: {weight}")
```

### Topological Sort

To perform a topological sort on a directed acyclic graph:

```python
# From topological_sort.py
from topological_sort import Graph

g = Graph(6)
g.addEdge(5, 2)
g.addEdge(5, 0)
g.addEdge(4, 0)
g.addEdge(4, 1)
g.addEdge(2, 3)
g.addEdge(3, 1)

print(g.topologicalSort())
# Expected Output: [4, 5, 0, 2, 3, 1]
```

### Trie

To use the Trie data structure for storing and searching for words:

```python
# From trie.py
from trie import Trie

trie = Trie(["apple", "app", "banana", "bat", "bar"])

print(trie.contains("apple"))  # Output: 2 (word exists)
print(trie.contains("appl"))   # Output: 1 (prefix exists)
print(trie.contains("basket")) # Output: 0 (not found)

trie.remove("apple")
print(trie.contains("apple"))  # Output: 0 (word removed)
```

## Getting Started

To get started with this repository, simply clone it to your local machine. You can replace `your-repository-name` with the name of the directory where you want to clone the repository.

```bash
git clone https://github.com/[your-username]/[your-repository-name].git
cd [your-repository-name]
```

Each Python file is self-contained and can be run individually to see a demonstration of the algorithm or data structure it implements.

For example, to run the topological sort example:

```bash
python topological_sort.py
```
