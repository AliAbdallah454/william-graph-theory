## Common Graph Theory Problems

### Shortest path problem

**Algorithms**:
- BFS
- Dijkstra's
- Bellman-Ford
- Floyd-Warshall
- A*

### Connectivity

is there a path between A and B?

Typical solution uses union find data structure or any search algo (DFS ...)

### Negative cycle

cycle that sums to a negative number (-ve cost)

**Algorithms**:
- Bellman-Ford
- Floyd-Warshall

### Strongly connected components

SCCs are self-contained cycles in a directed graph, every vertex in a cycle should be able to reach every other vertex in the cycle

**Algorithms**:
- Tarjan's
- Kosaraju's

### Traveling Salesman Problem (TSP, its NP hard)

**Algorithms**:
- Held-Karp
- branch and bound
- other approximation algorithms (ant colony optimization)

### Bridges

bridges are edges that if removed increase the number of connected components in a graph (connected components can be though of a part of the graph)

### Articulation points

**nodes** that if removed increase the number of connected components 

### Minimum Spanning Tree (MST)

Spans the graph at a minimum cost, some algorithms depend on an approximation of the MST

**Algorithms:**
- Kruskal's
- Prim's
- Boruvka's

### Network flow: max flow

finding max flow through a **flow network** (edges are capacities here)

we assume infinite sources and see whats the max we can flow through the network (it can help us identify bottle necks)

**Algorithms**:
- Ford-Fulkerson
- Edmonds-Karp
- Dinic's
