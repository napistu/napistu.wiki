SBML_dfs encode the underlying components and interactions in a molecular pathway but since they are relational database they are a poor data structure for exploring connections between molecules which participate in different reactions. Molecules (genes, proteins, small molecules, drugs) may be "nearby" each other by virtue of their interaction with similar molecules but this proximity is obscured without proper approaches to survey the web of molecular interactions. The key to efficiently exploring relations on this web is treating pathways as graphical networks. In Napistu, we do this by first translating a `sbml_dfs` object into a `napistu_graph` which is really just an `igraph` network with some required edge and vertex attributes.

[Exploring Molecular Relationships as Networks](https://github.com/napistu/napistu/wiki/Exploring-Molecular-Relationships-as-Networks) provides an overview for how a `napistu_graph` can be used within Napistu. Here, we will focus on the process of translating an `sbml_dfs` object into a `napistu_graph`.

## Creating a Napistu Graph

An sbml_dfs object can be translated into a napistu_graph using `network.process_napistu_graph`:

```python
network.process_napistu_graph(
    sbml_dfs: sbml.SBML_dfs,
    reaction_graph_attrs: dict = dict(),
    directed: bool = True,
    graph_type: str = "bipartite",
    weighting_strategy: str = "unweighted",
    verbose: bool = False,
) -> ig.Graph:
```

This function primarily carries out two steps:

1. It first calls `network.igraph_network` to define the edges (links as reaction species) interconnecting vertices (compartmentalized species and reactions), and then turns variables from the `sbml_dfs` object as attributes of igraph vertices and edges.

```python
napistu_graph = network.igraph_network(
    sbml_dfs,
    reaction_graph_attrs,
    directed=directed,
    graph_type=graph_type
)
```

2. Weights are then added to the network with `network.add_graph_weights`.

```python
weighted_napistu_graph = network.add_graph_weights(
    napistu_graph=napistu_graph,
    reaction_attrs=reaction_attrs,
    weighting_strategy=weighting_strategy
)
```

The parameters for these reactions are useful for understanding the underlying algorithms and the different flavors of networks that can be constructed:

- `reaction_graph_attrs`: this optional dictionary can be used to specify quantitative variables in the sbml_dfs' `reactions_data` that should be added as edge attributes. This is particularly useful for using "belief" for individual network sources and edge weights that can favor the usage over high-confidence over dubious interactions.
- `directed`: One of the benefits of using mechanistic sources like Reactome and TRRUST is that reaction_species implicitly define regulators which are "upstream" of molecules that they can modulate. If directed is True then his asymmetry will be preserved for reactions where `is_reversible = False`.
- `graph_type`: This defines the algorithm to use when translating the molecular relationships in the `sbml_dfs` into edges which dictate the topology of the network.
- `weighting_strategy`: This defines how to approach weighting a network given that edges may be from different sources with distinct attributes.

## Understanding `network.igraph_network`

The primary steps in creating an unweighted igraph network from a `sbml_dfs` object in `network.igraph_network` are:

1. Use one of the "graph_type" algorithm to translate `sbml_dfs` into an edgelist.
2. use `network._augment_network_edges` to add reversibility and other metadata (e.g., attributes defined in _reaction_graph_attrs_) to the graph.
3. If a directed network is desired, reverse edges using `network._reverse_network_edges` so that reversible edges are present in both a 'forward' and 'reverse' direction.
4. De-duplicate edges with the same (from, to) pairs.
5. Export results as an igraph `Graph` object.

Most of these steps are relatively straightforward, but I'll further elaborate on the two existing "graph_type" algorithms because they have a major impact on subsequent applications, and because one of the algorithms (the regulatory graph representation) is a Calico innovation.

### Graph Types

Translating reactions into edges in a graph proceeds on a reaction-by-reaction basis and essentially involves translating the role of molecular species in a reaction (governed by their SBO term) into relationships between molecular species (and generally a vertex for the reaction itself) as directed edges a graph.

Its helpful to also call out that their are essentially two separate conventions for describing reactions:

- **Mechanistic** reactions: the goal here is to capture the underlying mechanism of a reaction through transformation of molecules mediated by catalysts and regulators. Reaction species can have a variety of roles and stoichiometry can describe molecules' consumption and production. 

- **Interaction** reactions: these reactions always involve exactly two molecular species and can capture protein-protein, genetic, or any other form of undirected interaction.

<img src="https://github.com/user-attachments/assets/587c1395-a795-481f-98e9-a97b85fdee75" width="300">

While, mechanistic reaction's translation into a graph depends on the exact `graph_type`, interactions are always translated into edges in the same way - two molecules (e.g., M1 and M2) are directly linked (without including a reaction vertex). For an undirected graph, a single edge is created (M1 - M2), while a directed graph encodes interactions with two edges one pointing from M1 -> M2 and another pointing from M2 -> M1. (The reason we drop the reaction vertex for interactions is because it greatly shrinks the number of vertices in a final graph thereby both improving the legibility of visualizations and speeding up network-based search and layout methods.)

#### Bipartite

We generally treat genome-scale metabolic models as bipartite graphs where metabolites are connected to reactions and reactions are connected by metabolites but metabolites are not directly connected to other metabolites and reactions are not directly connected to other reactions. (Note, that this convention will be violated if their are "interaction" reactions in the graph since they directly connect pairs of molecules to one another.)

We can translate a reaction specification into a bipartite graph by creating edges between reaction species and reactions as follows: 

<img src="https://github.com/user-attachments/assets/3978d27d-73e4-4b5b-b593-0020b51a1835" width="300">

#### Hierarchical Networks

The idea behind hierarchical networks is that there are some roles in a reaction which are above others in the chain of causality. The reason for this will be made clear when discussing the `regulatory` graph_type which is the most appropriate graph_type for representing regulatory relationships and the flow of information on a graph. But, there are other cases where a different hierarchy than the one presented in the regulatory graph may be appropriate (right now just the `surrogate` layout). In either case, a network is created with a specified hierarchy but the actual algorithmic implementation of how the levels of a hierarchy are translated into edges in a graph is shared across all hierarchical networks.

##### Regulatory

One problem with the `bipartite` graph described above is that activator, inhibitors, enzymes (i.e., catalysts), and substrates are all upstream of reactions but they are otherwise unconnected from each other. If we were using a directed network there would be no connection between an allosteric activator and the enzyme that it activates. The regulatory network addresses this failure of the bipartite network by regulators above catalysts and catalysts above substrates. If there are multiple molecules at a given level then they are the daughters of all of the molecules a level above them in the hierarchy, and the mothers of those a level below them in the hierarchy. If some levels in the hierarchy are missing (e.g., if there is no substrates) then that level of the hierarchy is excluded and connections are made between adjacent layers which are defined for the reaction.

<img src="https://github.com/user-attachments/assets/2574eca5-21f6-4639-bdb3-71cb594e4293" width="300">

##### Surrogate

The surrogate layout is very similar to the hierarchical layout but substrates swapped with catalysts in the network layout. This doesn't make sense from a regulatory perspective; substrates are not modifying their enzyme. But, from a network layout perspective it may make sense.

<img src="https://github.com/user-attachments/assets/3455ffbe-157c-496b-aca8-5f90719363f7" width="300">

## Adding quantitative information

To create and effectively use graphs we often need to association various quantitative attributes with species and/or reactions.

Reaction attributes allow us to store information about individual interactions which may relate to their function (e.g., estimated metabolic fluxes), their plausibility (e.g., STRING belief weights), or any other property (e.g., whether a genetic perturbation in IDEA is thought to be direct or indirect).

Species attributes allow us to connect gene-, metabolite-, or drug-level results to our pathway so that this information can be propagated to the vertices of a graph enable applications like [network propagation](https://github.com/napistu/napistu/wiki/Exploring-Molecular-Relationships-as-Networks#network-propagation).

### Creating a weighted network

Understanding network.add_graph_weights


### Adding vertex weights

To interpret data using network representations we need to mount our high-dimensional data onto a network. In Napistu, we approach this use case by first adding species- and/or reaction-level information to an `sbml_dfs` object by matching the systematic identifiers of a source dataset to the species and/or reaction systematic identifiers in our network.
