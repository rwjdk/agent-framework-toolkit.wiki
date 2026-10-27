[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.OpenRouter) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.OpenRouter/README.md)

## Features
- AgentFactory (`OpenRouterAgentFactory`)
- AIToolsFactory integration (tools in `AgentOptions.Tools`)
- EmbeddingFactory (`OpenRouterEmbeddingFactory`)
- OpenAI-style reasoning settings and `ClientType` (ChatClient or ResponsesApi)

## Package
`dotnet add package AgentFrameworkToolkit.OpenRouter`

## Quick start
```cs
OpenRouterAgentFactory agentFactory = new("<apiKey>");
OpenRouterAgent agent = agentFactory.CreateAgent(new AgentOptions
{
    Model = "openai/gpt-5",
    ReasoningEffort = OpenAIReasoningEffort.Low,
    Instructions = "You are a nice AI"
});

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Embeddings
```cs
OpenRouterEmbeddingFactory embeddingFactory = new("<apiKey>");
IEmbeddingGenerator<string, Embedding<float>> generator = embeddingFactory.GetEmbeddingGenerator("openai/text-embedding-3-small");
Embedding<float> embedding = await generator.GenerateAsync("Hello");
```

## Connection options
- `ApiKey` (required)
- `Endpoint` (optional, defaults to `https://openrouter.ai/api/v1`)
- `NetworkTimeout`
- `DefaultClientType`
- `AdditionalOpenAIClientOptions`

## Dependency injection
```cs
builder.Services.AddOpenRouterAgentFactory("<apiKey>");
builder.Services.AddOpenRouterAgentFactory(new OpenRouterConnection
{
    ApiKey = "<apiKey>"
});
```

## Notes
- See [AgentFactories](AgentFactories) for shared options and middleware.
- See [EmbeddingFactories](EmbeddingFactories) for more examples.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.