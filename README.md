# MCP Bridge 🌉

> Universal MCP server gateway — connect any API as an MCP tool in seconds.

## Overview

MCP Bridge is a TypeScript + gRPC gateway that converts any REST/gRPC/GraphQL API into MCP-compatible tools without writing a single line of server code.

## Features

- 🔌 **Zero-code** — YAML-based API-to-MCP mapping
- 🌐 **Multi-transport** — STDIO, SSE, Streamable HTTP
- 🔒 **Auth** — Built-in OAuth, API key, and JWT support
- 📊 **Monitoring** — Built-in token usage and latency tracking
- 🔄 **Hot reload** — Update tool definitions without restart

## Example

```yaml
# api-to-mcp.yaml
tools:
  search_packages:
    url: https://registry.npmjs.org/-/v1/search
    method: GET
    params:
      text: "{query}"
    output: items[].package.name
```

## License

MIT
