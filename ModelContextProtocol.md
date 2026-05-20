# Model Context Protocol

The `AgentFrameworkToolkit.Tools.ModelContextProtocol` package adds helpers for consuming MCP servers as `AITool` instances.

## Package
`dotnet add package AgentFrameworkToolkit.Tools.ModelContextProtocol`

## Remote MCP servers
```cs
AIToolsFactory aiToolsFactory = new();

await using McpClientTools remoteMcpClient =
    await aiToolsFactory.GetToolsFromRemoteMcpAsync("https://mcp.example.com");

IList<AITool> remoteMcpTools = remoteMcpClient.Tools;
```

## Local MCP servers
```cs
AIToolsFactory aiToolsFactory = new();

await using McpClientTools localMcpClient =
    await aiToolsFactory.GetToolsFromLocalMcpAsync("npx", ["@playwright/mcp@latest"]);

IList<AITool> localMcpTools = localMcpClient.Tools;
```

## Usage
The returned tools can be used with Agent Framework Toolkit agents or regular Microsoft Agent Framework `AIAgent` instances.

```cs
OpenAIAgent agent = agentFactory.CreateAgent(new AgentOptions
{
    Model = "gpt-5",
    Tools = remoteMcpTools
});
```

> [!WARNING]
> Keep the `McpClientTools` instance alive while the tools are in use and dispose it with `await using` when finished.

## Notes
- See [AIToolsFactory](AIToolsFactory) for the provider-independent tool factory.
- See [CommonTools](CommonTools) for built-in tools that do not require MCP.
