# Mistral

## Features
- AgentFactory (`MistralAgentFactory`)
- AIToolsFactory integration (tools in `MistralAgentOptions.Tools`)
- EmbeddingFactory (`MistralEmbeddingFactory`)

## Package
`dotnet add package AgentFrameworkToolkit.Mistral`

## Quick start
```cs
MistralAgentFactory agentFactory = new("<apiKey>");
MistralAgent agent = agentFactory.CreateAgent("mistral-small-latest");

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Embeddings
```cs
MistralEmbeddingFactory embeddingFactory = new("<apiKey>");
IEmbeddingGenerator<string, Embedding<float>> generator = embeddingFactory.GetEmbeddingGenerator();
Embedding<float> embedding = await generator.GenerateAsync(
    "Hello",
    options: new EmbeddingGenerationOptions { ModelId = ModelDefinitions.MistralEmbed });
```

## Connection options
- `ApiKey` (required)
- `NetworkTimeout` (optional)

## Dependency injection
```cs
builder.Services.AddMistralAgentFactory("<apiKey>");
builder.Services.AddMistralAgentFactory(new MistralConnection
{
    ApiKey = "<apiKey>",
    NetworkTimeout = TimeSpan.FromMinutes(5)
});
```

## Notes
- Mistral embeddings require the model id to be supplied in `EmbeddingGenerationOptions`.
- See [EmbeddingFactories](EmbeddingFactories) for more examples.
- See [AgentFactories](AgentFactories) and [AIToolsFactory](AIToolsFactory) for shared options.
