[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Google) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/AgentFrameworkToolkit/tree/main/src/AgentFrameworkToolkit.Google/README.md)

## Features
- AgentFactory (`GoogleAgentFactory`)
- AIToolsFactory integration (tools in `GoogleAgentOptions.Tools`)
- Thinking budget via `ThinkingBudget`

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

## Connection options
- `ApiKey` (required)
- `Adapter` (`IPlatformAdapter`, optional)

## Dependency injection
```cs
builder.Services.AddGoogleAgentFactory("<apiKey>");
builder.Services.AddGoogleAgentFactory(new GoogleConnection
{
    ApiKey = "<apiKey>"
});
```

## Notes
- See [AgentFactories](AgentFactories) and [AIToolsFactory](AIToolsFactory) for shared options.
