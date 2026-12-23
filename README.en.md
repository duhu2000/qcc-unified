# Qichacha MCP

[中文](README.md) · [Qichacha](https://agent.qcc.com/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.qcc.agent%2Fqcc-unified/versions/latest)

This repository contains public metadata and connection instructions for Qichacha’s hosted MCP service. Server source code is not included.

## Connect

1. Add a remote Streamable HTTP server named `qcc-unified` at `https://agent.qcc.com/mcp/unified/stream` in an OAuth-capable client. See [mcp.json](mcp.json) for a sample configuration.
2. In MCPHub, choose personal OAuth and enable dynamic client registration. Check the callback host and port, then sign in to Qichacha in your browser and authorize access. No manual API key is needed.
3. Refresh the tool list and inspect a tool schema before running a query. Available tools and fees depend on your account and service terms.

Use the service for supplier screening and due diligence across company registration and ownership, legal and operating risks, intellectual property, business activity, executives and historical records.

Keep tokens, callback URLs and query results out of public discussions.
