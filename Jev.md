[![NuGet](https://img.shields.io/badge/NuGet-blue?style=for-the-badge)](https://www.nuget.org/packages/AgentFrameworkToolkit.Jev) [![README](https://img.shields.io/badge/-README-gray?style=for-the-badge)](https://github.com/rwjdk/agent-framework-toolkit/tree/main/src/AgentFrameworkToolkit.Jev/README.md)

## Features

- DecisionFactory (`JevDecisionFactory`)
- Shared `IDecisionFactory` contract for choices, probabilities, scores, and typed decisions
- Confidence, probability distributions, score descriptions, and token usage

## Package

`dotnet add package AgentFrameworkToolkit.Jev`

## Quick start

```cs
using AgentFrameworkToolkit.Decisions;
using AgentFrameworkToolkit.Jev;

IDecisionFactory decisionFactory = new JevDecisionFactory("<api-key>", "<decision-model>");

bool damaged = await decisionFactory.IsTrueAsync(new ProbabilityRequest
{
    Input = "The screen arrived shattered.",
    Question = "Is the product damaged?",
    Threshold = 0.7
});
```

Supply the model explicitly; there is no default model.

## Connection options

- `ApiKey` (required)
- `Endpoint` (defaults to `https://api.typesafe.ai/v1/systemone`)
- `NetworkTimeout` (optional per-request timeout)
- `HttpClientFactory` (optional caller-owned HTTP client)

```cs
JevDecisionFactory decisionFactory = new(new JevConnection("<api-key>")
{
    NetworkTimeout = TimeSpan.FromSeconds(60)
}, "<decision-model>");
```

## Dependency injection

```cs
builder.Services.AddJevDecisionFactory("<api-key>", "<decision-model>");
```

This registers `JevDecisionFactory` and `IDecisionFactory` as the same singleton.

## Notes

- Jev supports text decisions. Image requests and `SafetyIdentifier` are unsupported.
- Score questions require 2–10 enum levels.
- See [DecisionFactories](DecisionFactories) for shared requests, question attributes, result types, and examples.
