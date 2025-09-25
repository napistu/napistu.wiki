# Data Sources

This page summarizes the existing data sources which are supported by Napistu with downloaders and approaches for formatting inputs as [SBML_dfs](https://github.com/napistu/napistu/wiki/SBML-DFs). For each data source we'll provide:
- an overview of the database
- a summary of its formats and how the format(s) are used in Napistu
- which species are directly supported (without orthologue matching)
- database update frequency and how to translate the database into an SBML_dfs for first-time or new releases.

## Multi-Species

### [Reactome](https://reactome.org/what-is-reactome)

**Overview:** "Reactome is an open-source, open access, manually curated and peer-reviewed pathway database. Our goal is to provide intuitive bioinformatics tools for the visualization, interpretation and analysis of pathway knowledge to support basic and clinical research, genome analysis, modeling, systems biology and education."

Because Reactome is focused on capturing our understanding of human cellular physiology and is supported by rigorous curation it can be treated as "gold-standard" for "known" regulation in humans. Its major downsides are that while most of the regulation occurring in Reactome is likely real (low # of false-positives) it is missing lots of physiologically significant regulation (lots of false-negatives). Another major issue is that its human-centric focus fails to capture non-human-specific biology. (e.g., mouse-specific proteins and pathways would not be present in Reactome.)

**Formats used in Napistu:** Reactome's results are shared in multiple formats with the major data sources being pathway-level .sbml (and .sbgn files) and a Reactome-wide Neo4j database. Napistu primarily uses SBML files from Reactome's pathway downloads.

**Supported species:** Multi-species support, primarily human-centered but includes orthologous pathways for other model organisms including mouse, rat, and other vertebrates.

**Update frequency:** Reactome typically releases updates quarterly (every 3 months).

**Translation to SBML_dfs:** Use `napistu.ingestion.reactome.construct_reactome_consensus()` which:
- Takes a pathway index (PWIndex) as input
- Optionally filters by species
- Constructs a consensus model by merging pathway-level SBML files
- Supports output directory caching for large downloads
- Can operate in strict mode (throws exceptions on errors) or permissive mode (warnings only)

### GEMs (genome-scale metabolic models)

**Overview:** Genome-scale metabolic models (GEMs) are mathematical representations of an organism's complete metabolic network, reconstructed from genomic, biochemical, and physiological data. These models capture the stoichiometric relationships between metabolites and the enzymatic reactions that interconvert them.

**Formats used in Napistu:** GEMs are typically distributed in SBML format, which Napistu can directly import through its SBML ingestion pipeline. Models from repositories like BiGG Models are supported.

**Supported species:** Species-dependent on the specific GEM repository. BiGG Models supports dozens of organisms from bacteria to humans.

**Update frequency:** Varies by model and repository. BiGG Models are updated irregularly as new reconstructions become available.

**Translation to SBML_dfs:** Use `napistu.ingestion.bigg.construct_bigg_consensus()` for BiGG models:
- Processes single GEM models (multi-model integration not yet supported)
- Infers compartmentalization for species without location information
- Names compartmentalized species appropriately
- Validates the final model structure

### STRING (consensus interactions)

**Overview:** STRING is a database of known and predicted protein-protein interactions. The interactions include direct (physical) and indirect (functional) associations derived from computational prediction, knowledge transfer between organisms, and interactions aggregated from other databases.

**Formats used in Napistu:** STRING provides protein-protein interaction networks in tab-delimited format. Napistu processes these along with STRING alias files for identifier mapping.

**Supported species:** Over 5,000 organisms are supported by STRING, including all major model organisms.

**Update frequency:** STRING releases major updates annually with incremental updates throughout the year.

**Translation to SBML_dfs:** Use `napistu.ingestion.string.convert_string_to_sbml_dfs()`:
- Requires both STRING interaction files and alias files for identifier mapping
- Creates protein-protein interaction networks as SBML_dfs objects
- Maps STRING identifiers to standard biological identifiers

### IntAct (protein-protein interactions)

**Overview:** IntAct is an open source database system and analysis tools for molecular interaction data. It provides a freely available, open source database system and analysis tools for protein interaction data. All interactions are derived from literature curation or direct user submissions.

**Formats used in Napistu:** IntAct provides data in multiple formats including PSI-MI XML and tab-delimited files. Napistu processes PSI-MI files containing curated protein-protein interactions.

**Supported species:** Multi-species database with extensive coverage of model organisms, particularly strong for human, mouse, yeast, and other well-studied species.

**Update frequency:** IntAct is updated continuously as new literature is curated, with regular data releases.

**Translation to SBML_dfs:** Use `napistu.ingestion.intact.intact_to_sbml_dfs()`:
- Takes a dictionary of IntAct summary DataFrames as input
- Requires specification of the target species (e.g., "Homo sapiens")
- Validates that required tables are present
- Maps interaction data to systematic identifiers
- Creates SBML_dfs objects with species and reaction data

### Omnipath

**Overview:** OmniPath is a comprehensive collection of molecular networks including protein-protein, transcriptional, post-translational and ligand-receptor interactions. It integrates data from over 100 databases and provides a unified interface for accessing diverse types of molecular interactions.

**Formats used in Napistu:** OmniPath provides RESTful API access to interaction data. Napistu retrieves and processes this data programmatically, handling various interaction types including proteins, small molecules, miRNAs, and complexes.

**Supported species:** Human, mouse, and rat, with human having the most comprehensive coverage.

**Update frequency:** OmniPath is updated regularly as source databases are integrated and updated, typically with monthly releases.

**Translation to SBML_dfs:** Use `napistu.ingestion.omnipath.format_omnipath_as_sbml_dfs()`:
- Retrieves interactions directly from OmniPath API
- Maps interactor IDs to systematic identifiers using multiple databases (PubChem, UniProt, miRBase)
- Handles complex formation reactions
- Supports identifier mapping through Bioconductor or Python methods with fallback options
- Creates structured SBML_dfs objects with proper species and reaction formatting

## Species-Specific

### Reactome Functional Interactions (human)

**Overview:** Reactome Functional Interactions (FI) is a network of human functional interactions derived from Reactome pathways, along with interactions predicted from protein structures, gene co-expression, and protein domains. A key feature of the FI network is that most interactions are directed and include regulatory information, allowing users to distinguish between activating and inhibiting relationships. This makes it particularly valuable for regulatory network analysis compared to undirected interaction databases.

**Formats used in Napistu:** Reactome FI provides interaction data as tab-delimited files containing pairs of interacting proteins with confidence scores, interaction types, and directional regulatory information (activation/inhibition).

**Supported species:** Human only.

**Update frequency:** Reactome FI is updated in coordination with major Reactome releases, typically quarterly.

**Translation to SBML_dfs:** Use `napistu.ingestion.reactome_fi.convert_reactome_fi_to_sbml_dfs()`:
- Takes a DataFrame containing Reactome FI interactions
- Supports identifier mapping through Bioconductor or alternative methods with fallback
- Creates SBML_dfs objects with species, compartments, and reaction data
- Preserves directional and regulatory information from the original FI network
- Formats functional interactions as an edgelist suitable for regulatory network analysis

### TRRUST (human TF -> target) [largely superseded by omnipath]

**Overview:** TRRUST (Transcriptional Regulatory Relationships Unraveled by Sentence-based Text mining) is a manually curated database of human and mouse transcriptional regulatory networks. It contains transcription factor-target gene relationships derived from literature mining.

**Formats used in Napistu:** TRRUST provides tab-delimited files containing transcription factor-target relationships with regulatory modes (activation/repression) and literature references.

**Supported species:** Human only (while TRRUST contains mouse data, Napistu workflows only support human).

**Update frequency:** TRRUST updates are infrequent, with the most recent major update in 2018. This database is largely superseded by more comprehensive resources like OmniPath.

**Translation to SBML_dfs:** Use `napistu.ingestion.trrust.convert_trrust_to_sbml_dfs()`:
- Processes TRRUST URI/file paths
- Creates transcriptional regulatory networks
- Maps transcription factors and target genes to systematic identifiers

### IDEA (yeast TF -> target)

**Overview:** IDEA (Induction Dynamics Expression Atlas) provides kinetic information about transcriptional regulation in yeast (*Saccharomyces cerevisiae*). It includes experimentally-derived kinetic parameters for transcription factor-target gene relationships. This database was published in [Hackett et al. 2020](https://www.embopress.org/doi/full/10.15252/msb.20199174).

**Formats used in Napistu:** IDEA provides kinetic data in structured formats that include transcription factor-target relationships along with kinetic parameters.

**Supported species:** *Saccharomyces cerevisiae* (budding yeast) only.

**Update frequency:** This database will not be updated as it represents a completed research dataset.

**Translation to SBML_dfs:** Use `napistu.ingestion.yeast.convert_idea_kinetics_to_sbml_dfs()`:
- Processes IDEA kinetics files containing regulator-target relationships
- Creates directed regulatory networks
- Includes kinetic attributes as reactions_data in the resulting SBML_dfs object
- Specifically designed for yeast transcriptional regulation data

## Reference masterial

- see [Claude](https://claude.ai/public/artifacts/0795d509-acdf-43fc-b836-8347e48783c4) for a breakdown of many of these resources.