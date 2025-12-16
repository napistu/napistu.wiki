Napistu has a Model Context Protocol (MCP) server which allows AI tools to easily comb through its documentation, codebase, and call key functions.

## 🌐 Production MCP Server

A documentation server is deployed to Google Cloud Run as part of our [[Github Actions Workflows](https://github.com/napistu/napistu/wiki/GitHub-Actions-napistu%E2%80%90py#5-deploy-workflow-deployyml--new)](https://github.com/napistu/napistu/wiki/GitHub-Actions-napistu%E2%80%90py#5-deploy-workflow-deployyml--new). Cursor, Claude and other GenAI tools can be directly configured to use this service.

The service is available at: https://napistu-mcp-server-844820030839.us-west1.run.app

A json config which works for Claude Desktop and Cursor is:

```json
{
    "mcpServers": {
      "napistu": {
        "command": "npx", 
        "args": ["mcp-remote", "https://napistu-mcp-server-844820030839.us-west1.run.app/mcp/"]
      }
    }
  }
```

## Creating local MCP servers or clients.

The core functionality for creating and querying MCP servers is included in the `napistu.mcp` subpackage which can be installed with:

```bash
uv pip install 'napistu[mcp]'
```

A FastMCP server or client can then be created using the `napistu.mcp` CLI. Here are some useful commands; detailed documentation can be found below.

```bash
# Start full development server (all components)
napistu-mcp server full

# Quick health check on local development server (in another terminal)
napistu-mcp health --local

# Quick health check on the remote docs server
napistu-mcp health --production
```

## Components

Napistu MCP server functionality is divided into multiple components which can be included or excluded from a given server:

**codebase** describes the modules, functions, and classes in the napistu-py package. This information is extracted from the Napistu Read the Docs site. We elected to use this approach over indexing a local codebase (e.g., with Sphinx) because Napistu is a multi repository project and it may be annoying to pull the codebase into the same place in the future. The current approach is quick (runs in under a minute) and will allow us to index multiple packages within or outside the Napistu project (e.g., we could index igraph).

**documentation** aggregates the major sources of documentation for the project
- READMEs - directly read as markdown from GitHub raw urls
- Issues & PRs - read using the GitHub Python package from all project repositories
- Wiki - loads the markdown pages from this Wiki

**execution** is meant to access and modify a user's Python environment. The scope and utility of this functionality is still being evaluated. Minimally, this could involve registering an sbml_dfs object and easily querying its attributes and structure. e.g., what species is BRCA. More ambitiously, we could expose methods for querying network graphs to support automated scientists.

**tutorials** indexes the Jupyter notebooks in tutorials. This involves downloading notebooks from raw GitHub urls and reading them as markdown using nbformat. Notebooks are cached locally in a napistu_data directory. This approach was used over reading local files because the mcp server can be run with just that napistu-py package and this approach avoids the need to clone the napistu repository into the serving environment.

**health** provides server monitoring and diagnostics capabilities. This component is always enabled and monitors the status of all other components. It exposes a `napistu://health` resource that returns JSON with overall server status, individual component health, timestamp, and version information. The health component initializes last and performs status checks on all enabled components to ensure they loaded properly.

## Semantic Search
Napistu MCP server includes AI-powered semantic search capabilities using ChromaDB and sentence transformers. This enables natural language queries across documentation, tutorials, and codebase content. All components share a single vector database with separate collections for documentation (wiki pages, READMEs, GitHub issues/PRs), tutorials (Jupyter notebook content), and codebase (API documentation, function signatures, class definitions).

Content is automatically processed for optimal search performance through smart chunking of long documents at markdown headers and paragraph boundaries, individual method embeddings with class context for code documentation, and structured processing that combines issues/PRs titles with bodies. The server supports both semantic search using AI embeddings for natural language queries and exact keyword matching as a fallback, with the ability to search specific collections or across all content.

## Architecture

The MCP server uses a **component-based architecture** where each component is implemented as a class that encapsulates its state, initialization, and registration logic.

### Component Classes

Each component follows a standardized pattern based on abstract base classes:

- **`ComponentState`** - Manages component data and provides standardized health checking
- **`MCPComponent`** - Handles initialization and registration with the MCP server

This architecture provides:
- **Consistent health monitoring** - All components report status in a standardized format
- **Graceful degradation** - Components can fail partially without breaking the entire server
- **Better error handling** - Initialization errors are tracked and reported per-component
- **Easier testing** - Components can be instantiated and tested independently

### Component Lifecycle

1. **Creation** - Components are created via `get_component()` (or `create_component()` for execution)
2. **Initialization** - `safe_initialize()` loads data and handles errors consistently
3. **Registration** - `register()` adds resources and tools to the MCP server
4. **Health Monitoring** - Components provide real-time health status via their state objects

## Profiles

Different use cases will require different subsets of components. The components to include in an MCP server are defined in the `napistu.mcp.profile.ServerProfile`. A profile can be generated using `napistu.mcp.profile.get_profile` which takes a profile name and overrides as arguments. Profile names ("execution" (execution), "docs" (codebase + documentation + tutorials), and "full" (codebase + documentation + execution + tutorials) provide basic templates while the overrides (e.g., enable_documentation) allow for further configuration.

The three main use cases we're supporting with MCP server are:

- **execution** - this functionality is in early development but it could enable agents to access and modify user's Python environments.
- **docs** - hosts the live Cloud Run server serving Napistu documentation to AI agents and research tools.
- **full** - combines all components for comprehensive local development and testing.

## Setting up a Server

### Component Registration

`napistu.mcp.server.create_server` uses a `napistu.mcp.profile.ServerProfile` and FastMCP settings (e.g., host and port) to create a `fastmcp.FastMCP` object. Components are created and registered using the new class-based approach:

```python
# Example component registration
if config["enable_documentation"]:
    documentation_component = documentation.get_component()
    documentation_component.register(mcp)

# Special handling for execution component
if config["enable_execution"]:
    execution_component = execution.create_component(
        session_context=config["session_context"],
        object_registry=config["object_registry"],
    )
    execution_component.register(mcp)
```

Individual components define two types of endpoints:

**resources** register API endpoints. For example, get_module_details registers an endpoint, "napistu://codebase/modules/{module_name}", which can be used to query module-level information.

**tools** behave much more like standard Python functions. Most take arguments and read from component state to provide relevant information.

### Component Initialization

`napistu.mcp.server.initialize_components` uses the ServerProfile to initialize all enabled components. Each component's `safe_initialize()` method handles:

- Loading external data (ReadTheDocs API, GitHub, etc.)
- Populating component state
- Error handling and status tracking
- Graceful degradation on partial failures

For example, the codebase component initialization:

```python
async def initialize(self) -> bool:
    """Initialize codebase component by loading documentation from ReadTheDocs."""
    try:
        # Load documentation from the ReadTheDocs API
        modules = await codebase_utils.read_read_the_docs(NAPISTU_PY_READTHEDOCS_API)
        self.state.codebase_cache["modules"] = modules
        
        # Extract functions and classes from the modules
        functions, classes = codebase_utils.extract_functions_and_classes_from_modules(modules)
        self.state.codebase_cache["functions"] = functions
        self.state.codebase_cache["classes"] = classes
        
        return len(modules) > 0
    except Exception as e:
        logger.error(f"Failed to load codebase documentation: {e}")
        return False
```

Each component has a separate utility library (e.g., codebase_utils.py) which contains component-level ETL functions.

## Command Line Interface

Napistu provides a comprehensive CLI for managing MCP servers and clients through the `napistu-mcp` command.

### Server Commands

Start MCP servers with different configurations:

```bash
# Start server with preset configurations
napistu-mcp server start --profile docs --local

# Start local development server (execution components only)
napistu-mcp server local

# Start full development server (all components)
napistu-mcp server full

# Custom manual configuration (requires all parameters)
napistu-mcp server start --profile full --host 127.0.0.1 --port 8765 --server-name my-server
```

### Client Commands

Test and interact with running MCP servers:

```bash
# Quick health checks with presets
napistu-mcp health --local
napistu-mcp health --production

# List all available resources
napistu-mcp resources --local
napistu-mcp resources --production

# Read a specific resource
napistu-mcp read "napistu://health" --local
napistu-mcp read "napistu://codebase/summary" --production

# Read and save resource to file
napistu-mcp read "napistu://codebase/summary" --production --output codebase.txt

# Compare local and production servers
napistu-mcp compare

# Semantic search
napistu-mcp search documentation "How can i merge systematic identifiers?" --show-scores --local
```

### Available Resources

The MCP server exposes several resources depending on enabled components:

- `napistu://health` - Server health status and component diagnostics
- `napistu://documentation/summary` - Aggregated documentation summary
- `napistu://codebase/summary` - Codebase structure and API overview
- `napistu://tutorials/index` - Available tutorials and notebooks
- `napistu://execution/registry` - Execution environment registry (local profile)
- `napistu://execution/environment` - Python environment information (local profile)

## Client Library

For programmatic access, Napistu provides client functions in `napistu.mcp.client`:

```python
from napistu.mcp.client import check_server_health, list_server_resources, read_server_resource, call_server_tool, search_component
from napistu.mcp.config import local_client_config, production_client_config

# Health check (production server)
config = production_client_config()
health = await check_server_health(config)
print(f"Server status: {health['status']}")

# List resources
config = local_client_config()
resources = await list_server_resources(config)
for resource in resources:
    print(f"Available: {resource.uri}")

# Read specific resource  
config = local_client_config()
content = await read_server_resource("napistu://health", config)

# Search using the unified component interface
result = await search_component("codebase", "SBML_dfs validation methods", config=config)

# Call any MCP tool directly  
result = await call_server_tool(
    "search_documentation",
    {"query": "what does Napistu mean?", "search_type": "semantic"},
    config
)
```

## Web chat

To support the [napistu.com](napistu.com) chatbot, the MCP server can expose chat functionality with `enable_chat` in its profile. This exposes three endpoints. These can be easily tested with curl by substituting the appropriate server address (local: "http://127.0.0.1:8765"), (production: "https://napistu-mcp-server-844820030839.us-west1.run.app"):

```bash
# for usage
curl https://napistu-mcp-server-844820030839.us-west1.run.app/api/stats

# for health
curl https://napistu-mcp-server-844820030839.us-west1.run.app/api/health

# for chat
curl -X POST <<SERVER>/api/chat \
  -H "Content-Type: application/json" \
  -d '{"content": "How do I install Napistu?"}'
```


## Health Monitoring

The server provides comprehensive health monitoring through component state tracking:

### Health Status Levels

- **`healthy`** - Component loaded data successfully and is functioning
- **`inactive`** - Component initialized but has no data (not necessarily an error)
- **`unavailable`** - Component failed to initialize due to errors
- **`initializing`** - Component is still loading (temporary state)

### Health Details

Each component provides specific health information which we can see with

```bash
napistu-mcp read "napistu://health" --local
```

```json
{
  "status": "healthy",
  "components": {
    "documentation": {
      "status": "healthy",
      "readme_count": 4,
      "wiki_pages": 12,
      "issues_repos": 3,
      "prs_repos": 3,
      "total_sections": 22
    },
    "codebase": {
      "status": "healthy",
      "modules_count": 81,
      "classes_count": 24,
      "functions_count": 503,
      "total_items": 608
    },
    "tutorials": {
      "status": "healthy",
      "tutorial_count": 8,
      "tutorial_ids": [
        "adding_data_to_graphs",
        "downloading_pathway_data",
        "creating_a_napistu_graph",
        "merging_models_into_a_consensus",
        "r_based_network_visualization",
        "suggesting_mechanisms_with_networks",
        "understanding_sbml_dfs",
        "working_with_genome_scale_networks"
      ]
    },
    "execution": {
      "status": "initializing",
      "message": "Component not created"
    },
    "semantic_search": {
      "status": "healthy",
      "collections": [
        "documentation",
        "codebase",
        "tutorials"
      ],
      "total_collections": 3
    }
  },
  "last_check": "2025-08-16T02:44:48.449863",
  "timestamp": "2025-08-16T02:44:48.449859",
  "version": "0.5.4"
}
```

## Transport and Protocol

The Napistu MCP server uses FastMCP's streamable-http transport, which implements the MCP protocol over HTTP with Server-Sent Events for streaming responses. The server:

- Listens on HTTP endpoints (default: `http://127.0.0.1:8765` local, production: `https://napistu-mcp-server-844820030839.us-west1.run.app`)
- Uses the `/mcp/` path for MCP protocol communication
- Maintains session state for connected clients
- Supports both JSON-RPC requests and streaming responses

This design allows multiple clients to connect simultaneously and provides compatibility with standard MCP client libraries while supporting advanced streaming capabilities for large responses.

## Cloud Run Deployment

The production server runs on Google Cloud Run and is automatically deployed via CI/CD when versions are updated. The server uses the "docs" profile by default, enabling documentation, codebase, and tutorials components while excluding execution components for security reasons.

## Troubleshooting

### Common Issues

**Connection failures**: Ensure the server is running and accessible on the specified host/port. The health check command is useful for testing connectivity:

```bash
# Local server
napistu-mcp health --local

# Production server
napistu-mcp health --production
```

**Component initialization errors**: Check server logs during startup. Component initialization happens asynchronously and errors are logged with specific component names. Use the health endpoint to see detailed component status:

```bash
napistu-mcp read "napistu://health" --local
```

**Resource not found**: Use the resources command to see available endpoints:

```bash
napistu-mcp resources --production
```

**Poor search results**: Try different phrasings for semantic search, or use exact search for precise keyword matching. Semantic search works best with natural language questions rather than single keywords.

### Development Workflow

For local development and debugging:

1. Start a full server: napistu-mcp server full
2. Check health: napistu-mcp health --local
3. List available resources: napistu-mcp resources --local
4. Test specific functionality: napistu-mcp read "napistu://codebase/summary" --local

For production deployment, the docs profile runs automatically on Cloud Run. See the [[[CI/CD documentation](https://github.com/napistu/napistu/wiki/GitHub-Actions-napistu%E2%80%90py#5-deploy-workflow-deployyml--new)](https://github.com/napistu/napistu/wiki/GitHub-Actions-napistu%E2%80%90py#5-deploy-workflow-deployyml--new)] for deployment details.