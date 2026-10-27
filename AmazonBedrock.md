[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.AmazonBedrock) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.AmazonBedrock/README.md)

## Features
- AgentFactory (`AmazonBedrockAgentFactory`)
- AIToolsFactory integration (tools in `AmazonBedrockAgentOptions.Tools`)

## Package
`dotnet add package AgentFrameworkToolkit.AmazonBedrock`

## Quick start
```cs
using AgentFrameworkToolkit.AmazonBedrock;
using Amazon;
using Microsoft.Extensions.AI;

AmazonBedrockAgentFactory agentFactory = new(new AmazonBedrockConnection
{
    Region = RegionEndpoint.EUNorth1,
    ApiKey = "<your-bedrock-api-key>"
});

AmazonBedrockAgent agent = agentFactory.CreateAgent(new AmazonBedrockAgentOptions
{
    Model = "eu.anthropic.claude-haiku-4-5-20251001-v1:0",
    Instructions = "You are a helpful assistant",
    Tools = [AIFunctionFactory.Create((string city) => "sunny", "get_weather")]
});

AgentRunResponse response = await agent.RunAsync("Hello");
Console.WriteLine(response.Text);
```

## Connection options
- `Region` (`RegionEndpoint`, required)
- `ApiKey` (optional, bearer token)
- `NetworkTimeout` (optional)

## Dependency injection
```cs
builder.Services.AddAmazonBedrockAgentFactory(RegionEndpoint.EUNorth1, "<apiKey>");
builder.Services.AddAmazonBedrockAgentFactory(new AmazonBedrockConnection
{
    Region = RegionEndpoint.EUNorth1,
    ApiKey = "<apiKey>"
});
```

## Notes
- `ApiKey` is applied via the `AWS_BEARER_TOKEN_BEDROCK` environment variable (if not already defined).
- See [Connections](Connections) for shared credential guidance and connection patterns.
- See [AgentFactories](AgentFactories) for shared agent options and middleware.
- See [AIToolsFactory](AIToolsFactory) and [CommonTools](CommonTools) for tool creation.

