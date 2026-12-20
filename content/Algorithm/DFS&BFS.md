---
title: DFS & BFS
publish: true
date created: 2026-05-17
flashcards:
  q-euw7: { nid: 1797765441475, hash: y9zj7t2u, sync: 8b8z2fez }
  q-9jvt: { nid: 1797765441538, hash: ekhc9n72, sync: fceuwcpw }
  q-weu6: { nid: 1797765441607, hash: dnx23n58, sync: 8yphmyqa }
---
## BFS (Breadth-First Search) #card
BFS is a method for graphing data, search trees, and traversing structures. The method visits & marks all critical nodes in a network in an exact breadthwise manner. This algorithm chooses a single node (the beginning or origin point) in a network and visits all nodes near the chosen node. After visiting and marking the beginning node, the algorithm goes on to the next uninhabited nodes it analyses them. All nodes are indicated once they have been visited. These cycles continue until all nodes in the graph have been visited and marked correctly. BFS is an abbreviation for Breadth-first search. (breadth = width)
^q-euw7


## DFS (Depth-First Search) #card
DFS is a depth-first search strategy that may be used to locate or explore graphs or trees. Before backtracking, the algorithm begins at the tree’s root and explores each path. When an iteration reaches a dead end, a stack information structure is utilised to remember, identify the next vertex, and begin a search. DFS’s complete form is a depth-first search.
^q-9jvt


## BFS vs. DFS #card
BFS (Breadth-first search) is a network search method that investigates all surrounding nodes after starting at the root node. DFS (Depth initial search) is an algorithm that starts with the first node in the network and continues to explore until it discovers the desired node or even a node with no children. As a result, the major contrast between BFS and DFS is this.
- DFS (Depth First Search) makes use of the Stack data structure.
- BFS (Breadth First Search) finds the shortest path using the Queue data structure.

![](/images/DFS&BFS.png)

---

[[Data-Structure]]
[[Algorithm]]
^q-weu6
# [Source](https://unacademy.com/content/gate-cse-it/difference-between-bfs-and-dfs/#:~:text=BFS%20(Breadth%2Dfirst%20search),a%20node%20with%20no%20children.)
[[Backtracking]]
