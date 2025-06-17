One of the key capabilities of Napistu is the ability to merge multiple sources of interactions together into a single consistent pathway. Approaches like this are frequently applied for gene-gene interaction networks by groups like [STRING](https://string-db.org/), [IntAct](www.ebi.ac.uk/intact/home), [YeastNet](https://pubmed.ncbi.nlm.nih.gov/24165882/), and many others. By aggregating related and/or orthogonal hints at a physical (e.g., binding assays), functional (e.g., genetic interactions, coexpression), or mechanistic information (e.g., curation) connections between pairs of genes into a weighted network, interactions which are only hinted at in one source can be bolstered by others. However, this strategy of aggregating multiple sources of information is rarely applied to the sorts of mechanistic pathways that would be found in [BioModels](https://www.ebi.ac.uk/biomodels/). These pathways try to stay true to our knowledge of individual systems complete with an appreciation that genes operate at different levels (DNA, mRNAs/isoforms, proteins, proteoforms) in different cellular compartments, and they shape and are shaped by the chemical environment of the cell (small molecules, drugs, lipids).

By translating .sbml which can represent these details into sbml_dfs which are easier to work with using tools like pandas we can preserve much of the mechanistic accuracy of a .sbml. The benefits of this are being able to more readily extend a qualitative representation of biology into a mechanistic model, and the ability to integrate multimodal, and especially non-genic data through **integrative 'omics**. 

But, the bargain we strike for this biological accuracy is an increased overhead of contending with systematic ontologies, complex data structures, and a broader room for bugs leading to pathological network representations.

This is especially true when we attempt to merge multiple networks into a consensus. To do this we need to identify molecules, compartments, and reactions shared by multiple models so we can de-duplicate redundant information. Other folks, especially [Wolf Liebermeister](https://pubmed.ncbi.nlm.nih.gov/19933161/) have approached this problem at the level of combining .sbml documents and their published papers highlight some of the gotchas in this process. 

In Napistu we've approached this aggregation at the level of sbml_dfs and the resulting approach in `consensus.construct_consensus_model` can integrate 1,000s of distinct .sbml documents into a common model and can be (relatively) easily applied to non-sbml sources of mechanistic information.

Here, we'll provide an overview of the consensus model construction process

## Constructing Consensus Models with Napistu

### Inputs

As we can see from the `concensus.construct_consensus_model`'s formals, it is a relatively simple function in terms of its inputs. It has only two inputs: `sbml_dfs_dict` and `pw_index` which pass in pathway data and metadata respectively.

```python
def construct_consensus_model(
    sbml_dfs_dict: dict[str, sbml.SBML_dfs], pw_index: indices.PWIndex
) -> sbml.SBML_dfs:
```

Since individual `sbml_dfs` are self-sufficient descriptions of a small or large (e.g., genome-scale) pathway the main input for creating a consensus is naturally the sbml_dfs themselves. These are provided as an `sbml_dfs_dict` which is simply a dictionary where keys are unique identifiers for pathways (its "model") and keys are individual `SBML_dfs` objects.

A pathway's unique key is likely either just a number or some cryptic identifier. To include more information about what an individual source pathway additional metadata is passed (e.g., ingestion date, (organismal) species). This information is used to update the `source.Source` objects associated with individual entities to track which models they were derived from.

#### Pathway Index

### `consensus.construct_consensus_model`

The five primary tables of an sbml_dfs model are merged in the following order (you'll see why):

1. compartments
2. (molecular) species
3. compartmentalized species
4. reactions
5. reaction species

In each case, we use consensus.unnest_SBML_df to pluck the same pd.DataFrame out of pathway in the _sbml_dfs_dict_, then we add the "model" to differentiate the sources of each table, and combine them all into a single big pd.DataFrame with a (model, id) multi-index. For the first table we merge, compartments, "id" will be the "c_id" which is its primary key (and hence by definition it is unique).

The goal of processing each now multi-indexed table is the same as well. We are aiming to produce two outputs:

- a pd.DataFrame which is the new entities' table for the consensus SBML_dfs object.
- a pd.Series containing a lookup table from the original (model, id) table to the new ids (which are the same as the index of the new SBML_dfs table).

While this process is the same for all five tables, there are three distinct approaches for identifying "meta" entities which differ in how unique entities are defined.

### Construct "Meta" Entities

The three approaches for identifying distinct "meta" entities and the tables they are used to update are:

- **_identifiers**: _compartments_ and _species_
- **_fk**: _compartmentalized species_ and _reaction species_
- **_members**: _reactions_

#### `consensus.construct_meta_entities_identifiers`

This approach leverages identifiers.Identifiers objects because they store the both the systematic identifiers for an entity (ontology + identifier) and the bqb relationship of an entity to that identifier. We can use these BQB terms to differentiate between molecules with the same "BQB_IS" role and those with "BQB_IS_PART_OF" role, merging the form but preserving the latter as distinct entities (so for instance we wouldn't merge the monomers of a heterodimer).

To actually carryout this merge, we form an edgelist linking individual (model, id) pairs to their identifying systematic identifiers. Then, we form a network from these connections and define the components of each subgraph as a set of (model, ids) and Identifiers which will be turned into a single new entry. This greedy approach works quite well so long as all of the models of interest use the same ontologies-associated with "BQB_IS" and use them in the same ways. If not, there may be no shared identifiers to merge identical entities resulting in little intermingling of model. To the extent that they do not, additional identifiers are best added to models before they are brought to the consensus algorithm. This may involve adding additional identifiers to species, and decreasing the resolution of models that define compartmentalization with extreme precision (maybe esoterically so) so they can be merged with models with a looser view of compartments.

#### `consensus.construct_meta_entities_fk`

Meta entities defined by their `foreign keys` are defined as being the same entry if they have the same foreign keys defining them. In the case of compartmentalized species this means that any initial (model, id) entry which is associated with the same species id (s_id) and compartment id (c_id) after the consensus _identifiers merging (described above) is by definition the same entry. Pyruvate in the cytosol is pyruvate in the cytosol whether it came from model A or model Z. Similarly, reaction species are defined by a unique reaction (r_id) and compartmentalized species (sc_id), though we also maintain one record for each "sbo_term". This allows a molecule to for instance act as both a substrate and activator of a single reaction. 

#### `consensus.construct_meta_entities_members`

Distinct reactions are defined by the molecules that are involved in them combined with some loose notion of their role in the pathway (defined by their stoichiometry). To identify identical reactions, having first build meta sc_ids, we encode each (model, r_id) entry with its `member_string` which collapses all of its (sc_id, stoichiometry) reaction species. The unique member_string's then naturally define the unique reactions. 

_One lingering limitation of this approach is that it would not merge two reactions which were identical besides including different regulators. Ideally we would identify distinct reactions on a subset of sbo_terms (e.g., substrates and products) but then merge modifiers. Still this may result in pathological effects - for example if allosteric regulators are specific to one isoenzyme but not another (e.g., Tyr -| Aro3, Phe -| Aro4). Creating a member_string from distinct substrates, products, and catalysts may be a good middle ground but it would likely results in some duplicate reactions._
