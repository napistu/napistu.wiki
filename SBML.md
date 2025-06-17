SBML (systems biology markup language) is the _lingua franca_ of systems biology. It is the primary representation for [EBI BioModels](https://www.ebi.ac.uk/biomodels/) and for most genome-scale metabolic models. It is also provided for some pathway databases (e.g., Reactome and PANTHER) though for Reactome it is a secondary export relative to its core graph-database (Neo4j) representation.

SBML is a dialect of XML which provides a core representation of molecular species and reactions interconverting them. It is relatively flexible with lots of optional attributes and multiple ways of doing the same thing. This means that a parser for a BiGG metabolic model ([Palsson](https://sbrg.ucsd.edu/researchers/palsson)) may work poorly for a Karolinska Institute ([Nielsen](https://www.sysbio.se/labs/nielsen/)).

Because SBML is XML you can work with it as raw XML (e.g., with the _xml_ Python package) but this is quite painful. Instead we primarily use the [libSBML Python package](https://sbml.org/software/libsbml/).

Napistu package provides an `SBML` class. This class can be used to validate that a file of interest is a valid SBML and report any issues that exist with it. We use a separate data structure, the `SBML_dfs`, for parsing the actual model.
