Napistu has an Model Context Protocol (MCP) server which allows AI tools to easily comb through its documentation, codebase, and call key functions. Its core functionality is included in the `napistu.mcp` subpackage which can be installed with:

```bash
uv pip install 'napistu[mcp]'
```

Napistu MCP server functionality is divided into multiple components which can be included or excluded from a given server:

- `codebase` describes the modules, functions, and classes in the `napistu-py` package. This information is extracted from the [Napistu Read the Docs site](https://napistu.readthedocs.io/en/latest/index.html). We elected to use this approach over indexing a local codebase (e.g., with Sphinx) because Napistu is a multi repository project and it may be annoying to pull the codebase into the same place in the future. The current approach is quick (runs in under a minute) and will allow us to index multiple packages within or outside the Napistu project (e.g., we could index igraph).
- `documentation` aggregates the major sources of documentation for the project
    - READMEs - directly read as markdown from GitHub raw urls
    - Issues & PRs - read using the GitHub Python package from all project repositories
    - Wiki - loads the markdown pages from this Wiki
- `execution` is meant to access and modify a user's Python environment. The scope and utility of this functionality is still being evaluated.  Minimally, this could involve registering an `sbml_dfs` object and easily querying its attributes and structure. e.g., what species is BRCA. More ambitiously, we could expose methods for querying network graphs to support automated scientists.
- `tutorials` indexes the Jupyter notebooks in [tutorials](https://github.com/napistu/napistu/tree/main/tutorials). This involves downloading notebooks from raw GitHub urls and reading them as markdown using `nbformat`. Notebooks are cached locally in a `napistu_data` directory. This approach was used over reading local files because the mcp server can be run with just that `napistu-py` package and this approach avoids the need to clone the `napistu` repository into the serving environment. 

 can be configured in multiple ways to support multiple use cases. These configurations 

Two key use cases are:

- Remote 


MCP services
- resource
- tools

Workflow
