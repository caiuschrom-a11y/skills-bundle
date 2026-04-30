---
name: mcp-bootstrap
description: Scaffold a new Claude MCP (Model Context Protocol) server with tool/resource/prompt templates, pyproject.toml, and a working hello-world entry point. Aimed at indie devs shipping niche MCPs.
---

# /mcp-bootstrap

When invoked, ask the user for:
1. Server name (slug, e.g. `weather-noaa`)
2. One-line purpose
3. List of tools they want to ship (just names)

Then:

## Files to create

```
<slug>/
├── pyproject.toml              # mcp + httpx deps
├── README.md                   # template doc
├── src/
│   ├── __init__.py
│   ├── server.py               # MCP server entry
│   └── tools/
│       ├── __init__.py
│       └── <tool_name>.py      # one file per tool
└── tests/
    └── test_server.py
```

## server.py template

Use the official MCP SDK:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("<slug>")

@mcp.tool()
async def <tool_name>(arg: str) -> str:
    """Tool description."""
    return f"hello from {arg}"

if __name__ == "__main__":
    mcp.run()
```

## pyproject.toml template

```toml
[project]
name = "<slug>"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["mcp>=1.0", "httpx>=0.27"]

[project.scripts]
<slug> = "src.server:mcp.run"

[build-system]
requires = ["setuptools>=68.0"]
build-backend = "setuptools.build_meta"
```

## Output

After scaffolding:
1. Print the file tree
2. Print install instructions: `pip install -e .` then add to `mcp config` JSON
3. Print test instruction: `python -m src.server` should start the stdio server

## Constraints

- Don't OVERWRITE an existing dir; refuse if `<slug>/` exists.
- Stay under 30 lines per template file — these are starting points.
- Use the FastMCP idiom (decorator-based), not manual JSON-RPC.
