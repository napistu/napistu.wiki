SBML DFs are an in-memory relational database inspired by the [SBML data model](https://github.com/napistu/napistu/wiki/SBML). We created this format for several reasons:

- So we could work with pathway representations from different sources:
    - Different types of SBMLs encode the model, especially systematic identifiers, in different ways.
    - Include non-SBML molecular interactions which are frequently included as a simple edgelist rather than as a .sbml (e.g., by STRING).
- We're data scientists! As data scientists we <3 tables! Working with the languages (python & R), packages (pandas) and approaches (joins) which are central to our data-modality agnostic world view helps with our efficiency as scientific developers.
- Napistu is optimized for getting to the **best** answer over using **fast** heuristics. Many of the operations in Napistu involve the entire pathway database and inferences which boil down to massive join operations. These are efficiently handled by tables and could be scaled even further if we ended up performing these inferences in something like BigQuery.
- Network-based operations can be applied by translating the SBML DFs pathway representation into a Napistu Graph (which is essentially just an _igraph_ object).

## SBML DFs' Structure

The core SBML DFs data representation involves five tables linked by with primary key - foreign key relationships.

- **Compartments**: One row per distinct compartment (e.g., cytosol, nucleoplasm). SBML DFs are agnostic to the nomenclature and resolution at which compartments are defined. This resolution is defined by the upstream models. This resolution is important for comparing models [Schulz et al. 2006](https://pubmed.ncbi.nlm.nih.gov/17503356/). See [why do we care about compartmentalization](https://github.com/napistu/napistu/wiki/SBML-DFs#faq) for a discussion of the value of compartments and when we can ignore them.
- **Species**: One row per distinct molecular species. As for compartments, SBML DFs are agnostic to what types of molecules/genes/proteins/proteoforms are in a pathway. Many models, e.g., Reactome, will include molecular species which are small molecules (e.g., ATP), a gene locus (e.g., BRCA2 locus), a transcript (e.g., BRCA2 mRNA), a protein (e.g., BRCA2 protein), complexes, and modified proteins, drugs, ...
- **Compartmentalized Species**: One row for each _compartment_ where a _species_ exists.
- **Reactions**: One row per distinct reaction [defined by reaction species].
- **Reaction Species**: One row for each _compartmentalized species_ acting in a given _reaction_ with a specific role. The inclusion of roles based on the [SBO  Ontology](https://github.com/EBI-BioModels/SBO) allows a molecule to for instance act as both a product and allosteric inhibitor of a reaction. The roles we are working with (defined in constants.py) are:
    - *substrate*: consumed molecules with stoichiometry < 0
    - *products*: produced molecules with stoichiometry > 0
    - *catalysts*: generally enzymes
    - *modifiers*: stimulators or inhibitors
    - *stimulators*: i.e., activators
    - *inhibitors*: (un/non)competitive inhibitors
    - *modified*: qualitative modification of a molecule
    - *interactors*: generally used for genetic, protein, and other "undirected" associations between pairs of molecules.
- **Species Data**: An optional dictionary containing a set of tables with molecular species-specific quantitative attributes.
- **Reactions Data**: An optional dictionary containing a set of tables with reaction-specific quantitative attributes.

<img alt="SBML DFS ER diagram" src="https://github.com/user-attachments/assets/44708905-8e45-4b3b-8071-c7896ae54f3b" />

### Identifiers

Each _compartment_, _species_, and _reactions_ entity includes an **Identifier** object which summarizes its' systematic identifiers. An Identifier's object core attribute is **ids** which is a list of dicts. Each dict represents a single identifier with the following key-value pairs:

- **ontology**: systematic ontology
- **identifier**: systematic identifier within _ontology_
- **url** (optional): url of a reference page (this is often the source of the ontology/identifier parsing when ids come from .sbml)
- **bqb** (optional): [bio-qualifier](http://biomodels.net/biology-qualifiers) following the conventions in [sbml's RDF](https://sbmlutils.readthedocs.io/en/latest/notebooks/sbml_annotator.html). These are internally defined in constants.py.

Note that neither _compartmentalized species_ nor _reaction species_ contain Identifiers. This maintains consistency across all version of the same entity (for example, a protein acting in different compartment would always contain the same genic identifiers).

### Sources

Source objects tract where an annotation comes from. This attribute isn't particularly important for an `SBML_dfs` object read directly from a single source (e.g., a .sbml file) and indeed these attributes are initialized as empty source objects.

But, these objects become important when building consensus pathways. This process aims create the union of molecular species, compartments, and reactions across a sett of pathways. When entities are merged their primary key will need to change. Source objects tract the transformation of these keys by defining what an entity was called in all "parent" models.

TO DO: flesh out source merging either here or in consensus model section

## Creating SBML DFs

SBML DFs can either be created directly by parsing a .sbml file or they can be created from a set of relational tables.

### From an sbml file

The default method for initializing an SBML_dfs object is using a SBML object (https://github.com/napistu/napistu/wiki/SBML) which is just a path to the sbml plus some additional validation.

```python
from napistu.ingestion import sbml

sbml_model = sbml.SBML(SBML_PATH)
sbml_dfs = sbml.SBML_dfs(sbml_model)
```

#### How does this work?

When created from a .sbml most of the heavy lifting is done by `sbml_df_from_sbml`. This primarily involves iterating through compartments, molecules, and reactions entry-by-entry and extracting attributes of interest.

Since systematic identifiers are particularly important for our purposes of aggregating mechanisms and linking mechanisms to high-dimensional data, we moved away from the uri-centric RDF (resource document format?) annotations in sbml's controlled vocabulary annotations since different uris may correspond to the same annotation (e.g., a chebi identifier could link directly to chebi or to a identifiers.org page). Instead, we format these RDF:CV objects as Identifiers objects using `identifiers.cv_to_Identifiers`. As new identifiers emerge the parsers of uris -> ontology + identifier will need to be extended: `format_uri_url`.

.sbml models generally define molecules acting at the level of _compartmentalized species_ while _species_ themselves are not directly defined. We identify the distinct species by merging them based on shared identifying identifiers (based on bioqualifier (BQB)) using the `reduce_to_consensus_ids`. This network-based approach is one of the key algorithms underlying our approach to merge pathways into a consensus.

### From an edgelist

SBML_dfs objects can be created directly from interaction edgelists using the `sbml_dfs_from_edgelist()` function, which provides a user-friendly interface for converting simple interaction datasets into the full SBML_dfs format. As the name suggests, this approach is designed for pairwise interactions with two participants, such as protein-protein interactions, kinase-target relationships, or transcription factor-gene regulation.

#### Basic Usage

```python
from napistu.sbml_dfs_core import sbml_dfs_from_edgelist

sbml_dfs = sbml_dfs_from_edgelist(
    interaction_edgelist=interaction_df,
    species_df=species_df,
    compartments_df=compartments_df
)
```

#### Required Input Formats

**Interaction Edgelist:** Contains molecular interactions with required columns:
- `upstream_name`, `downstream_name`: Species names (must match `s_name` in species_df)
- `r_name`: Reaction/interaction name
- Optional: `upstream_compartment`, `downstream_compartment`, `sbo_term_upstream`, `r_isreversible`, `r_Identifiers`

**Species Table:** Defines molecular species:
- `s_name`: Species name
- `s_Identifiers`: Identifier objects for systematic identifiers

**Compartments Table:** Defines cellular compartments:
- `c_name`: Compartment name (must match compartment columns in edgelist)
- `c_Identifiers`: Optional identifier objects

#### Default Values

The function provides sensible defaults for missing interaction columns:
- Compartments default to `'cellular_component'`
- SBO terms default to `'modifier'` (upstream) and `'modified'` (downstream)
- Stoichiometry defaults to `0` (regulatory interactions)
- Reactions default to irreversible (`False`)

Custom defaults can be provided via the `interaction_edgelist_defaults` parameter.

#### Key Features

- **Systematic Identifiers:** Include Identifier objects in species and compartment tables for cross-referencing
- **Data Preservation:** Use `keep_species_data` and `keep_reactions_data` to preserve additional columns as species_data/reactions_data
- **SBO Terms:** Use string names like `'modifier'`, `'substrate'`, `'product'`, `'catalyst'`, `'stimulator'`, `'inhibitor'`
- **Validation:** Automatic validation and error checking of the resulting SBML_dfs structure

This approach handles all the complex table relationships automatically while providing a much simpler interface than manually constructing SBML_dfs tables.

## FAQ

*Why do we care about compartmentalization?*

Napistu aims to stay true to the mechanisms underlying cellular physiology by appropriately representing cells' molecular players and their interactions. If we have done this then links on the network should represent viable regulatory routes. For example, we could compose edges A -> B, B -> C, and C -> D into a mechanism by which A could regulate D. 

This logic breaks down though when the interactions A -> B, B -> C, and C -> D all exist but not in the same location due to differences localization (either sub-cellular or due to tissue/cell-type specific expression).

By allowing for compartmentalization we can represent multiple spatial scales and how they interact. When this is not valuable, we can just ignore compartmentalization by setting a single compartment for all molecular species (in this case we use [cellular component](https://www.informatics.jax.org/vocab/gene_ontology/GO:0005575), the parent category of the GO CC ontology).

