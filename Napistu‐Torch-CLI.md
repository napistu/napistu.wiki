# Napistu-Torch CLI

Command-line interface for training, evaluating, and publishing graph neural network models on biological pathway networks.

---

## Commands

### `train`

Train a graph neural network model using a YAML configuration file.

```bash
napistu-torch train CONFIG_PATH [OPTIONS]
```

**Key Options:**
- `--out-dir PATH` - Output directory for logs and checkpoints
- `--resume PATH` - Resume training from checkpoint
- `--encoder STRING` - Model encoder (`sage`, `gcn`, `gat`, `graph_conv`)
- `--head STRING` - Model head (`dot_product`, `mlp`, `bilinear`, `rotate`, `transe`, `distmult`)
- `--hidden_channels INT` - Hidden layer size
- `--dropout FLOAT` - Dropout rate
- `--lr FLOAT` - Learning rate
- `--epochs INT` - Number of training epochs
- `--wandb_group STRING` - Weights & Biases group name
- `--wandb_mode STRING` - W&B logging (`online`, `offline`, `disabled`)
- `--set KEY=VALUE` - Override any config value (can be used multiple times)
- `--fast_dev_run` - Run 1 batch for debugging

**Examples:**

```bash
# Basic training
napistu-torch train config.yaml --out-dir experiments/run_001

# Override hyperparameters
napistu-torch train config.yaml --lr 0.001 --hidden_channels 256 --epochs 100

# Quick debug
napistu-torch train config.yaml --fast_dev_run --wandb_mode disabled

# Advanced overrides
napistu-torch train config.yaml \
  --set training.batch_size=1024 \
  --set model.dropout=0.3
```

---

### `test`

Evaluate a trained model on the test set.

```bash
napistu-torch test EXPERIMENT_DIR [--checkpoint PATH]
```

**Examples:**

```bash
# Evaluate best checkpoint
napistu-torch test experiments/run_001

# Evaluate specific checkpoint
napistu-torch test experiments/run_001 \
  --checkpoint experiments/run_001/checkpoints/epoch=50.ckpt
```

---

### `publish`

Publish a trained model to HuggingFace Hub.

```bash
napistu-torch publish EXPERIMENT_DIR REPO_ID [OPTIONS]
```

**Prerequisites:**
1. Install: `pip install napistu-torch[lightning]`
2. Authenticate: `huggingface-cli login`

**Options:**
- `--checkpoint PATH` - Checkpoint to publish (default: best)
- `--message STRING` - Custom commit message (default: auto-generated)
- `--overwrite` - Confirm overwriting existing model

**Examples:**

```bash
# First upload (creates private repo)
napistu-torch publish experiments/run_001 shackett/napistu-sage-octopus

# Update existing model
napistu-torch publish experiments/run_002 shackett/napistu-sage-octopus --overwrite

# Real-world example
napistu-torch publish \
  ~/Desktop/Experiments/relation_prediction/relation_prediction_dotprod_v1 \
  seanhacks/relation_prediction_dotprod_v1 \
  --overwrite
```

**What gets published:**
- `model.ckpt` - Trained model weights
- `config.json` - Experiment configuration (anonymized)
- `README.md` - Auto-generated model card

**Note:** Repositories are created as **private** by default. Make public at: `https://huggingface.co/username/repo-name/settings`

---

### `utils create-template-yaml`

Create a YAML configuration template.

```bash
napistu-torch utils create-template-yaml OUTPUT_PATH [OPTIONS]
```

**Options:**
- `--sbml-dfs-path PATH` - Path to SBML_dfs pickle
- `--napistu-graph-path PATH` - Path to NapistuGraph pickle
- `--name STRING` - Experiment name

**Example:**

```bash
napistu-torch utils create-template-yaml config.yaml \
  --sbml-dfs-path data/sbml_dfs.pkl \
  --napistu-graph-path data/graph.pkl \
  --name my_experiment
```

---

## Hyperparameter Sweeps with WandB

Use Weights & Biases sweeps for systematic hyperparameter optimization. Named CLI arguments map directly to sweep parameters.

### Creating a Sweep Configuration

WandB sweep configs define which parameters to vary. Named CLI arguments (like `--head`, `--lr`, `--dropout`) are passed via `${args}`:

```yaml
# sweep_head_comparison.yaml
program: train.py
method: grid  # Options: grid, random, bayes
project: napistu-experiments
metric:
  name: val_auc
  goal: maximize

parameters:  
  # Compare all available heads
  head:
    values: [dot_product, mlp, bilinear, distmult, transe, rotate]
  
  # Fixed training settings
  epochs:
    value: 100
  
  # Group runs together in W&B
  wandb_group:
    value: relation_head_comparison_v1

command:
  - ${env}
  - napistu-torch
  - train
  - relation_prediction.yaml  # Base config file
  - ${args}  # WandB injects parameters here as CLI args
```

### Running a Sweep

```bash
# 1. Initialize sweep
wandb sweep sweep_head_comparison.yaml
# Returns: wandb: Created sweep with ID: abc123xyz

# 2. Start sweep agent(s)
wandb agent your-entity/napistu-experiments/abc123xyz
```

### Advanced Sweep Examples

**Hyperparameter optimization (Bayesian):**

```yaml
# sweep_hyperopt.yaml
method: bayes
metric:
  name: val_auc
  goal: maximize
parameters:
  lr:
    distribution: log_uniform_values
    min: 0.0001
    max: 0.01
  hidden_channels:
    values: [64, 128, 256, 512]
  dropout:
    distribution: uniform
    min: 0.0
    max: 0.5
  weight_decay:
    distribution: log_uniform_values
    min: 1.0e-6
    max: 1.0e-3
  epochs:
    value: 50
  wandb_group:
    value: hyperopt_v1
command:
  - ${env}
  - napistu-torch
  - train
  - base_config.yaml
  - ${args}
```

### Parameter Mapping

WandB sweep parameters map directly to `napistu-torch train` CLI arguments:

| Sweep Parameter | CLI Argument | Example Values |
|----------------|--------------|----------------|
| `head` | `--head` | `dot_product`, `mlp`, `rotate` |
| `encoder` | `--encoder` | `sage`, `gat`, `gcn` |
| `lr` | `--lr` | `0.001`, `0.0001` |
| `hidden_channels` | `--hidden_channels` | `64`, `128`, `256` |
| `dropout` | `--dropout` | `0.1`, `0.3`, `0.5` |
| `epochs` | `--epochs` | `50`, `100`, `200` |
| `weight_decay` | `--weight_decay` | `1e-5`, `1e-4` |
| `optimizer` | `--optimizer` | `adam`, `adamw` |
| `wandb_group` | `--wandb_group` | Any string for grouping |

For parameters not available as named arguments, use the `--set` override in the sweep command:

```yaml
command:
  - ${env}
  - napistu-torch
  - train
  - config.yaml
  - --set
  - training.batch_size=${batch_size}
  - ${args}
```

---

## Getting Help

```bash
napistu-torch --help                    # General help
napistu-torch train --help              # Train command help
napistu-torch test --help               # Test command help
napistu-torch publish --help            # Publish command help
```