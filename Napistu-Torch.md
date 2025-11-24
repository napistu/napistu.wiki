# Napistu-Torch: High-Level Overview

## Project Purpose & Philosophy

Napistu-Torch is a PyTorch-based toolkit for constructing and training Graph Neural Networks (GNNs) on biological networks constructing using the Napistu Python library. It bridges biological network data and modern deep learning by providing end-to-end workflows for network integration, feature engineering, and model training.

### Core Philosophy

- **Data-centric**: Everything revolves around well-defined, versioned data objects
- **Configuration-driven**: Experiments defined in YAML; minimal code changes needed
- **Pure PyTorch core**: Task logic is Lightning-independent for inference flexibility
- **Type-safe**: Extensive Pydantic validation throughout

## Architecture Overview

```mermaid
graph TB
    subgraph user["👤 User Layer"]
        yaml["YAML Configuration<br/>config.yaml"]
    end
    
    subgraph config["⚙️ Configuration Layer"]
        exp_config["ExperimentConfig<br/>(Pydantic)"]
    end
    
    subgraph storage["💾 Storage Layer"]
        store["NapistuDataStore"]
        registry["registry.json"]
        raw["SBML_dfs +<br/>NapistuGraph"]
        artifacts["Artifacts<br/>(*.pt, *.parquet)"]
    end
    
    subgraph data_prep["🔧 Data Preparation Layer"]
        construct["construct_unlabeled_napistu_data<br/>construct_vertex_labeled_napistu_data"]
        encoding["Feature Encoding<br/>(OneHot, StandardScaler, etc.)"]
        splits["Splitting<br/>(train/val/test masks)"]
    end
    
    subgraph core_data["📊 Core Data Objects"]
        napistu_data["NapistuData<br/>(x, edge_index, edge_attr, y, masks)"]
        vertex_tensor["VertexTensor<br/>(pathway features)"]
        other_artifacts["Other Artifacts<br/>(edge strata, etc.)"]
    end
    
    subgraph training["🎓 Training Layer"]
        datamodule["DataModule<br/>(FullGraph or EdgeBatch)"]
        encoder["MessagePassingEncoder<br/>(SAGE, GCN, GAT)"]
        head["Head<br/>(DotProduct, MLP, Bilinear)"]
        task["Task<br/>(EdgePrediction, NodeClassification)"]
    end
    
    subgraph lightning["⚡ Lightning Layer"]
        lightning_task["LightningTask<br/>(EdgePredictionLightning)"]
        trainer["NapistuTrainer<br/>(PyTorch Lightning Trainer)"]
    end
    
    subgraph results["🎯 Results"]
        checkpoints["Checkpoints"]
        wandb_logs["W&B Logs"]
    end
    
    yaml -->|loads| exp_config
    exp_config -->|initializes| store
    store -->|uses| registry
    registry -->|references| raw
    registry -->|indexes| artifacts
    raw -->|inputs to| construct
    construct -->|applies| encoding
    encoding -->|creates masks via| splits
    splits -->|produces| napisu_data
    construct -->|also produces| vertex_tensor
    construct -->|and| other_artifacts
    
    napisu_data -->|fed to| datamodule
    vertex_tensor -->|optionally loaded with| datamodule
    other_artifacts -->|e.g., edge strata| task
    
    datamodule -->|batches| task
    encoder -->|part of| task
    head -->|part of| task
    
    task -->|wrapped by| lightning_task
    lightning_task -->|trained by| trainer
    trainer -->|saves| checkpoints
    trainer -->|logs to| wandb_logs
```

## Understanding the Architecture

The system is organized in six conceptual layers. Data flows top-to-bottom; configuration flows left-to-right.

### 1. User Layer — YAML Configuration

Users define experiments as YAML files (no code needed for parameter changes).

**Example:**

```yaml
name: ecoli_edge_prediction
seed: 42
model:
  encoder: sage
  hidden_channels: 256
training:
  epochs: 100
  lr: 0.001
```

### 2. Configuration Layer — Pydantic Models

YAML is parsed into strongly-typed ExperimentConfig objects with validation.

**Components:**

- `ExperimentConfig` (top-level)
- `ModelConfig`, `DataConfig`, `TaskConfig`, `TrainingConfig`, `WandBConfig`

All fields are validated (types, ranges, cross-field constraints).

### 3. Storage Layer — NapistuDataStore

Manages filesystem-based artifact storage and versioning. The store:

- Loads raw data (SBML_dfs, NapistuGraph) from disk
- Creates and caches reusable artifacts (NapistuData, VertexTensor)
- Maintains a registry (JSON) of all stored objects

**Key insight**: Data is created once, stored, and reused across experiments.

### 4. Data Preparation Layer — ETL

Transforms raw biological networks into machine-learning-ready data:

- **Construct**: Builds NapistuData from SBML + NapistuGraph
- **Encode**: Converts categorical/numeric attributes to tensors
- **Split**: Creates train/val/test masks or inductive splits

### 5. Core Data Objects — NapistuData, VertexTensor

Immutable, validated data containers:

- **NapistuData**: Graph structure + node features + edge features + masks + metadata
- **VertexTensor**: Aligned feature tensors (e.g., pathway memberships)
- **Other Artifacts**: Edge stratifications, auxiliary DataFrames

### 6. Training Layers — Task + Lightning

Two-tier training architecture:

**Tier 1: Pure PyTorch (Task Layer)**

- Task classes (EdgePredictionTask, NodeClassificationTask) implement core logic
- Lightning-independent; used for inference and testing
- Handles data preparation, loss computation, metrics

**Tier 2: Lightning (LightningModule + Trainer)**

- LightningTask wraps Task for distributed training
- NapistuTrainer provides configuration-driven trainer setup
- Handles checkpointing, logging, early stopping, etc.

## Key Data Structures

### NapistuData

**Location**: `src/napistu_torch/napistu_data.py`

Central data structure for graph learning. Subclass of PyTorch Geometric's Data, extended with biological metadata.

#### Core Attributes

```python
NapistuData(
    # Graph structure & features
    x: torch.Tensor,                          # [num_nodes, num_node_features]
    edge_index: torch.Tensor,                 # [2, num_edges]
    edge_attr: torch.Tensor,                  # [num_edges, num_edge_features]
    edge_weight: Optional[torch.Tensor],      # [num_edges] - scalar weights
    
    # Optional: Node labels (supervised tasks)
    y: Optional[torch.Tensor],                # [num_nodes]
    
    # Feature metadata (interpretability)
    vertex_feature_names: List[str],          # Feature names: ["node_type__protein", ...]
    edge_feature_names: List[str],            # Feature names: ["direction__forward", ...]
    vertex_feature_name_aliases: Dict,        # Maps aliases to canonical names
    edge_feature_name_aliases: Dict,          # (for deduplicated features)
    
    # Graph metadata (validation)
    ng_vertex_names: pd.Series,               # Original vertex names from NapistuGraph
    ng_edge_names: pd.DataFrame,              # Original edge endpoints (from/to)
    
    # Split/task metadata
    name: str,                                # Artifact identifier
    splitting_strategy: str,                  # "edge_mask", "vertex_mask", "no_mask", "inductive"
    labeling_manager: Optional[LabelingManager],  # Encodes/decodes node labels
    
    # Train/val/test masks (for transductive learning)
    train_mask: torch.Tensor,                 # Boolean mask [num_nodes] or [num_edges]
    val_mask: torch.Tensor,
    test_mask: torch.Tensor,
)
```

#### Design Principles

- **Alignment**: `ng_vertex_names` and `ng_edge_names` have the same row/column ordering as tensors. Enables validation that encoded features match original values.
- **Immutability**: Objects are frozen after creation. Modifications return new instances.
- **Safe Persistence**: Custom `save()`/`load()` methods handle PyTorch Geometric serialization.

#### Common Operations

```python
# Create from biological data
data = construct_unlabeled_napistu_data(sbml_dfs, ng, splitting_strategy="edge_mask")

# Access features by name
features, names = data.get_features_by_regex("__source")

# Validate encoding integrity (catches pipeline bugs)
data._validate_vertex_encoding(ng, "node_type")

# Memory-optimized subset (remove metadata, drop edge features, etc.)
trimmed = data.trim(keep_edge_attr=False, keep_masks=True)

# Get edge/vertex names
vertex_names = data.get_vertex_names()
edge_names = data.get_edge_names()
```

### NapistuDataStore

**Location**: `src/napistu_torch/napistu_data_store.py`

Filesystem-based artifact manager. Stores and versions NapistuData objects, VertexTensors, and auxiliary DataFrames.

#### Directory Structure

```
store_dir/
├── registry.json                           # Master index
├── napisu_raw/                             # (Optional) cached raw data
│   ├── sbml_dfs.pkl
│   └── napisu_graph.pkl
├── napisu_data/                            # NapistuData artifacts
│   ├── edge_prediction.pt
│   ├── species_type_prediction.pt
│   └── unlabeled.pt
├── vertex_tensors/                         # VertexTensor artifacts
│   └── comprehensive_pathway_memberships.pt
└── pandas_dfs/                             # Auxiliary DataFrames
    ├── edge_strata_by_node_type.parquet
    └── edge_strata_by_node_species_type.parquet
```

#### Registry Format (registry.json)

```json
{
  "napisu_raw": {
    "sbml_dfs": "napisu_raw/sbml_dfs.pkl",
    "napisu_graph": "napisu_raw/napisu_graph.pkl"
  },
  "napisu_data": {
    "edge_prediction": {
      "filename": "edge_prediction.pt",
      "created": "2025-01-15T10:30:00",
      "name": "edge_prediction",
      "splitting_strategy": "edge_mask",
      "labeling_manager": null
    },
    "species_type_prediction": {
      "filename": "species_type_prediction.pt",
      ...
    }
  },
  "vertex_tensors": {...},
  "pandas_dfs": {...},
  "last_modified": "2025-01-15T10:30:00"
}
```

#### Key Methods

```python
# Create new store
store = NapistuDataStore.create(
    store_dir=".store/ecoli",
    sbml_dfs_path="data/ecoli_sbml_dfs.pkl",
    napisu_graph_path="data/ecoli_ng.pkl",
    copy_to_store=True,      # Cache files in store
    overwrite=False
)

# Load from existing store
store = NapistuDataStore(".store/ecoli")

# Create/ensure artifacts (loads raw data ONCE, creates all artifacts)
store.ensure_artifacts(
    ["unlabeled", "edge_prediction", "species_type_prediction"],
    overwrite=False
)

# Load individual artifacts
data = store.load_napisu_data("edge_prediction", map_location="cuda:0")
pathways = store.load_vertex_tensor("comprehensive_pathway_memberships")
strata = store.load_pandas_df("edge_strata_by_node_type")

# Save custom artifacts
store.save_napisu_data(my_custom_data, name="my_task", overwrite=False)

# Inspect store
summary = store.summary()
print(f"NapistuData objects: {len(store.list_napisu_datas())}")
print(f"VertexTensors: {len(store.list_vertex_tensors())}")
print(f"DataFrames: {len(store.list_pandas_dfs())}")
```

#### Design Principles

- **Lazy Loading**: Raw data (SBML_dfs, NapistuGraph) loaded only when creating artifacts.
- **Batch Efficiency**: `ensure_artifacts()` loads raw data once, creates all missing artifacts in a single pass.
- **Flexibility**: Stores both registry-defined artifacts and custom user artifacts.
- **Validation**: Registry ensures no duplicate names across types; supports querying by artifact type.

## End-to-End Workflow

### Example: Edge Prediction Training

#### Step 1: Define Configuration (config.yaml)

```yaml
name: ecoli_edge_prediction
seed: 42

model:
  encoder: sage
  hidden_channels: 256
  num_layers: 3
  head: dot_product

task:
  task: edge_prediction
  edge_prediction_neg_sampling_stratify_by: node_type

data:
  sbml_dfs_path: /data/ecoli_sbml_dfs.pkl
  napisu_graph_path: /data/ecoli_ng.pkl
  store_dir: .store/ecoli
  copy_to_store: true
  napisu_data_name: edge_prediction
  other_artifacts: ["edge_strata_by_node_type"]

training:
  epochs: 100
  lr: 0.001
  batches_per_epoch: 10
  optimizer: adam
  early_stopping: true
```

#### Step 2: Run CLI

```bash
napisu-torch train config.yaml --seed 42 --wandb-mode online
```

#### Step 3: Internal Flow

**Parse Config**

```python
config = ExperimentConfig.from_yaml("config.yaml")
```

**Initialize Store**

```python
store = NapistuDataStore.from_config(config.data, task_config=config.task)
# Creates store if needed, ensures all required artifacts exist
```

**Load/Create Artifacts**

```python
store.ensure_artifacts(["edge_prediction", "edge_strata_by_node_type"])
# Loads SBML_dfs + NapistuGraph once
# Creates both artifacts
```

**Prepare Experiment**

```python
experiment = prepare_experiment(config)
# Returns: {
#   "data_module": EdgeBatchDataModule(...),
#   "model": EdgePredictionLightning(...),
#   "trainer": NapistuTrainer(...),
#   "wandb_logger": WandbLogger(...)
# }
```

**Train**

```python
trainer = fit_model(experiment)
# PyTorch Lightning handles distributed training, logging, checkpointing
```

## Napistu-Torch CLI

### Train


### Test


### Publish

```bash
napistu-torch publish ~/Desktop/Experiments/relation_prediction/relation_prediction_dotprod_v1 seanhacks/relation_prediction_dotprod_v1 --overwrite
```

### Template