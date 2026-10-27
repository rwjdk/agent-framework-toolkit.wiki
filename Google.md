[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Google) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.Google/README.md)

## Features
- AgentFactory (`GoogleAgentFactory`)
- AIToolsFactory integration (tools in `GoogleAgentOptions.Tools`)
- EmbeddingFactory (`GoogleEmbeddingFactory`)
- Thinking controls via `ThinkingBudget` (Gemini < 3) or `ThinkingLevel` + `IncludeThoughts` (Gemini 3+)

## Package
`dotnet add package AgentFrameworkToolkit.Google`

## Quick start
```cs
GoogleAgentFactory agentFactory = new("<apiKey>");
GoogleAgent agent = agentFactory.CreateAgent(new GoogleAgentOptions
{
    Model = "gemini-2.5-flash",
    ThinkingBudget = 5000,
    Instructions = "You are a nice AI"
});

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Embeddings
```cs
GoogleEmbeddingFactory embeddingFactory = new("<apiKey>");
IEmbeddingGenerator<string, Embedding<float>> generator =
    embeddingFactory.GetEmbeddingGenerator("gemini-embedding-001", dimensions: 3072);
Embedding<float> embedding = await generator.GenerateAsync("Hello");
```

## Connection options
- `ApiKey` (Gemini API key, optional depending on usage)
- `VertexAI` (optional, use Vertex AI APIs)
- `Credential` (Vertex-only, optional)
- `Project` (Vertex-only, optional)
- `Location` (Vertex-only, optional)
- `NetworkTimeout` (optional)
- `HttpOptions` (optional)

## Google-specific agent options
- `ThinkingBudget` for Gemini versions before Gemini 3.
- `ThinkingLevel` and `IncludeThoughts` for Gemini 3+.

## Dependency injection
```cs
builder.Services.AddGoogleAgentFactory("<apiKey>");
builder.Services.AddGoogleAgentFactory(new GoogleConnection
{
    ApiKey = "<apiKey>"
});

builder.Services.AddGoogleEmbeddingFactory("<apiKey>");
```

## Notes
- See [AgentFactories](AgentFactories) and [AIToolsFactory](AIToolsFactory) for shared options.
- See [EmbeddingFactories](EmbeddingFactories) for additional embedding examples.
