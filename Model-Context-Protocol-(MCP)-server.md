Napistu has an Model Context Protocol (MCP) server which allows AI tools to easily comb through its documentation, codebase, and call key functions. Its core functionality is included in the `napistu.mcp` subpackage which can be installed with:

```bash
uv pip install 'napistu[mcp]'
```

Napistu MCP server functionality is divided into multiple components which can be included or excluded from a given server:

- `codebase` describes the modules, functions, and classes in the `napistu-py` package. This information is extracted from the [Napistu Read the Docs site](https://napistu.readthedocs.io/en/latest/index.html). We elected to use this approach over indexing a local codebase (e.g., with Sphinx) because Napistu is a multi repository project and it may be annoying to pull the codebase into the same place in the future. The current approach is quick (runs in under a minute) and will allow us to index multiple packages within or outside the Napistu project (e.g., we could index igraph).
- `documentation` aggregates the major sources of documentation for the project
    - READMEs - directly read as markdown from GitHub raw urls
    - Issues & PRs - read using the GitHub Python package from all project repositories

- `execution`
- `tutorials`

 can be configured in multiple ways to support multiple use cases. These configurations 

Two key use cases are:

- Remote 