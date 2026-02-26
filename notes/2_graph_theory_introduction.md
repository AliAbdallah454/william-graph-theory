### Types of graphs
- Undirected graphs
- Directed graphs
- Weighted graphs (directed and un-directed)

### Special graphs
- Trees: undirected graph with no cycles
- Rooted Tree: rooted tree has a designated _root node_
	- edges points away root -> arborescence (more common)
	- edges points toward root -> anti-arborescence

- DAGs (directed with no cycles _ represent structure with dependencies _ they have some cool algorithms:
	- topological order

- Bipartite graphs: its verticies splits into 2 independent groups -> no odd lenght cycles and its 2 colorable (plays a huge role in network flow)

- Complete Graphs: there is a unique edge between every pair of nodes (denoted by $K_n$, $n$ is number of nodes) its the worst graph to work on computationally

### Representing Graphs
- Adjacency Matrix mij represents the weight from going from i to j	-pros:
	- space efficient 
	- weight lookups is $O(1)$
     -cons:
	- requires $O(V^2)$ space
	- requires $O(V^2)$ to iterate over it

- Adjacency List: map from nodes to lists of edges
	- C -> `[(A,4), (B,2)]`
	- pros
		-great for sparse graphs
		-efficient iteration $O(\deg(u))$
	- cons
		- less space efficient on dense graphs
		- take $O(\deg(u))$ to access weights (if neighbours are no indexed)

- Edge List: its a list of edges -> `[(C,A,4), (A,C,1), ...]`
	- pros
		- good for sparse graphs
		- iteration is good
	- cons
		- $O(E)$ to access weights
		- can run into memory issues on large graphs
