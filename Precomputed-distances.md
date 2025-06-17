Many of the network-based methods in Napistu can benefit from precomputing the distances between pairs of molecular species.

This is generally beneficial because when you are interested in finding the distance between any given pair of species, A->B, using an approach like [Dijkstra's algorithm]( https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) you are effectively finding the paths between lots of other nodes along the way.

Taking advantage of this idea, approach like `igraph.distances` can calculate distances between many pairs of vertices in one function call.

If we precompute distances between A and B then we can just refer back to those shortest path lengths and distances (sum of edge weights).

Just referring to this table we can find how close two vertices are. But this approach doesn't store the paths between these vertices. To get this information, we can first filter to a subset of species which could be on the path from A -> B. If A -> B's shortest path is length 5. And, A -> C's shortest path is length 7 then you don't need to traverse through C to reach B. With this logic we can filter to an induced subgraph which includes A, B, and possible mediating species. Then we can traverse this smaller graph much quicker than the full graph to find the actual intermediate species.

One additional hiccup is that Napistu graphs generally include nodes from reaction in addition to molecules (note that we don't include nodes for 'interaction' edges). There are two reasons for this. First, we are generally interested in a path from molecule A to molecule B so paths should terminate on molecules. Second, only looking at paths between pairs of species provides a natural bound in the number of interactions you need to store. If there are 50K molecules in a network (say 20K genes, 20K complexes, and 10K metabolites) then there could be 2.5B connections among them. If you start increasing this number by a factor of 2+ then we could quickly move into territory that is pretty dicey memory-wise. Luckily, we don't really need this information. Since reactions do no directly connect to other reactions, we can add reaction vertices to the A->B candidate path subgraph by just filtering to reaction vertices which neighbor 2+ of the A->B candidate molecules. With the set of vertices which are nearer to A than B, and the reactions which involve them, we can in-turn filter to graph edges which involve just these molecule and reaction species.

This algorithm is kind of funky but shortest paths and neighborhood approach using this approach generate equivalent results to when we ignore precomputed distances (and there are tests in place to verify this). 

To learn more look at `napistu.network.precompute.py`.
