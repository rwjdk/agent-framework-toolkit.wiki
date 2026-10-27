[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Groq) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.Groq/README.md)

## Features
- AgentFactory (`GroqAgentFactory`)
- AIToolsFactory integration (tools in `AgentOptions.Tools`)
- OpenAI-compatible Chat Completions and Responses API support
- Model constants in `GroqChatModels`

## Package
`dotnet add package AgentFrameworkToolkit.Groq`

## Quick start
```cs
GroqAgentFactory agentFactory = new("<apiKey>");
GroqAgent agent = agentFactory.CreateAgent(GroqChatModels.GptOss20B);

AgentResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response.Text);
```

## Connection options
- `ApiKey` (required)
- `Endpoint` (optional, defaults to `https://api.groq.com/openai/v1`)
- `NetworkTimeout`
- `DefaultClientType` (ChatClient by default)
- `AdditionalOpenAIClientOptions`

## Dependency injection
```cs
builder.Services.AddGroqAgentFactory("<apiKey>");
builder.Services.AddGroqAgentFactory(new GroqConnection
{
    ApiKey = "<apiKey>",
    NetworkTimeout = TimeSpan.FromMinutes(5),
    DefaultClientType = ClientType.ResponsesApi
});
```

## Notes
- Groq uses an OpenAI-compatible endpoint and the shared `AgentFrameworkToolkit.OpenAI.AgentOptions` configuration surface.
- Preview model constants can be discontinued at short notice; check the [Groq model catalog](https://console.groq.com/docs/models) before relying on one in production.
- See [AgentFactories](AgentFactories) for shared agent options and middleware.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.
