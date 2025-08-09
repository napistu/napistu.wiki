





# Pathway Representations

## Test Pathway

<< TO DO >>

## Human consensus model

The human consensus model incorporates a handful of data sources and will be updated periodically as new sources and features are added to Napistu. The current build process is:

<img alt="Napistu build process (1)" src="https://github.com/user-attachments/assets/657acf6f-76ee-4eb1-8124-0340f982cd39" />

To summarize this pathway (a slightly older version) we can look at the overall network graph and summarize where individual molecular species come from:

<img width="720" alt="Consensus graph" src="https://github.com/user-attachments/assets/512f0c49-4e8c-4d4c-9527-ebf3e309f30a" />

<html><head></head><body><h2>Gene-centric information comes from all sources</h2>

source_1 | BiGG | Dogma | Reactome | STRING | TRRUST
-- | -- | -- | -- | -- | --
BiGG | 1657 | 1655 | 625 | 1655 | 355
Dogma | 1655 | 19057 | 4052 | 18147 | 2758
Reactome | 625 | 4052 | 4287 | 4047 | 1415
STRING | 1655 | 18147 | 4047 | 18563 | 2755
TRRUST | 355 | 2758 | 1415 | 2755 | 2759

</body></html>

<html><head></head><body><h2>Metabolites come from BiGG and Reactome; Signaling and complexes from Reactome</h2>

source_1 | BiGG | Dogma | Reactome | STRING | TRRUST
-- | -- | -- | -- | -- | --
BiGG | 2817 | 14 | 528 | 14 | 7
Dogma | 14 | 34 | 34 | 34 | 22
Reactome | 528 | 34 | 16966 | 34 | 23
STRING | 14 | 34 | 34 | 34 | 22
TRRUST | 7 | 22 | 23 | 22 | 23

</body></html>