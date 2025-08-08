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

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#4a4a4a', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#4a4a4a', 'clusterBkg':'#e0e0e0', 'clusterBorder':'#999999'}}}%%
graph LR
    %% Left: Reactant
    A1[Reactant]
    
    %% Center: Reaction
    B1[Reaction]
    
    %% Right: Products
    C1[Product]
    C2[Modified]
    
    %% Top regulatory elements in a subgraph
    subgraph "Regulators"
        T1[Catalyst]
        T2[Inhibitor]
        T3[Modifier]
        T4[Stimulator]
    end
    
    %% Bottom: Interactor pair
    D1[Interactor]
    D2[Interactor]
    
    %% Main flow: left to right
    A1 --> B1
    B1 --> C1
    B1 --> C2
    
    %% Regulatory elements pointing to reaction
    T1 --> B1
    T2 --> B1
    T3 --> B1
    T4 --> B1
    
    %% Interactor-Interactor connection (undirected)
    D1 <--> D2
```

While, mechanistic reaction's translation into a graph depends on the exact `graph_type`, interactions are always translated into edges in the same way - two molecules (e.g., M1 and M2) are directly linked (without including a reaction vertex). For an undirected graph, a single edge is created (M1 - M2), while a directed graph encodes interactions with two edges one pointing from M1 -> M2 and another pointing from M2 -> M1. (The reason we drop the reaction vertex for interactions is because it greatly shrinks the number of vertices in a final graph thereby both improving the legibility of visualizations and speeding up network-based search and layout methods.)

#### Bipartite

We generally treat genome-scale metabolic models as bipartite graphs where metabolites are connected to reactions and reactions are connected by metabolites but metabolites are not directly connected to other metabolites and reactions are not directly connected to other reactions. (Note, that this convention will be violated if their are "interaction" reactions in the graph since they directly connect pairs of molecules to one another.)

We can translate a reaction specification into a bipartite graph by creating edges between reaction species and reactions as follows: 

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#4a4a4a', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#4a4a4a'}}}%%
graph LR
    %% Layer 1: Input roles
    A1[Catalyst]
    A2[Inhibitor]
    A3[Interactor]
    A4[Modifier]
    A5[Reactant]
    A6[Stimulator]
    
    %% Layer 2: Reaction
    B1[Reaction]
    
    %% Layer 3: Output roles
    C1[Modified]
    C2[Product]
    
    %% Layer 4: Interactor-Interactor connections
    D1[Interactor]
    D2[Interactor]
    
    %% Full connections from Layer 1 to Layer 2
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
    A6 --> B1
    
    %% Full connections from Layer 2 to Layer 3
    B1 --> C1
    B1 --> C2
    
    %% Interactor-Interactor connection (undirected)
    D1 <--> D2
```

#### Hierarchical Networks

The idea behind hierarchical networks is that there are some roles in a reaction which are above others in the chain of causality. The reason for this will be made clear when discussing the `regulatory` graph_type which is the most appropriate graph_type for representing regulatory relationships and the flow of information on a graph. But, there are other cases where a different hierarchy than the one presented in the regulatory graph may be appropriate (right now just the `surrogate` layout). In either case, a network is created with a specified hierarchy but the actual algorithmic implementation of how the levels of a hierarchy are translated into edges in a graph is shared across all hierarchical networks.

##### Regulatory

One problem with the `bipartite` graph described above is that activator, inhibitors, enzymes (i.e., catalysts), and substrates are all upstream of reactions but they are otherwise unconnected from each other. If we were using a directed network there would be no connection between an allosteric activator and the enzyme that it activates. The regulatory network addresses this failure of the bipartite network by regulators above catalysts and catalysts above substrates. If there are multiple molecules at a given level then they are the daughters of all of the molecules a level above them in the hierarchy, and the mothers of those a level below them in the hierarchy. If some levels in the hierarchy are missing (e.g., if there is no substrates) then that level of the hierarchy is excluded and connections are made between adjacent layers which are defined for the reaction.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#4a4a4a', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#4a4a4a'}}}%%
graph LR
    %% Layer 1: Regulatory elements
    A1[Inhibitor]
    A2[Modifier]
    A3[Stimulator]
    
    %% Layer 2: Catalysts
    B1[Catalyst]
    
    %% Layer 3: Reactants and Interactors
    C1[Interactor]
    C2[Reactant]
    
    %% Layer 4: Reaction
    D1[Reaction]
    
    %% Layer 5: Products
    E1[Modified]
    E2[Product]
    
    %% Layer 6: Interactor-Interactor connections
    F1[Interactor]
    F2[Interactor]
    
    %% Full connections from Layer 1 to Layer 2
    A1 --> B1
    A2 --> B1
    A3 --> B1
    
    %% Full connections from Layer 2 to Layer 3
    B1 --> C1
    B1 --> C2
    
    %% Full connections from Layer 3 to Layer 4
    C1 --> D1
    C2 --> D1

    %% Full connections from Layer 4 to Layer 5
    D1 --> E1
    D1 --> E2
    
    %% Interactor-Interactor connection (undirected)
    F1 <--> F2
```

##### Surrogate

The surrogate layout is very similar to the hierarchical layout but substrates swapped with catalysts in the network layout. This doesn't make sense from a regulatory perspective; substrates are not modifying their enzyme. But, from a network layout perspective it may make sense.

```mermaid
%%{init: {'theme':'base', 'themeVariables': {'primaryColor':'#4a4a4a', 'primaryTextColor':'#ffffff', 'primaryBorderColor':'#4a4a4a'}}}%%
graph LR
    %% Layer 1: Regulatory elements
    A1[Inhibitor]
    A2[Modifier]
    A3[Stimulator]
    
    %% Layer 2: Reactants and Interactors
    B1[Interactor]
    B2[Reactant]
    
    %% Layer 3: Catalysts
    C1[Catalyst]
    
    %% Layer 4: Reaction
    D1[Reaction]
    
    %% Layer 5: Products
    E1[Modified]
    E2[Product]
    
    %% Layer 6: Interactor-Interactor connections
    F1[Interactor]
    F2[Interactor]
    
    %% Full connections from Layer 1 to Layer 2
    A1 --> B1
    A1 --> B2
    A2 --> B1
    A2 --> B2
    A3 --> B1
    A3 --> B2
    
    %% Full connections from Layer 2 to Layer 3
    B1 --> C1
    B2 --> C1
    
    %% Full connections from Layer 3 to Layer 4
    C1 --> D1
    
    %% Full connections from Layer 4 to Layer 5
    D1 --> E1
    D1 --> E2
    
    %% Interactor-Interactor connection (undirected)
    F1 <--> F2
```

## Adding quantitative information

To create and effectively use graphs we often need to association various quantitative attributes with species and/or reactions.

Reaction attributes allow us to store information about individual interactions which may relate to their function (e.g., estimated metabolic fluxes), their plausibility (e.g., STRING belief weights), or any other property (e.g., whether a genetic perturbation in IDEA is thought to be direct or indirect).

Species attributes allow us to connect gene-, metabolite-, or drug-level results to our pathway so that this information can be propagated to the vertices of a graph enable applications like [network propagation](https://github.com/napistu/napistu/wiki/Exploring-Molecular-Relationships-as-Networks#network-propagation).

### Creating a weighted network

Understanding network.add_graph_weights


### Adding vertex weights

To interpret data using network representations we need to mount our high-dimensional data onto a network. In Napistu, we approach this use case by first adding species- and/or reaction-level information to an `sbml_dfs` object by matching the systematic identifiers of a source dataset to the species and/or reaction systematic identifiers in our network.
