The `ExperimentConfig` is the top-level configuration object that defines all aspects of a Napistu-Torch experiment. It is constructed from YAML files and uses Pydantic for validation.

## Structure Overview

An `ExperimentConfig` consists of six component configurations:

```python
ExperimentConfig(
    name: str,                          # Experiment identifier
    seed: int,                          # Random seed for reproducibility
    model: ModelConfig,                 # Model architecture settings
    data: DataConfig,                   # Data loading and storage
    task: TaskConfig,                   # Task-specific parameters
    training: TrainingConfig,           # Training loop configuration
    wandb: WandBConfig                  # Weights & Biases logging
)
```

### ModelConfig

Defines the neural network architecture:

- `encoder`: Message passing layer type (`sage`, `gcn`, `gat`, `graph_conv`)
- `head`: Prediction head type (`dot_product`, `mlp`, `bilinear`, `distmult`, `transe`, `rotate`)
- `hidden_channels`: Embedding dimension
- `num_layers`: Number of message passing layers
- `use_edge_encoder`: Whether to encode edge features into the message passing
- `use_pretrained_model`: Load weights from HuggingFace for transfer learning
- `freeze_pretrained_encoder_weights`: Freeze encoder during transfer learning

### DataConfig

Specifies data sources and storage:

- `sbml_dfs_path`: Path to SBML_dfs pickle file
- `napistu_graph_path`: Path to NapistuGraph pickle file
- `store_dir`: NapistuDataStore location
- `copy_to_store`: Cache raw data in store
- `napistu_data_name`: Which NapistuData artifact to use
- `other_artifacts`: Additional artifacts to load (e.g., `edge_strata_by_node_type`)

### TaskConfig

Task-specific parameters:

- `task`: Task type (`edge_prediction`, `node_classification`)
- `edge_prediction_neg_sampling_stratify_by`: Stratification for negative sampling
- `edge_prediction_neg_sampling_ratio`: Ratio of negative to positive samples
- `edge_prediction_neg_sampling_strategy`: Strategy for generating negative samples

### TrainingConfig

Training loop hyperparameters:

- `epochs`: Number of training epochs
- `lr`: Learning rate
- `weight_decay`: L2 regularization strength
- `optimizer`: Optimizer type (`adam`, `adamw`)
- `scheduler`: Learning rate scheduler (see below)
- `batches_per_epoch`: Batches per epoch (for edge batch training)
- `early_stopping`: Enable early stopping
- `early_stopping_patience`: Early stopping patience
- `accelerator`: Hardware (`auto`, `cpu`, `gpu`, `mps`)

### WandBConfig

Weights & Biases logging:

- `project`: W&B project name
- `entity`: W&B entity/team
- `group`: Experiment group for organizing runs
- `mode`: Logging mode (`online`, `offline`, `disabled`)

---

## ModelConfig: Architecture Components

The `ModelConfig` defines the complete neural network architecture for graph learning. It consists of three main components: the encoder (message passing layers), optional edge encoder, and the prediction head.

### Encoders

The `encoder` parameter specifies which graph neural network architecture to use for learning node embeddings through message passing. Supported values:

#### `sage` (GraphSAGE)
**SAmple and aggreGatE** - efficient neighbor sampling with learned aggregation.

**How it works:** For each node, samples a fixed number of neighbors, aggregates their features, then concatenates with the node's own features.

**Aggregators:**
- `mean` (default): Average neighbor features
- `max`: Max-pool neighbor features  
- `lstm`: LSTM aggregation (order-dependent)

**Use when:** Large graphs where full neighborhood aggregation is expensive, or when you want efficient training.

**Pros:** Scalable to very large graphs, well-studied and robust.

**Cons:** Sampling introduces variance, may miss important neighbors.

**Config example:**
```yaml
model:
  encoder: sage
  sage_aggregator: mean  # or 'max', 'lstm'
```

---

#### `gcn` (Graph Convolutional Network)
**Classic spectral convolution** - symmetric normalized aggregation.

**How it works:** Aggregates neighbor features using symmetric normalization: `D^(-1/2) A D^(-1/2)`, where D is the degree matrix and A is the adjacency matrix.

**Use when:** Small to medium graphs, when you want simple and interpretable message passing.

**Pros:** Simple, well-understood, strong theoretical foundation.

**Cons:** Requires full graph in memory, sensitive to degree distribution.

**Config example:**
```yaml
model:
  encoder: gcn
```

---

#### `gat` (Graph Attention Network)
**Attention-based aggregation** - learns to weight neighbor importance.

**How it works:** Uses attention mechanisms to compute weighted combinations of neighbor features. Each edge gets an attention score based on node pair compatibility.

**Multi-head attention:** Runs multiple attention mechanisms in parallel (similar to Transformers).

**Use when:** You suspect some neighbors are more important than others, or when node relationships have varying strengths.

**Pros:** Learns which neighbors matter most, interpretable attention weights, handles variable-degree nodes well.

**Cons:** More parameters to train, slower than SAGE/GCN, can overfit on small graphs.

**Config example:**
```yaml
model:
  encoder: gat
  gat_heads: 4       # Number of attention heads
  gat_concat: true   # Concatenate heads (false = average them)
```

---

#### `graph_conv` (General Graph Convolution)
**Flexible message passing** - customizable aggregation with edge weighting support.

**How it works:** Generalized convolution that supports edge weights and multiple aggregation strategies.

**Aggregators:**
- `add` (default): Sum neighbor features
- `mean`: Average neighbor features
- `max`: Max-pool neighbor features

**Unique feature:** Natively supports **edge weighting** - can use `edge_weight` attribute to scale neighbor contributions.

**Use when:** You have edge weights (e.g., confidence scores, interaction strengths) or need flexible aggregation.

**Pros:** Supports edge weights, flexible aggregation, good default choice.

**Cons:** Slightly more complex than GCN, less well-studied than SAGE/GCN.

**Config example:**
```yaml
model:
  encoder: graph_conv
  graph_conv_aggregator: add  # or 'mean', 'max'
  use_edge_encoder: true       # Enables edge feature encoding
```

---

### Edge Encoder

**Purpose:** Projects raw edge features into a learned embedding that can be used during message passing.

**How it works:**
1. Takes raw edge features (e.g., one-hot encoded edge types)
2. Projects through MLP: `edge_features → hidden_dim → edge_encoder_dim`
3. Resulting embeddings can be used as edge weights (if encoder supports it)

**When to use:**
- You have meaningful edge features (edge types, directions, confidence scores)
- Your encoder supports edge weighting (`graph_conv` only currently)
- You want the model to learn edge importance

**Config parameters:**
```yaml
model:
  use_edge_encoder: true
  edge_encoder_dim: 32        # Embedding dimension for edges
  edge_encoder_dropout: 0.1   # Dropout in edge encoder MLP
```

**Note:** Currently only `graph_conv` encoder can utilize edge encodings (via `edge_weight`). Other encoders ignore `use_edge_encoder`.

---

### Prediction Heads

The `head` parameter specifies how to combine learned node embeddings for downstream predictions. Different heads make different assumptions about relationships.

#### `dot_product` (Dot Product)
**Simplest symmetric similarity** - computes `h_i · h_j`.

**Use when:** 
- Relationships are symmetric (if A→B, then B→A has similar meaning)
- Simple baseline
- Transfer learning source (other heads can fine-tune from dot product)

**Pros:** No additional parameters, fast, interpretable.

**Cons:** Cannot model asymmetric relationships, limited expressiveness.

**Config example:**
```yaml
model:
  head: dot_product
```

---

#### `mlp` (Multi-Layer Perceptron)
**Learnable nonlinear combination** - concatenates embeddings and applies MLP: `MLP([h_i || h_j])`.

**Use when:**
- Relationships are complex and nonlinear
- You have enough training data
- Dot product baseline is too simple

**Pros:** Highly expressive, can learn complex patterns, asymmetric by default.

**Cons:** More parameters (can overfit), slower than dot product, harder to interpret.

**Config example:**
```yaml
model:
  head: mlp
  mlp_hidden_dim: 64      # Hidden layer size
  mlp_num_layers: 2       # Number of MLP layers
  mlp_dropout: 0.1        # Dropout in MLP
```

---

#### `bilinear` (Bilinear Transformation)
**Learned similarity metric** - computes `h_i^T W h_j` where W is a learned matrix.

**Use when:**
- You want learnable similarity (more expressive than dot product)
- Relationships are roughly symmetric but need calibration
- Medium amount of training data

**Pros:** More expressive than dot product, fewer parameters than MLP, learns optimal similarity metric.

**Cons:** Still assumes some symmetry, can be numerically unstable with large embeddings.

**Config example:**
```yaml
model:
  head: bilinear
  bilinear_bias: true  # Add bias term
```

**Warning:** Can produce NaNs during training with identity initialization and large embeddings. Use with caution.

---

#### Relation-Aware Heads

These heads explicitly model **edge types** (relation types) by learning relation-specific transformations. Only use these when your task involves predicting specific types of relationships.

##### `distmult` (DistMult)
**Diagonal relation matrix** - computes `h_i * r * h_j` where r is a relation-specific diagonal matrix (element-wise multiplication).

**Assumptions:** Relations are symmetric, diagonal interaction.

**Use when:**
- You have typed edges (e.g., "activates", "inhibits", "binds")
- Relationships are roughly symmetric
- You want the simplest relation-aware model

**Pros:** Few parameters, fast, often works well for biological networks, interpretable relation embeddings.

**Cons:** Assumes symmetry, cannot model complex relation-specific transformations.

**Config example:**
```yaml
model:
  head: distmult
  init_head_as_identity: true  # Start from dot product behavior
```

---

##### `transe` (TransE)
**Translation in embedding space** - models relationships as translations: `h + r ≈ t` (distance-based scoring).

**Assumptions:** Relations act as translations in embedding space.

**Use when:**
- Relationships are hierarchical or transitive (e.g., A→B→C implies A→C)
- Strongly asymmetric relationships
- Knowledge graph-style data

**Pros:** Good for hierarchical/transitive relations, asymmetric by design, interpretable (relations as vectors).

**Cons:** Distance-based (uses margin loss), sensitive to initialization, may need lower learning rates.

**Config example:**
```yaml
model:
  head: transe
  transe_margin: 1.0              # Margin for distance-based loss
  init_head_as_identity: true     # Initialize relations to zero (no translation)
```

---

##### `rotate` (RotatE)
**Rotation in complex space** - models relationships as rotations in complex-valued embeddings.

**Assumptions:** Relations act as rotations, preserving magnitude but changing direction.

**Use when:**
- You need to model symmetric, asymmetric, inverse, and compositional relations simultaneously
- You have complex relationship patterns
- You have patience for careful hyperparameter tuning

**Pros:** Very expressive, can model all relation patterns, theoretically elegant.

**Cons:** Complex optimization landscape (cos/sin operations), requires careful LR tuning, sensitive to initialization, slower training.

**Config example:**
```yaml
model:
  head: rotate
  rotate_margin: 9.0
  init_head_as_identity: true     # Initialize phases to zero (no rotation)
  
training:
  lr: 0.0001                       # RotatE needs lower LR
  scheduler: onecycle              # Warmup helps with stability
```

**Note:** RotatE typically requires 5-10x lower learning rates than other heads and benefits from LR schedulers with warmup.

---

### Pretrained Models & Transfer Learning

Load pretrained weights from HuggingFace to bootstrap training.

**Typical workflow:**
1. Train encoder with simple head (e.g., dot product) on large dataset
2. Publish to HuggingFace
3. Load pretrained encoder, attach new head, fine-tune on new task

**Config example:**
```yaml
model:
  # New model architecture
  encoder: sage
  hidden_channels: 128
  head: distmult
  
  # Load pretrained encoder
  use_pretrained_model: true
  pretrained_model_source: huggingface
  pretrained_model_path: seanhacks/edge_prediction_dotprod_128e
  pretrained_model_revision: main  # or specific commit/tag
  
  # Transfer learning options
  pretrained_model_load_head: false              # Only load encoder
  pretrained_model_freeze_encoder_weights: true  # Freeze encoder, train only head
  
  # Initialize new head to match pretrained behavior
  init_head_as_identity: true

training:
  lr: 0.0001           # Lower LR for transfer learning
  weight_decay: 0.00003  # Lower weight decay to preserve pretrained features
```

**Parameters:**
- `use_pretrained_model`: Enable pretrained weight loading
- `pretrained_model_source`: `'huggingface'` or `'local'`
- `pretrained_model_path`: HuggingFace repo ID or local path
- `pretrained_model_revision`: Git branch/tag/commit
- `pretrained_model_load_head`: Load head weights (true) or just encoder (false)
- `pretrained_model_freeze_encoder_weights`: Freeze encoder during training
- `pretrained_model_freeze_head_weights`: Freeze head during training
- `init_head_as_identity`: Initialize relation-aware heads to approximate dot product

**Best practices:**
- Use 5-10x lower learning rate for transfer learning
- Lower weight decay to preserve pretrained features
- Consider freezing encoder initially, then unfreezing for fine-tuning
- Use `init_head_as_identity=true` when switching from dot product to relation-aware heads

---

## `TrainingConfig`: defines how optimization occurs

### Learning Rate Schedulers

The `scheduler` parameter in `TrainingConfig` controls how the learning rate changes during training. Supported values:

#### `none` (default)
Constant learning rate throughout training.

```
Learning Rate
│
│  ─────────────────────────────────────────────  (constant at initial LR)
│
│
└─────────────────────────────────────────────────> Training Progress
  0%                                             100%
```

**Use when:** Simple experiments, hyperparameter sweeps where you want predictable behavior.

**Pros:** Simple, reproducible, no additional hyperparameters to tune.

**Cons:** No adaptation over time - may overshoot early in training or get stuck in local minima late in training.

---

#### `cosine`
Cosine annealing - smooth decay from initial LR to near-zero.

```
Learning Rate
│
│  ─╲
│     ╲___
│         ╲___
│             ╲___
│                 ╲___
│                     ╲_______________
│                                     ╲________  (smooth decay)
└─────────────────────────────────────────────────> Training Progress
  0%                                             100%
```

**Formula:** `lr = min_lr + (max_lr - min_lr) * (1 + cos(π * step / max_steps)) / 2`

**Use when:** Standard training from scratch. Provides smooth convergence in later epochs.

**Pros:** Smooth decay allows model to refine learned features, proven effective for many architectures.

**Cons:** No built-in warmup - starts at full learning rate immediately, which can be unstable for some models.

---

#### `onecycle`
OneCycle learning rate policy with three phases:

```
Learning Rate
│           ╱╲
│          ╱  ╲
│         ╱    ╲
│        ╱      ╲
│       ╱        ╲___
│      ╱             ╲___
│     ╱                  ╲___________
│    ╱                               ╲________  (warmup → peak → decay)
│   ╱
│  ╱
└─────────────────────────────────────────────────> Training Progress
  0%    10%                        90%         100%
```

**Three phases:**
1. **Warmup** (10% of training): `lr/25` → `max_lr`
2. **Annealing** (80% of training): `max_lr` → gradual decay
3. **Final decay** (10% of training): Sharp drop to `lr/10000`

**Use when:** Transfer learning, training with pretrained weights, or when you need aggressive learning rate variation.

**Pros:** Built-in warmup prevents early instability, proven effective for transfer learning, allows faster initial convergence.

**Cons:** More complex than other schedulers, less intuitive behavior, may require tuning the phase percentages.

**Best for:** Models sensitive to initialization (e.g., RotatE head) where gentle warmup prevents instability.

---

#### `plateau`
ReduceLROnPlateau - adaptive scheduler that reduces LR when validation metric plateaus.

```
Learning Rate
│
│  ────────────────┐
│                  │
│                  │
│                  └────────────┐
│                               │
│                               │
│                               └─────────────┐
│                                             └──  (drops when stuck)
│
└─────────────────────────────────────────────────> Training Progress
  0%                                             100%
```

**Parameters:** Monitors validation AUC, reduces LR by factor of 0.5 after 10 epochs without improvement.

**Use when:** You want training to react to validation performance rather than following a predetermined schedule.

**Pros:** Adaptive to actual training dynamics, can help escape plateaus.

**Cons:** Can be unpredictable, depends heavily on validation timing and metric noise, no warmup, may make too many or too few adjustments.

---

### `TrainingConfig`: 

### Optimizers

The `optimizer` parameter in `TrainingConfig` controls the optimization algorithm used for training. Supported values:

#### `adam`
Adaptive Moment Estimation - classic adaptive learning rate optimizer.

**Update rule:**
```python
# Accumulate gradients with momentum
m = beta1 * m + (1 - beta1) * gradient
v = beta2 * v + (1 - beta2) * gradient^2

# Apply update
weight = weight - lr * m / (sqrt(v) + epsilon)
```

**Use when:** Standard training from scratch, simple experiments.

**Pros:** Well-established, works well out of the box, adaptive per-parameter learning rates.

**Cons:** Can overfit on some tasks, weight decay is coupled with gradient updates (less principled regularization).

**Default hyperparameters:**
- `beta1 = 0.9` (momentum)
- `beta2 = 0.999` (second moment)
- `epsilon = 1e-8` (numerical stability)

---

#### `adamw` (recommended)
Adam with **decoupled weight decay** regularization.

**Update rule:**
```python
# Accumulate gradients with momentum (same as Adam)
m = beta1 * m + (1 - beta1) * gradient
v = beta2 * v + (1 - beta2) * gradient^2

# Apply update WITH decoupled weight decay
weight = weight - lr * m / (sqrt(v) + epsilon) - lr * weight_decay * weight
```

**Key difference from Adam:** Weight decay is applied directly to weights (independent of gradient), rather than being mixed into the gradient update. This provides cleaner, more effective regularization.

**Why AdamW is generally better:**

The decoupling of weight decay means:

1. **Independent regularization:** Weight decay strength is independent of gradient magnitude
2. **Better transfer learning:** Lower weight decay can preserve pretrained features without interfering with gradient updates
3. **More interpretable:** `lr` controls optimization speed, `weight_decay` controls regularization - these are now truly separate concerns
4. **Empirically superior:** Shown to achieve better generalization across many tasks and architectures

**Use when:** Default choice for most experiments, especially transfer learning.

**Pros:** Better generalization than Adam, cleaner separation of optimization and regularization, widely adopted in modern deep learning.

**Cons:** Requires tuning `weight_decay` parameter (though this is also true for Adam).

**Recommended weight decay values:**
- Training from scratch: `0.0001 - 0.01`
- Transfer learning: `0.00001 - 0.0001` (lower to preserve pretrained weights)

**Example:** With `lr=0.0001` and `weight_decay=0.00003`:
- **AdamW:** Effective shrinkage per step = `0.0001 * 0.00003 = 0.000000003` (scales with LR)
- **Adam:** Weight decay effect is mixed with gradients (harder to reason about)

---