> [!NOTE]
> DecisionFactories are available for OpenAI, Jev, and Microsoft-Decision-1 through the Azure OpenAI package, starting with version 1.24.1.
>
> The samples below use an `OpenAIDecisionFactory`. All three factories implement `IDecisionFactory` and use the same requests, question attributes, and results from `AgentFrameworkToolkit.Decisions`.

DecisionFactories evaluate choices, probabilities, and ordered scores. Use a single-question method or define several questions on a result class.

## Providers and packages

| Provider | Factory | Package | Authentication |
|---|---|---|---|
| [OpenAI](OpenAI) | `OpenAIDecisionFactory` | `AgentFrameworkToolkit.OpenAI` | API key |
| [Jev](Jev) | `JevDecisionFactory` | `AgentFrameworkToolkit.Jev` | API key |
| [Azure OpenAI](AzureOpenAI) (Microsoft-Decision-1) | `AzureOpenAIDecisionFactory` | `AgentFrameworkToolkit.AzureOpenAI` | API key or RBAC |

Install the provider package you need. The shared contracts are included through the core package dependency.

## Create a DecisionFactory

You can use simplified connection information or a [Connection instance](Connections). The model or Azure deployment name must be supplied explicitly.

**Option 1. Create a new instance manually**

```cs
using AgentFrameworkToolkit.Decisions;
using AgentFrameworkToolkit.OpenAI;

IDecisionFactory decisionFactory = new OpenAIDecisionFactory(
    "<api-key>", OpenAIChatModels.Gpt6Luna);

// Or use a connection for advanced options
IDecisionFactory configuredFactory = new OpenAIDecisionFactory(
    new OpenAIConnection
    {
        ApiKey = "<api-key>",
        NetworkTimeout = TimeSpan.FromSeconds(60)
    },
    OpenAIChatModels.Gpt6Luna);
```

**Option 2. Use Dependency Injection**

```cs
builder.Services.AddOpenAIDecisionFactory("<api-key>", OpenAIChatModels.Gpt6Luna);

// Or use a connection
builder.Services.AddOpenAIDecisionFactory(new OpenAIConnection
{
    ApiKey = "<api-key>",
    NetworkTimeout = TimeSpan.FromSeconds(60)
}, OpenAIChatModels.Gpt6Luna);
```

Each registration supplies the concrete factory and `IDecisionFactory` as the same singleton. Inject `IDecisionFactory` into your application. If you register several decision providers, resolve their concrete factories; the last registration supplies `IDecisionFactory`.

### Jev

```cs
using AgentFrameworkToolkit.Jev;

IDecisionFactory decisionFactory = new JevDecisionFactory("<api-key>", "<decision-model>");
builder.Services.AddJevDecisionFactory("<api-key>", "<decision-model>");
```

Use `JevConnection` to configure the endpoint, network timeout, or a caller-owned HTTP client.

### Azure OpenAI / Microsoft-Decision-1

```cs
using AgentFrameworkToolkit.AzureOpenAI;
using Azure.Identity;

IDecisionFactory withApiKey = new AzureOpenAIDecisionFactory(
    "https://<resource>.services.ai.azure.com", "<api-key>", "<deployment-name>");

IDecisionFactory withRbac = new AzureOpenAIDecisionFactory(
    "https://<resource>.services.ai.azure.com", new AzureCliCredential(), "<deployment-name>");

builder.Services.AddAzureOpenAIDecisionFactory(
    "https://<resource>.services.ai.azure.com", "<api-key>", "<deployment-name>");
```

This factory calls Microsoft's dedicated decision API for Microsoft-Decision-1. Supply your Foundry resource endpoint and deployed model's name. It reuses `AzureOpenAIConnection` for endpoint correction, authentication, timeout, and transport configuration.

## Single-question decisions

These methods work through any `IDecisionFactory`.

```cs
string input = "The production website is unavailable to every customer.";

Department department = await decisionFactory.ChooseAsync<Department>(new ChoiceRequest
{
    Input = input,
    Question = "Which department should handle this?"
});

bool urgent = await decisionFactory.IsTrueAsync(new ProbabilityRequest
{
    Input = input,
    Question = "Does this need urgent attention?",
    Threshold = 0.7
});

Probability probability = await decisionFactory.ProbabilityAsync(new ProbabilityRequest
{
    Input = input,
    Question = "Does this need urgent attention?",
    Threshold = 0.7
});

Score<Severity> severity = await decisionFactory.ScoreAsync<Severity>(new ScoreRequest
{
    Input = input,
    Question = "How severe is the impact?"
});
```

| Method | Result |
|---|---|
| `ChooseAsync<TEnum>` | The selected enum value |
| `IsTrueAsync` | Whether the probability meets the inclusive threshold |
| `ProbabilityAsync` | `Probability` with `Value`, `Threshold`, and `IsTrue` |
| `ScoreAsync<TEnum>` | `Score<TEnum>` with the weighted level index, confidence, probabilities, and level descriptions |
| `CreateDecisionAsync<T>` | Multiple typed answers and token usage |

`Threshold` defaults to 0.5. Read `Probability.Value` for the raw probability or `Probability.IsTrue` for the threshold comparison. All operations accept a cancellation token.

## Multiple questions and detailed results

Define a result class with question attributes and public setters. Use `Choice<TEnum>` to retain confidence and the full choice distribution.

```cs
DecisionResponse<SupportDecision> response =
    await decisionFactory.CreateDecisionAsync<SupportDecision>(new DecisionRequest
    {
        Input = "The production website is unavailable to every customer."
    });

Console.WriteLine(response.Result.Department!.Value);
Console.WriteLine(response.Result.Department.Confidence);
Console.WriteLine(response.Result.Severity!.Value);
Console.WriteLine(response.TotalTokenCount);
```

```cs
using System.ComponentModel;

public class SupportDecision
{
    [ProbabilityQuestion("Does this need urgent attention?", threshold: 0.7)]
    public bool Urgent { get; set; }

    [ChoiceQuestion<Department>("Which department should handle this?")]
    public Choice<Department>? Department { get; set; }

    [ScoreQuestion<Severity>("How severe is the impact?")]
    public Score<Severity>? Severity { get; set; }
}

public enum Department
{
    [Description("Invoices, payments, and subscriptions")]
    Billing,
    [Description("Outages, errors, and product troubleshooting")]
    Technical
}

public enum Severity
{
    [Description("Appearance only; functionality is unaffected")]
    Cosmetic,
    [Description("Usable with limitations")]
    Degraded,
    [Description("Unusable")]
    Blocking
}
```

Predicate properties support `bool`, `double`, `decimal`, their nullable forms, or `Probability`. Numeric probabilities return the raw value. Choice properties support an enum, its nullable form, or `Choice<TEnum>`. Score properties support `double`, `decimal`, their nullable forms, or `Score<TEnum>`.

Enum numeric order defines zero-based score levels; the score is a weighted level index, not the enum's underlying numeric value. Enums need at least two distinct values without aliases. `DescriptionAttribute` supplies option descriptions.

`DecisionResponse<T>` includes `Result`, `Model`, `InputTokenCount`, `OutputTokenCount`, and `TotalTokenCount`.

## Images and provider limits

| Capability | OpenAI | Jev | Azure OpenAI / Microsoft-Decision-1 |
|---|---|---|---|
| Text decisions | Yes | Yes | Yes |
| Inline images | Yes | Unsupported | Unsupported |
| `SafetyIdentifier` | Supported | Unsupported | Unsupported |
| Score levels | At least two | 2–10 | At least two; toolkit imposes no additional maximum |

Use `DecisionImageRequest`, `ChoiceImageRequest`, `ProbabilityImageRequest`, or `ScoreImageRequest` for OpenAI image evidence. These requests accept `Images`, optional text `Input`, and `ImageDetail`. Jev and Microsoft-Decision-1 throw `NotSupportedException` for image requests or a supplied `SafetyIdentifier`.

## Errors and HTTP details

Refusals throw `DecisionRefusalException`, whose `QuestionName` identifies the refused question. Missing or invalid answers throw; a partial typed result is never returned.

Set `RawHttpCallDetails` on a request to inspect its URL and request/response bodies:

```cs
Probability probability = await decisionFactory.ProbabilityAsync(new ProbabilityRequest
{
    Input = "The production website is unavailable.",
    Question = "Is this an outage?",
    RawHttpCallDetails = details =>
    {
        Console.WriteLine(details.RequestUrl);
        Console.WriteLine(details.RequestData);
        Console.WriteLine(details.ResponseData);
    }
});
```

Connection settings are retained when the factory is constructed; later changes do not reconfigure it.

## Migration in 1.24.1

Replace `AgentFrameworkToolkit.OpenAI.Decisions` with `AgentFrameworkToolkit.Decisions`, and rename `OpenAIDecisionResponse<T>` to `DecisionResponse<T>`. Shared request and attributed result classes can then be used with all three providers.
