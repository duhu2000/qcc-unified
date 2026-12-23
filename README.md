# 企查查 Qichacha MCP

[English](README.en.md) · [企查查智能体数据平台](https://agent.qcc.com/) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.qcc.agent%2Fqcc-unified/versions/latest)

本仓库提供企查查远程 MCP 服务的接入文档和公开元数据。服务由企查查托管，仓库不包含服务端源码。

## 连接

1. 在支持 Streamable HTTP 和 OAuth 的 MCP 客户端中新建远程服务，名称填写 `qcc-unified`，地址填写 `https://agent.qcc.com/mcp/unified/stream`。支持 JSON 导入的客户端可参考 [mcp.json](mcp.json)。
2. 在 MCPHub 中选择个人 OAuth，启用动态客户端注册，确认回调地址与部署地址、端口一致。使用浏览器登录企查查并确认授权，无需手工填写 API Key。
3. 返回客户端，刷新工具目录。可先查看历史股东工具的参数定义，再按需查询。用户权限、服务规则及费用以企查查平台为准。

## 数据范围

企业工商与股权、司法与经营风险、知识产权、经营动态、董监高及历史信息。适用于企业尽调、客户和供应商核验。可用工具随授权范围变化。

请勿在公开讨论中粘贴令牌、授权回调链接或企业查询结果。
