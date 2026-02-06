This document describes the automated CI/CD pipeline that handles code quality, testing, versioning, and deployment through five interconnected workflows.

## Pipeline Flow

```mermaid
graph LR
    A[Feature Push] --> B[Quick Test] --> H[✅ Ready]
    C[Main Push/PR] --> D[Full CI] --> E[Version] --> F[Release] --> G[Deploy]
    F --> I[📦 Publish]
    G --> J[🚀 Live]
    K[Manual Release] -.-> F
    L[Manual Deploy] -.-> G
```

## Workflow Details

### 1. Feature Branch Test (`test.yml`)
**Purpose**: Quick validation before merging to main
**Triggers**: Push to any branch except `main` (only when Python/config files change)
**Actions**: 
- Sets up Python 3.11 on Ubuntu with `uv` for fast dependency installation
- Installs dependencies with caching
- Runs pytest with coverage

### 2. CI Workflow (`ci.yml`)
**Purpose**: Comprehensive testing on main branch
**Triggers**: Pull requests, pushes to `main`, manual dispatch
**Key Jobs**:
- **Lint**: Black formatting + Ruff linting
- **Test Matrix**: Multi-platform (Ubuntu/Windows/macOS) and multi-Python (3.11-3.13)
- **Coverage**: Reports to Codecov
- **Performance**: Uses `uv` for 10-100x faster dependency installation

### 3. Version Release (`version_release.yml`)
**Purpose**: Auto-creates version tags when `setup.cfg` changes
**Triggers**: Successful CI completion on main
**Process**:
1. **Check Version**: Compares setup.cfg version with latest git tag
2. **Validate Format**: Ensures PEP 440 compliance (X.Y.Z, X.Y.ZdevN, etc.)
3. **Create Tag**: Makes annotated git tag (triggers release workflow)

### 4. Release Workflow (`release.yml`)
**Purpose**: Publishes releases across platforms
**Triggers**: Version tag creation (auto) or manual dispatch
**Parallel Jobs**:
- **PyPI**: Publishes Python package using trusted publishing
- **Docker**: Builds base + MCP server images → Google Artifact Registry
  - `napistu-base`: Core Python environment with all dependencies
  - `napistu-mcp-server`: Production-ready MCP server container
- **GitHub**: Creates release with auto-generated notes and install instructions

### 5. Deploy Workflow (`deploy.yml`) ⭐ NEW
**Purpose**: Deploys MCP server to Google Cloud Run
**Triggers**: Successful release completion (auto) or manual dispatch
**Features**:
- **Cost-Optimized**: 1 CPU, 1Gi memory, scales 0-3 instances
- **HTTPS Ready**: Proper proxy header handling for Cloud Run
- **Health Validation**: Tests MCP connectivity after deployment
- **Live Service**: https://napistu-mcp-server-844820030839.us-west1.run.app

## Key Features

**Smart Automation**:
- Only releases when version actually changes
- Automatic prerelease detection (dev/alpha/beta/rc versions)
- Fail-fast testing before expensive operations
- Automatic Cloud Run deployment after successful releases

**Robust Infrastructure**:
- Multi-platform testing matrix with `uv` acceleration
- Dependency caching and retry logic
- Parallel job execution where possible
- Zero-downtime deployments with health checks

**Security & Best Practices**:
- OIDC trusted publishing (no API keys)
- Conditional job execution
- Comprehensive error handling
- Proxy-aware HTTPS configuration for Cloud Run

**Cost Optimization**:
- Cloud Run scales to zero when idle ($0 cost)
- Minimal resource allocation (1 CPU, 1Gi memory)
- Instance limits prevent runaway costs (max 3 instances)

## Manual Override Options

The release workflow supports manual triggering with optional controls:
- `version`: Specify release version
- `publish_pypi`: Enable/disable PyPI publication  
- `build_docker`: Enable/disable Docker builds
- `create_github_release`: Enable/disable GitHub releases

The deploy workflow supports manual deployment:
- `image_tag`: Deploy specific Docker image version (default: latest)

## Production MCP Server

**Live URL**: https://napistu-mcp-server-844820030839.us-west1.run.app  
**Components**: Documentation, codebase, tutorials  
**Health Check**: `python -m napistu.mcp health --url https://napistu-mcp-server-844820030839.us-west1.run.app`

The production server provides:
- Real-time access to Napistu documentation
- Searchable codebase information from Read the Docs
- Tutorial notebooks converted to markdown
- Health monitoring and diagnostics

## Required Configuration

**GitHub Secrets**: 
- `GCP_CLOUDRUN_SA_KEY`: Google Cloud service account for Cloud Run deployment
- `PYPI_API_TOKEN`: Automatically configured via OIDC trusted publishing

**Google Cloud Setup**:
- **Project**: `shackett`
- **Region**: `us-west1` 
- **Registry**: `us-west1-docker.pkg.dev` (Google Artifact Registry)
- **Service**: `napistu-mcp-server` (Cloud Run)

## Development Workflow

### Local Development
```bash
# Quick validation
git push origin feature-branch  # Triggers test.yml

# Full testing
git push origin main  # Triggers ci.yml → version_release.yml → release.yml → deploy.yml
```

This pipeline ensures that every code change goes through comprehensive testing before reaching production, while maintaining a live, cost-effective MCP server for AI agents and research tools to access Napistu's documentation and capabilities.

## Extras

### Debugging MCP Server Deployments
```bash
# Test live server
python -m napistu.mcp health --url https://napistu-mcp-server-844820030839.us-west1.run.app

# Compare local vs production
python -m napistu.mcp compare --local-url http://127.0.0.1:8765 --remote-url https://napistu-mcp-server-844820030839.us-west1.run.app
```

### Docker Image Cleanup in Artifact Registry

To limit cost only the most recent handful of images are saved in Artifact Registry. Here is the `cleanup-policy.json`:

```json
[
  {
    "name": "keep-latest",
    "action": {"type": "Keep"},
    "condition": {
      "tagState": "tagged",
      "tagPrefixes": ["latest"]
    }
  },
  {
    "name": "keep-most-recent-arm",
    "action": {"type": "Keep"},
    "condition": {
      "tagState": "tagged",
      "tagPrefixes": ["arm64-"]
    },
    "mostRecentVersions": {
      "keepCount": 1
    }
  },
  {
    "name": "keep-recent-versions",
    "action": {"type": "Keep"},
    "mostRecentVersions": {
      "keepCount": 5
    }
  },
  {
    "name": "delete-untagged",
    "action": {"type": "Delete"},
    "condition": {
      "tagState": "untagged",
      "olderThan": "7d"
    }
  }
]
```

To see the current policy:

```bash
gcloud artifacts repositories describe napistu-images \
  --location=us-west1
```

To update the cleanup policy:

```bash
gcloud artifacts repositories set-cleanup-policies napistu-images \
  --location=us-west1 \
  --policy=cleanup-policy.json
```
