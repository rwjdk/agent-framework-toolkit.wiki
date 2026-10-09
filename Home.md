Agent Framework Toolkit is an opinionated C# wrapper on top of the [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) that makes advanced scenarios easier without losing compatibility. 

It adds provider-specific factories and options so you can set models, instructions, reasoning effort, tool-calling middleware, structured output (`RunAsync<T>`), and embeddings with fewer lines of code than the "breaking glass" path.

It also includes `AIToolsFactory` helpers for turning classes into tools and for consuming Model Context Protocol (MCP) servers. Specialized agents inherit from `AIAgent`, and packages track Microsoft Agent Framework releases, so you can still use the full AF surface area when you need it.

## Features
- [Connections](Connections)
- [AgentFactories](AgentFactories)
- [EmbeddingFactories](EmbeddingFactories)
- [DecisionFactories](DecisionFactories)
- [AIToolsFactory](AIToolsFactory)
- [Common Tools](CommonTools)
- [Model Context Protocol](ModelContextProtocol)
- [AgentSkillsDotNet](AgentSkillsDotNet)
- [Batch Runners](BatchRunners)

## Providers
- [Amazon Bedrock](AmazonBedrock)
- [Anthropic](Anthropic)
- [Azure OpenAI](AzureOpenAI)
- [Cerebras](Cerebras)
- [Cohere](Cohere)
- [Google](Google)
- [Groq](Groq)
- [Jev](Jev)
- [Microsoft Foundry](MicrosoftFoundry)
- [Mistral](Mistral)
- [OpenAI](OpenAI)
- [OpenRouter](OpenRouter)
- [XAI (Grok)](XAI)
