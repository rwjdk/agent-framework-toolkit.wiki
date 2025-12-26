[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.GitHub) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/AgentFrameworkToolkit/tree/main/src/AgentFrameworkToolkit.GitHub/README.md)

## Features
- AgentFactory (`GitHubAgentFactory`)
- AIToolsFactory integration (tools in `GitHubAgentOptions.Tools`)
- Uses the GitHub Models inference endpoint (`models.github.ai/inference`)

## Package
`dotnet add package AgentFrameworkToolkit.GitHub`

## Quick start
```cs
GitHubAgentFactory agentFactory = new("<accessToken>");
GitHubAgent agent = agentFactory.CreateAgent("openai/gpt-5");

AgentRunResponse response = await agent.RunAsync("Hello World");
Console.WriteLine(response);
```

## Connection options
- `AccessToken` (required GitHub personal access token with Models access)
- `NetworkTimeout`
- `AdditionalAzureAIInferenceClientOptions`

## Dependency injection
```cs
builder.Services.AddGitHubAgentFactory("<accessToken>");
builder.Services.AddGitHubAgentFactory(new GitHubConnection
{
    AccessToken = "<accessToken>",
    NetworkTimeout = TimeSpan.FromMinutes(5)
});
```

## Notes
- Models are specified by provider/model id (for example `openai/gpt-5`).
- See [AgentFactories](AgentFactories) and [AIToolsFactory](AIToolsFactory) for shared options.
