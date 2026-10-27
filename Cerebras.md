[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Cerebras) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.Cerebras/README.md)

## Features
- AgentFactory (`CerebrasAgentFactory`)
- AIToolsFactory integration (tools in `AgentOptions.Tools`)
- OpenAI-compatible chat completions support

## Package
`dotnet add package AgentFrameworkToolkit.Cerebras`

## Quick start
```cs
CerebrasAgentFactory agentFactory = new("<apiKey>");
CerebrasAgent agent = agentFactory.CreateAgent(new AgentOptions
{
    Model = CerebrasChatModels.GptOss120B,
    Instructions = "You are a nice AI"
});

AgentResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Connection options
- `ApiKey` (required)
- `Endpoint` (optional, defaults to Cerebras)
- `NetworkTimeout`
- `DefaultClientType`
- `AdditionalOpenAIClientOptions`

## Dependency injection
```cs
builder.Services.AddCerebrasAgentFactory("<apiKey>");
builder.Services.AddCerebrasAgentFactory(new CerebrasConnection
{
    ApiKey = "<apiKey>",
    NetworkTimeout = TimeSpan.FromMinutes(5)
});
```

## Notes
- Cerebras currently uses the OpenAI Chat Completions style endpoint in this toolkit integration.
- `ClientType.ResponsesApi` is not supported for Cerebras and will fail at runtime.
- See [AgentFactories](AgentFactories) for shared agent options and middleware.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.
