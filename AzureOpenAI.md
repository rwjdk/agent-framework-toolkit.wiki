[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.AzureOpenAI) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/AgentFrameworkToolkit/tree/main/src/AgentFrameworkToolkit.AzureOpenAI/README.md)

## Features
- AgentFactory (`AzureOpenAIAgentFactory`)
- AIToolsFactory integration (tools in `AgentOptions.Tools`)
- EmbeddingFactory (`AzureOpenAIEmbeddingFactory`)
- BatchRunner (`AzureOpenAIBatchRunner`)
- OpenAI-style reasoning settings and `ClientType` (ChatClient or ResponsesApi)

## Package
`dotnet add package AgentFrameworkToolkit.AzureOpenAI`

## Quick start
```cs
AzureOpenAIAgentFactory agentFactory = new("<endpoint>", "<apiKey>");
AzureOpenAIAgent agent = agentFactory.CreateAgent(new AgentOptions
{
    Model = "gpt-5",
    ReasoningEffort = OpenAIReasoningEffort.Low,
    Instructions = "You are a nice AI"
});

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

> [!NOTE]
> In Azure OpenAI, `Model` refers to your deployment name, not the model id.

## Embeddings
```cs
AzureOpenAIEmbeddingFactory embeddingFactory = new("<endpoint>", "<apiKey>");
IEmbeddingGenerator<string, Embedding<float>> generator =
    embeddingFactory.GetEmbeddingGenerator("text-embedding-3-small");
Embedding<float> embedding = await generator.GenerateAsync("Hello");
```

## Connection options
- `Endpoint` (required)
- `ApiKey` or `Credentials` (TokenCredential) for RBAC
- `NetworkTimeout`
- `DefaultClientType`
- `AutoCorrectFoundryEndpoint` (optional, defaults to `true`)
- `AdditionalAzureOpenAIClientOptions`

## Dependency injection
```cs
builder.Services.AddAzureOpenAIAgentFactory("<endpoint>", "<apiKey>");
builder.Services.AddAzureOpenAIAgentFactory(new AzureOpenAIConnection
{
    Endpoint = "<endpoint>",
    ApiKey = "<apiKey>"
});

builder.Services.AddAzureOpenAIEmbeddingFactory("<endpoint>", "<apiKey>");
```

## Notes
- See [AgentFactories](AgentFactories) for shared agent options and middleware.
- See [EmbeddingFactories](EmbeddingFactories) for additional embedding examples.
- See [AIToolsFactory](AIToolsFactory) for tool creation and MCP support.
- See [BatchRunners](BatchRunners) for Azure OpenAI batch jobs.
