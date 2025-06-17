Napistu's molecular graphs let us answer biological questions using classical approaches in network analysis. This is straight-forward because a `napistu_graph` is really just an `igraph` graph object which we can directly work with as a network. Beyond this, we have built upon these low-level operations with abstractions which translate common biological questions into network-based operations and return outputs which are suitable for downstream analysis.

In this page we'll highlight some of these abstractions, providing both examples of questions that we may address with an approach as well as an overview of its key algorithms.

## Shortest Paths

*Could X regulate Y? If so, then how?*

This is a pretty straight-forward operation on a graph since we are trying to just solve a weighted shortest-paths problem. 

## Mechanism Matching

*Which Xs could regulate Ys? If so, then how?*

This question is very similar to the shortest-paths formulation but it is really just applying the question at scale. The mechanism matching abstraction provides a means of comparing an edgelist of upstream-downstream pairs to evaluate which matches are supported either as `direct` or `indirect` regulatory interactions. Direct relationships may be a TF binding to a target gene findings which can be trivially found from the `reaction_species` of individual reactions. Indirect relationships in contrast involve solving a bunch of shortest paths problems. We could do this through repeated application of the shortest paths approaches but it would be quite slow. Instead, we can pre-calculate which molecules are connected in less than N steps (i.e., entries with a non-zero connection when we raise the adjacency matrix to the Nth power), or with a path weight less than X, and only look at these entries.

## Neighborhoods

*What are X's closest relatives? What are its main regulators? What are its primary targets*

The neighborhood approaches look for the molecules most closely connected to a focal node and filters to these nodes to induce a subgraph which will only retain edges connecting neighbors and/or the focal node. 

These could be those that are:
- `upstream`: The N molecules with the smallest path weight treating the focal node as a destination.
- `downstream`: The N molecules with the smallest path weight treating the focal node as the source.
- `bowtie`: Union of a `upstream` and `downstream` networks. 

When using an undirected graph, the downstream option is selected since there is no way to differentiate a focal node's regulators and downstream effects.

To create these neighborhoods, we identify the *K* neighbors with the lowest path weight (sum of edge weights in a weighted network; # of edges in an unweighted one) by solving the weighted shortest paths problems for all compartmentalized species nodes. (When there are ties we retain all species with a score which would put them in the top *K* so their may be more than *K* entries especially if edge weights are not used. We then identify reactions interconnecting these neighbors (we don't do this in the initial search to speed things up). Next, we create an induced subgraph where the vertices are the focal node, its molecular neighbors, and reactions interconnecting them, while the only edges retained are those connecting pairs of the aforementioned vertices.

## Network Propagation

*What pathways connect a set of genes or metabolites?*

Here, the general problem statement is that we have some signals associated with multiple vertices in our network. These could be a discrete values such as whether a vertices are hits in a screen, or numeric measures such as the significance in a differential expression analysis (e.g., -log10-pvalue). To interpret these signals we want to connect them into interpretable circuits. To do this, we can use network propagation approaches to smooth signals across a network. The primary algorithm Napistu leverages for this purpose is Personalized PageRank (PPR).

The original PageRank algorithm developed by Larry Page and Sergey Brin was the first innovation enabling Google's success in web search (and ultimately leading to its sister companies like Calico :) PageRank used the patterns of how websites linked to one another to identify sites which were the most highly referenced by other sites. To do this we can choose an arbitrary vertex, randomly walk on the directed graph to its neighbors, and with some probability in each step we cease the walk and reinitialize the walk at another random vertex. Repeating this many times highlights the vertices which are frequently visited. In practices, this intuition is implemented as an algorithm which is blindingly fast and implemented in all standard graph libraries so it can be applied to arbitrary graphs. If we were to apply PageRank to molecular networks then the vertices that we'd identify would tend to be those which are hubs interconnecting many processes (e.g., p53).

But, if we are interested in the vertices which interconnect just a subset of vertices then we can *personalize* the network by changing the vertices that are visiting during a random reset. In this variant of PageRank, PPR, we provide a probability mass function (PMF) describing the reset probabilities of each vertex. By customizing the PMF we can tailor the PPR algorithm to identify common patterns across biological signals. For example, if we wanted to interpret common patterns across 100 genes impacted by a CRISPR screen we could set the reset probability of these genes' vertices as 1/100, while all other vertices would have a reset probability of zero.

This blog by [Stefan Weigert](https://www.r-bloggers.com/2014/04/from-random-walks-to-personalized-pagerank/) does a nice job of discussing the math and intuition behind PPR. Though, I feel like this gif already goes a long way in showing how information propagates from a set of vertices (one in this case) to its neighbors:

![personalized pagerank gif](https://1.bp.blogspot.com/-5DGkqiLF87U/Uzqm0Vah16I/AAAAAAAABIE/aPgVRreUvts/s1600/g4.gif)
