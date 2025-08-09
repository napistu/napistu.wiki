This page summarizes some of the existing data sources which are supported by Napistu with downloaders and approaches for formatting inputs as SBML_dfs. For each data source we'll provide:

- an overview of the database
- a summary of its formats and how the format(s) are used in Napistu
- which species are directly supported (without orthologue matching)
- database update frequency and how to translate the database into an SBML_dfs for first-time or new releases.

# Multi-Species

## [Reactome](https://reactome.org/what-is-reactome)

"Reactome is an open-source, open access, manually curated and peer-reviewed pathway database. Our goal is to provide intuitive bioinformatics tools for the visualization, interpretation and analysis of pathway knowledge to support basic and clinical research, genome analysis, modeling, systems biology and education."

Because Reactome is focused on capturing our understanding of human cellular physiology and is supported by rigorous curation it can be treated as "gold-standard" for "known" regulation in humans. Its major downsides are that while most of the regulation occurring in Reactome is likely real (low # of false-positives) it is missing lots of physiologically significant regulation (lots of false-negatives). Another major issue is that its human-centric focus fails to capture non-human-specific biology. (e.g., mouse-specific proteins and pathways would not be present in Reactome.)

Reactome's results are shared in multiple formats with the major data sources being pathway-level .sbml (and .sbgn files) and a Reactome-wide Neo4j database.

## GEMs (Genome-scale metabolic models)


## STRING (consensus interactions)


## IntAct (protein-protein interactions)


## Omnipath

# Species-Specific

## TRRUST (human TF -> target) [largely superceded by omnipath]

## IDEA (yeast TF -> target)
