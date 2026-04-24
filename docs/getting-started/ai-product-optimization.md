---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/ai-product-optimization#content-area)

[Greenflash home page![Image 1: light logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=5b0635308575d5082ba3214adf289bfa)![Image 2: dark logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo_dark_mode.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=c2f8c735e19145c5f28c6d2e8e7fc15e)](https://docs.greenflash.ai/)

Search...

⌘K

##### Getting Started

*   [Quickstart](https://docs.greenflash.ai/intro/quickstart)
*   [AI Product Analysis](https://docs.greenflash.ai/intro/ai-product-analysis)
*   [AI Product Optimization](https://docs.greenflash.ai/intro/ai-product-optimization)
*   [Greenflash Agent](https://docs.greenflash.ai/intro/greenflash-agent)

##### Features

*   [Prompt Optimization & Management](https://docs.greenflash.ai/features/prompt-optimization)
*   [Model Optimization & Comparison](https://docs.greenflash.ai/features/model-optimization)
*   [Product Quality Index (PQI)](https://docs.greenflash.ai/features/product-quality-weights)

##### Data & Integrations

*   [Data Curation](https://docs.greenflash.ai/intro/data-curation)
*   [Events](https://docs.greenflash.ai/features/events)
*   [Sampling Growth+](https://docs.greenflash.ai/features/sampling)
*   [Slack App](https://docs.greenflash.ai/features/slack)
*   [Webhooks Growth+](https://docs.greenflash.ai/intro/webhooks)
*   [Workflow Integrations](https://docs.greenflash.ai/intro/workflow-integrations)

##### Analyses

*   [Custom Analyses](https://docs.greenflash.ai/features/custom-analyses)

##### Developers

*   [Public API](https://docs.greenflash.ai/features/public-api)
*   [Agent Skill New!](https://docs.greenflash.ai/features/agent-skill)

*   [Status](https://greenflash.instatus.com/)
*   [GitHub](https://github.com/greenflash-ai)
*   [Support](mailto:support@greenflash.ai)
*    

[Greenflash home page![Image 3: light logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=5b0635308575d5082ba3214adf289bfa)![Image 4: dark logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo_dark_mode.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=c2f8c735e19145c5f28c6d2e8e7fc15e)](https://docs.greenflash.ai/)

Search...

⌘K

*   [Status](https://greenflash.instatus.com/)
*   [GitHub](https://github.com/greenflash-ai)
*   [Support](mailto:support@greenflash.ai)

Search...

Navigation

Getting Started

AI Product Optimization

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Getting Started](https://docs.greenflash.ai/intro/quickstart)

# AI Product Optimization

AI-powered prompt engineering and system optimization based on real user interactions and business outcomes.

Greenflash transforms AI optimization from guesswork into science. By analyzing real conversations between your users and AI, we understand what actually works. Our optimization engine learns from user interactions and business outcomes to continuously improve your AI product.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#how-greenflash-optimizes-ai-products)

How Greenflash optimizes AI products

Greenflash can optimize multiple layers of your AI system, including:
*   **Prompt engineering**: Transform prompts based on actual conversation outcomes
*   **Model selection**: Test and deploy optimal foundation models for different use cases
*   **Agent workflows**: Improve tool selection, execution paths, and error recovery
*   **Real-time monitoring**: Detect and respond to quality issues as they happen

Every optimization is powered by analysis of real user conversations, not synthetic benchmarks.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#learning-from-production)

Learning from production

Unlike tools that test in isolation, Greenflash learns from production:
*   How your users actually phrase requests
*   What causes your specific AI to fail
*   Which improvements drive your success metrics
*   How conversations evolve in your product

This means every optimization is tailored to your unique context.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#prompt-optimization-&-management)

Prompt optimization & management

Greenflash provides comprehensive prompt engineering capabilities powered by real conversation data. We automatically version, track, and optimize your prompts based on actual user interactions and outcomes.
### [​](https://docs.greenflash.ai/intro/ai-product-optimization#key-capabilities)

Key capabilities

*   **Component-based architecture**: Build modular, reusable prompt components
*   **Smart versioning**: Automatic deduplication and version tracking
*   **Variable templates**: Use `{{variables}}` for dynamic content while maintaining consistent versioning
*   **Performance analytics**: Track quality metrics, sentiment, and usage by prompt version
*   **AI-powered suggestions**: Get specific improvements based on conversation patterns
*   **Team collaboration**: Name, organize, and share prompts across your organization

### [​](https://docs.greenflash.ai/intro/ai-product-optimization#how-it-works)

How it works

Include your prompts when logging conversations, and Greenflash automatically:
*   Detects and versions unique prompts
*   Links prompts to conversation outcomes
*   Analyzes performance patterns
*   Generates evidence-based improvements
*   Provides detailed analytics and management UI

Every optimization suggestion includes specific reasoning from your data, expected impact on metrics, and examples from actual conversations.

For a complete guide to prompt optimization and management, including API examples, best practices, and advanced features, see our **[Prompt Optimization & Management Guide](https://docs.greenflash.ai/intro/prompt-optimization)**.

## [​](https://docs.greenflash.ai/intro/ai-product-optimization#practical-implementation)

Practical implementation

Getting started is simple - just include your prompts when logging conversations:

```
// Simple string format (easiest to start)
await greenflash.messages.log({
  conversationId: "conv_123",
  productId: "your_product_id",
  systemPrompt: "You are a helpful assistant. Be professional and concise.",
  messages: [...]
});

// Or use components for advanced features (variables, dynamic content)
await greenflash.messages.log({
  conversationId: "conv_456",
  productId: "your_product_id",
  systemPrompt: {
    components: [{
      type: "system",
      content: "You are a helpful assistant for {{companyName}}..."
    }],
    variables: { companyName: "Acme Corp" }  // Variables are interpolated
  },
  messages: [...]
});
```

Greenflash automatically handles versioning, tracking, performance analysis, and optimization suggestions. Our AI analyzes prompts for clarity, effectiveness, efficiency, and safety - providing specific, actionable improvements based on your actual conversation data.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#model-optimization)

Model optimization

Greenflash provides comprehensive model tracking and analytics to help you understand which models perform best for your use cases:
*   **Performance tracking**: Monitor quality, satisfaction, and safety metrics for each model
*   **Side-by-side comparison**: Compare 2-5 models on key metrics including cost, quality, and safety
*   **AI-powered recommendations**: Get actionable suggestions based on detected issues and conversation patterns
*   **Health monitoring**: Automatic detection of problems like high hallucination rates or user frustration
*   **Per-message model tracking**: Support for multi-agent workflows where different steps use different models

Include the `model` parameter when logging conversations to enable model tracking:

```
await greenflash.messages.log({
  conversationId: "conv_123",
  productId: "your_product_id",
  model: "gpt-4-turbo",  // Track which model was used
  messages: [...]
});
```

For a complete guide to model optimization, comparison features, and recommendations, see our **[Model Optimization & Comparison Guide](https://docs.greenflash.ai/features/model-optimization)**.

## [​](https://docs.greenflash.ai/intro/ai-product-optimization#agent-and-workflow-optimization)

Agent and workflow optimization

For AI agents and complex workflows, Greenflash can optimize:
*   Tool selection and execution patterns
*   Multi-step workflow efficiency
*   Error recovery strategies
*   Context and memory management
*   Task completion paths

## [​](https://docs.greenflash.ai/intro/ai-product-optimization#real-time-monitoring-and-intervention)

Real-time monitoring and intervention

Greenflash can help monitor and improve conversations in real-time:
*   Detect quality issues as they develop
*   Identify conversation drift and confusion signals
*   Enable dynamic adjustments and corrections
*   Support intelligent escalation to human agents

## [​](https://docs.greenflash.ai/intro/ai-product-optimization#key-differentiators)

Key differentiators

*   **Real user data**: Learn from production conversations, not synthetic tests
*   **Continuous learning**: Every conversation contributes to optimization
*   **Tailored insights**: Suggestions based on your specific users and use cases
*   **Full-stack optimization**: Beyond prompts to models, agents, and workflows

## [​](https://docs.greenflash.ai/intro/ai-product-optimization#example-optimization-scenarios)

Example optimization scenarios

**E-commerce assistant**: Detecting that users frequently ask about shipping, the system might suggest adding proactive shipping information to reduce follow-up questions.**Technical support bot**: Noticing sentiment drops when explanations don’t match user expertise, suggestions could include adapting technical depth based on user language.**Content creation tool**: Identifying that generic outputs lead to revisions, optimizations might recommend gathering context about audience and goals upfront.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#getting-started)

Getting started

1.   **Log conversations** with system prompts included
2.   **Review suggestions** as patterns emerge in your data
3.   **Apply improvements** based on real user outcomes
4.   **Track impact** through quality metrics
5.   **Iterate continuously** as Greenflash learns from each conversation

Works with any LLM provider, deployment model, or team size. One SDK integration captures everything needed for optimization.
## [​](https://docs.greenflash.ai/intro/ai-product-optimization#next-up)

Next up

## Prompt Optimization & Management

Deep dive into prompt components, variables, API management, and optimization strategies

## Model Optimization & Comparison

Track model performance, compare models side-by-side, and get AI-powered recommendations

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/intro/ai-product-analysis)[Greenflash Agent An AI analyst built into Greenflash that can answer questions about your data, surface correlations, generate reports, and take actions in your account. Next](https://docs.greenflash.ai/intro/greenflash-agent)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [How Greenflash optimizes AI products](https://docs.greenflash.ai/intro/ai-product-optimization#how-greenflash-optimizes-ai-products)
*   [Learning from production](https://docs.greenflash.ai/intro/ai-product-optimization#learning-from-production)
*   [Prompt optimization & management](https://docs.greenflash.ai/intro/ai-product-optimization#prompt-optimization-%26-management)
*   [Key capabilities](https://docs.greenflash.ai/intro/ai-product-optimization#key-capabilities)
*   [How it works](https://docs.greenflash.ai/intro/ai-product-optimization#how-it-works)
*   [Practical implementation](https://docs.greenflash.ai/intro/ai-product-optimization#practical-implementation)
*   [Model optimization](https://docs.greenflash.ai/intro/ai-product-optimization#model-optimization)
*   [Agent and workflow optimization](https://docs.greenflash.ai/intro/ai-product-optimization#agent-and-workflow-optimization)
*   [Real-time monitoring and intervention](https://docs.greenflash.ai/intro/ai-product-optimization#real-time-monitoring-and-intervention)
*   [Key differentiators](https://docs.greenflash.ai/intro/ai-product-optimization#key-differentiators)
*   [Example optimization scenarios](https://docs.greenflash.ai/intro/ai-product-optimization#example-optimization-scenarios)
*   [Getting started](https://docs.greenflash.ai/intro/ai-product-optimization#getting-started)
*   [Next up](https://docs.greenflash.ai/intro/ai-product-optimization#next-up)