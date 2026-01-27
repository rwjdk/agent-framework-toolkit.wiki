[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Anthropic) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/AgentFrameworkToolkit/tree/main/src/AgentFrameworkToolkit.Anthropic/README.md)

## Features
- AgentFactory (`AnthropicAgentFactory`)
- AIToolsFactory integration (tools in `AnthropicAgentOptions.Tools`)
- Thinking budget via `BudgetTokens`
- Requires `MaxOutputTokens` on agent creation

## Package
`dotnet add package AgentFrameworkToolkit.Anthropic`

## Quick start
```cs
AnthropicAgentFactory agentFactory = new("<apiKey>");
AnthropicAgent agent = agentFactory.CreateAgent(new AnthropicAgentOptions
{
    Model = "claude-haiku-4-5",
    MaxOutputTokens = 2000,
    BudgetTokens = 1024,
    Instructions = "You are a nice AI"
});

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Connection options
- `ApiKey` (required)
- `NetworkTimeout` (optional)
- `Endpoint` (optional, override base URL)

## Dependency injection
```cs
builder.Services.AddAnthropicAgentFactory("<apiKey>");
builder.Services.AddAnthropicAgentFactory(new AnthropicConnection
{
    ApiKey = "<apiKey>",
    NetworkTimeout = TimeSpan.FromMinutes(5)
});
```

## Notes
- See [AgentFactories](AgentFactories) for shared agent options and middleware.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.
