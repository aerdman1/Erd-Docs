---
title: AI Product Optimization
hidden: false
deprecated: false
---

Greenflash transforms AI optimization from guesswork into science. By analyzing real conversations between your users and AI, we understand what actually works. Our optimization engine learns from user interactions and business outcomes to continuously improve your AI product.
## How Greenflash optimizes AI products

Greenflash can optimize multiple layers of your AI system, including:
*   **Prompt engineering**: Transform prompts based on actual conversation outcomes
*   **Model selection**: Test and deploy optimal foundation models for different use cases
*   **Agent workflows**: Improve tool selection, execution paths, and error recovery
*   **Real-time monitoring**: Detect and respond to quality issues as they happen

Every optimization is powered by analysis of real user conversations, not synthetic benchmarks.
## Learning from production

Unlike tools that test in isolation, Greenflash learns from production:
*   How your users actually phrase requests
*   What causes your specific AI to fail
*   Which improvements drive your success metrics
*   How conversations evolve in your product

This means every optimization is tailored to your unique context.
## Prompt optimization & management

Greenflash provides comprehensive prompt engineering capabilities powered by real conversation data. We automatically version, track, and optimize your prompts based on actual user interactions and outcomes.
### Key capabilities

*   **Component-based architecture**: Build modular, reusable prompt components
*   **Smart versioning**: Automatic deduplication and version tracking
*   **Variable templates**: Use `{{variables}}` for dynamic content while maintaining consistent versioning
*   **Performance analytics**: Track quality metrics, sentiment, and usage by prompt version
*   **AI-powered suggestions**: Get specific improvements based on conversation patterns
*   **Team collaboration**: Name, organize, and share prompts across your organization

### How it works

Include your prompts when logging conversations, and Greenflash automatically:
*   Detects and versions unique prompts
*   Links prompts to conversation outcomes
*   Analyzes performance patterns
*   Generates evidence-based improvements
*   Provides detailed analytics and management UI

Every optimization suggestion includes specific reasoning from your data, expected impact on metrics, and examples from actual conversations.

For a complete guide to prompt optimization and management, including API examples, best practices, and advanced features, see our **[Prompt Optimization & Management Guide](https://docs.greenflash.ai/intro/prompt-optimization)**.

## Practical implementation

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
## Model optimization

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

## Agent and workflow optimization

For AI agents and complex workflows, Greenflash can optimize:
*   Tool selection and execution patterns
*   Multi-step workflow efficiency
*   Error recovery strategies
*   Context and memory management
*   Task completion paths

## Real-time monitoring and intervention

Greenflash can help monitor and improve conversations in real-time:
*   Detect quality issues as they develop
*   Identify conversation drift and confusion signals
*   Enable dynamic adjustments and corrections
*   Support intelligent escalation to human agents

## Key differentiators

*   **Real user data**: Learn from production conversations, not synthetic tests
*   **Continuous learning**: Every conversation contributes to optimization
*   **Tailored insights**: Suggestions based on your specific users and use cases
*   **Full-stack optimization**: Beyond prompts to models, agents, and workflows

## Example optimization scenarios

**E-commerce assistant**: Detecting that users frequently ask about shipping, the system might suggest adding proactive shipping information to reduce follow-up questions.**Technical support bot**: Noticing sentiment drops when explanations don’t match user expertise, suggestions could include adapting technical depth based on user language.**Content creation tool**: Identifying that generic outputs lead to revisions, optimizations might recommend gathering context about audience and goals upfront.
## Getting started

1.   **Log conversations** with system prompts included
2.   **Review suggestions** as patterns emerge in your data
3.   **Apply improvements** based on real user outcomes
4.   **Track impact** through quality metrics
5.   **Iterate continuously** as Greenflash learns from each conversation

Works with any LLM provider, deployment model, or team size. One SDK integration captures everything needed for optimization.
## Next up

## [Prompt Optimization & Management Deep dive into prompt components, variables, API management, and optimization strategies](https://docs.greenflash.ai/features/prompt-optimization)

## [Model Optimization & Comparison Track model performance, compare models side-by-side, and get AI-powered recommendations](https://docs.greenflash.ai/features/model-optimization)