Napistu has an Model Context Protocol (MCP) server which allows AI tools to easily comb through its documentation, codebase, and call key functions. Its core functionality is included in the `napistu.mcp` subpackage which can be installed with:

```bash
uv pip install 'napistu[mcp]'
```

## Components

Napistu MCP server functionality is divided into multiple components which can be included or excluded from a given server:

- `codebase` describes the modules, functions, and classes in the `napistu-py` package. This information is extracted from the [Napistu Read the Docs site](https://napistu.readthedocs.io/en/latest/index.html). We elected to use this approach over indexing a local codebase (e.g., with Sphinx) because Napistu is a multi repository project and it may be annoying to pull the codebase into the same place in the future. The current approach is quick (runs in under a minute) and will allow us to index multiple packages within or outside the Napistu project (e.g., we could index igraph).
- `documentation` aggregates the major sources of documentation for the project
    - READMEs - directly read as markdown from GitHub raw urls
    - Issues & PRs - read using the GitHub Python package from all project repositories
    - Wiki - loads the markdown pages from this Wiki
- `execution` is meant to access and modify a user's Python environment. The scope and utility of this functionality is still being evaluated.  Minimally, this could involve registering an `sbml_dfs` object and easily querying its attributes and structure. e.g., what species is BRCA. More ambitiously, we could expose methods for querying network graphs to support automated scientists.
- `tutorials` indexes the Jupyter notebooks in [tutorials](https://github.com/napistu/napistu/tree/main/tutorials). This involves downloading notebooks from raw GitHub urls and reading them as markdown using `nbformat`. Notebooks are cached locally in a `napistu_data` directory. This approach was used over reading local files because the mcp server can be run with just that `napistu-py` package and this approach avoids the need to clone the `napistu` repository into the serving environment. 

## Profiles

Different use cases will require different subsets of components. The components to include in an MCP server are defined in the `napistu.mcp.profile.ServerProfile`. A profile can be generated using `napistu.mcp.profile.get_profile` which takes a profile name and overrides as arguments. Profile names ("local" (execution), "remote" (codebase + documentation + tutorials), and "full" (codebase + documentation + execution + tutorials) provide basic templates while the overrides (e.g., enable_documentation) allow for further configuration.

The two main use cases we're supporting with MCP server are:
- **local** - this functionality is in early development but it could enable agents to access and modify user's Python environments.
- **remote** - the plan is to host a remote server which can serve Napistu documentation as endpoints which will be easily used by agentic tools like Cursor.

## Setting up a Server

### Registering components

`napistu.mcp.server.create_server` uses an `napistu.mcp.profile.ServerProfile` and `FastMCP` settings (e.g., host and port) to create a `fastmcp.FastMCP` object. Then, resources and tools for each of the components are registered so they are accessible by the MCP server. Resources and tools are defined in a `register_components` function in each components module (e.g., documentation.register_components(mcp)` would register the documentation components. Individual components can be quite diverse, but the two categories used by Napistu are:

- *resources* registers API endpoints For example, `get_module_details` registers an endpoint, "napistu://codebase/modules/{module_name}", which can be used to query module-level information. 
- *tools* behave much more likely standard Python functions. Most take an argument like as `function_name` and read from global dictionaries pull out relevant information. The globals that are used are:
    - component-level dicts storing results from component initialization (see below). For example, `_codebase_cache` contains a dict for `modules`, `classes` and `functions` which can be accessed during resource registration and on-the-fly tool use.
}
    - **_session_context** used by the `execution` component to access functions by name
    - **_session_object** used by the `execution` component to access object

### Initializing components

Having defined what the server can do during component registration, `napistu.mcp.server.initialize_components` will now use the `ServerProfile` to populate the component-level caches of the enabled components. This is done by calling the `initialize_components` function for each enabled component. As an example, the `initialize_components` function for the `codebase` component looks like:

```python
async def initialize_components(mcp: FastMCP) -> bool:
    """
    Initialize codebase components.
    """
    global _codebase_cache

    # Load documentation from the ReadTheDocs API
    _codebase_cache["modules"] = await codebase_utils.read_read_the_docs(NAPISTU_PY_READTHEDOCS_API)

    # Extract functions and classes from the modules
    _codebase_cache["functions"], _codebase_cache["classes"] = codebase_utils.extract_functions_and_classes_from_modules(_codebase_cache["modules"])

    return True
```

Each component has a separate utility library (e.g., `codebase_utils.py`) which contains component-level ETL functions.
