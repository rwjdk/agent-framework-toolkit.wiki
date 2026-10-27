[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.XAI) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.XAI/README.md)

## Features
- AgentFactory (`XAIAgentFactory`)
- AIToolsFactory integration (tools in `AgentOptions.Tools`)
- OpenAI-style reasoning settings and `ClientType` (ChatClient or ResponsesApi)

## Package
`dotnet add package AgentFrameworkToolkit.XAI`

## Quick start
```cs
XAIAgentFactory agentFactory = new("<apiKey>");
XAIAgent agent = agentFactory.CreateAgent(new AgentOptions
{
    Model = "grok-4-1-fast-reasoning",
    ReasoningEffort = OpenAIReasoningEffort.Low,
    Instructions = "You are a nice AI"
});

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Connection options
- `ApiKey` (required)
- `Endpoint` (optional, defaults to `https://api.x.ai/v1`)
- `NetworkTimeout`
- `DefaultClientType`
- `AdditionalOpenAIClientOptions`

## Dependency injection
```cs
builder.Services.AddXAIAgentFactory("<apiKey>");
builder.Services.AddXAIAgentFactory(new XAIConnection
{
    ApiKey = "<apiKey>"
});
```

## Notes
- See [AgentFactories](AgentFactories) for shared options and middleware.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.
