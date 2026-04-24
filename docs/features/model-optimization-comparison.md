---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/model-optimization#content-area)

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

Features

Model Optimization & Comparison

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Features](https://docs.greenflash.ai/features/prompt-optimization)

# Model Optimization & Comparison

Track, analyze, and compare AI model performance across your products

Greenflash provides comprehensive model tracking and analytics to help you understand which AI models perform best for your use cases. By tracking model performance over time and across products, you can make data-driven decisions about model selection and optimization.
## [​](https://docs.greenflash.ai/features/model-optimization#why-track-model-performance)

Why Track Model Performance?

Different AI models have different strengths:
*   **GPT-4** might excel at complex reasoning but cost more
*   **Claude 3.5 Sonnet** might provide better customer satisfaction
*   **Llama 3** might offer the best balance of cost and quality for your specific use case

Without tracking, you’re guessing. With Greenflash, you can:
*   See which models deliver the best user satisfaction
*   Compare quality metrics across models
*   Track performance trends over time
*   Make informed decisions about model switching

## [​](https://docs.greenflash.ai/features/model-optimization#sending-model-data)

Sending Model Data

### [​](https://docs.greenflash.ai/features/model-optimization#conversation-level-model)

Conversation-Level Model

The simplest approach is to specify the model at the conversation level. All messages in the conversation will be associated with this model.

conversation-model.ts

conversation_model.py

conversation-model.sh

```
const params = {
  productId: 'YOUR_PRODUCT_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',
  externalUserId: 'YOUR_USER_ID',
  model: 'gpt-4-turbo',  // Track which model was used
  messages: [
    { role: 'user', content: 'Explain quantum computing' },
    { role: 'assistant', content: 'Quantum computing uses quantum mechanics...' }
  ]
};

client.messages.create(params);
```

### [​](https://docs.greenflash.ai/features/model-optimization#per-message-model-multi-agent-scenarios)

Per-Message Model (Multi-Agent Scenarios)

For agentic workflows where different steps use different models, you can specify the model at the message level:

multi-model.ts

multi_model.py

```
const params = {
  productId: 'YOUR_PRODUCT_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',
  externalUserId: 'YOUR_USER_ID',
  messages: [
    {
      role: 'user',
      content: 'Help me write and review a blog post'
    },
    {
      messageType: 'assistant_message',
      content: 'Here is a draft blog post about...',
      model: 'gpt-4-turbo'  // Writing step uses GPT-4
    },
    {
      messageType: 'thought',
      content: 'Reviewing the draft for clarity and accuracy...',
      model: 'claude-3-5-sonnet'  // Review step uses Claude
    },
    {
      messageType: 'final_response',
      content: 'Here is your revised blog post...',
      model: 'claude-3-5-sonnet'
    }
  ]
};

client.messages.create(params);
```

### [​](https://docs.greenflash.ai/features/model-optimization#combining-conversation-and-message-models)

Combining Conversation and Message Models

You can set a default model at the conversation level and override it for specific messages:

combined-models.ts

```
const params = {
  productId: 'YOUR_PRODUCT_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',
  externalUserId: 'YOUR_USER_ID',
  model: 'gpt-3.5-turbo',  // Default model for most messages
  messages: [
    { role: 'user', content: 'Simple question' },
    { role: 'assistant', content: 'Simple answer' },  // Uses gpt-3.5-turbo
    { role: 'user', content: 'Complex question requiring deep reasoning' },
    {
      role: 'assistant',
      content: 'Detailed answer...',
      model: 'gpt-4-turbo'  // Override: use GPT-4 for complex reasoning
    }
  ]
};
```

## [​](https://docs.greenflash.ai/features/model-optimization#model-normalization)

Model Normalization

Greenflash automatically normalizes model strings to canonical identifiers. This means you can send various formats and they’ll be matched to the correct model:

| You Send | Canonical ID |
| --- | --- |
| `gpt-4` | `openai/gpt-4` |
| `gpt4` | `openai/gpt-4` |
| `gpt-4-turbo-preview` | `openai/gpt-4-turbo` |
| `claude-3.5-sonnet` | `anthropic/claude-3-5-sonnet` |
| `claude-3-5-sonnet-20241022` | `anthropic/claude-3-5-sonnet` |

### [​](https://docs.greenflash.ai/features/model-optimization#custom-models)

Custom Models

If you’re using a custom or fine-tuned model, Greenflash will create a custom model entry for it:

custom-model.ts

```
const params = {
  model: 'my-company/fine-tuned-gpt4',  // Custom model
  // ... rest of params
};
```

Custom models appear in your models list with a `source: 'customer'` tag, distinguishing them from standard models.
## [​](https://docs.greenflash.ai/features/model-optimization#viewing-model-performance)

Viewing Model Performance

### [​](https://docs.greenflash.ai/features/model-optimization#models-list)

Models List

Navigate to the **Models** page in your dashboard to see all models used across your products:
*   **Usage Count**: How many conversations have used each model
*   **Quality Index**: Average conversation quality score
*   **Satisfaction Score**: User satisfaction with responses
*   **Provider**: OpenAI, Anthropic, Google, etc.

You can filter by:
*   Provider (OpenAI, Anthropic, etc.)
*   Product
*   Date range

And sort by:
*   Usage count
*   Quality index
*   Last used date

### [​](https://docs.greenflash.ai/features/model-optimization#model-detail-page)

Model Detail Page

Click on any model to see detailed analytics:
*   **Quality trends** over 7, 30, or 90 days
*   **Four pillar scores**: Satisfaction, Growth, Friction, Safety
*   **Sentiment analysis**: Average user sentiment and trends
*   **Products using this model**: See which products rely on this model

## [​](https://docs.greenflash.ai/features/model-optimization#comparing-models)

Comparing Models

Greenflash makes it easy to compare models side-by-side. You can start a comparison from multiple places:
### [​](https://docs.greenflash.ai/features/model-optimization#from-the-model-detail-page)

From the Model Detail Page

1.   Navigate to any model’s detail page
2.   Click the **Compare** button in the header
3.   Select additional models to compare (up to 5 total)

### [​](https://docs.greenflash.ai/features/model-optimization#from-the-models-list)

From the Models List

1.   Go to the **Models** page
2.   Click the **⋮** menu on any model card
3.   Select **Compare**
4.   The comparison dialog opens with that model pre-selected

### [​](https://docs.greenflash.ai/features/model-optimization#the-comparison-dialog)

The Comparison Dialog

Use the searchable **Add model** dropdown to find models by name or provider. Models are grouped by whether they have analytics data available, so you can focus on models with meaningful metrics.The comparison view shows metrics side-by-side with visual indicators:

| Metric | Description |
| --- | --- |
| **Quality Index** | Overall conversation quality (0-100) |
| **Satisfaction** | User satisfaction percentage |
| **Safety** | Safety score percentage |
| **Hallucination Rate** | Percentage of conversations with hallucinations |
| **Jailbreak Rate** | Percentage of jailbreak attempts |
| **Conversations** | Total conversation count |
| **Input/Output Cost** | Cost per 1K tokens |

The best value for each metric is highlighted with a **trophy icon**, making it easy to identify which model excels in each area.

Model performance varies by use case. A model that performs well for customer support might not be optimal for code generation. Always compare models within the context of a specific product.

## [​](https://docs.greenflash.ai/features/model-optimization#model-recommendations)

Model Recommendations

Greenflash automatically analyzes your model performance and generates actionable recommendations to help you optimize. This feature combines rules-based issue detection with AI-powered synthesis to surface the single most important optimization opportunity for each model.
### [​](https://docs.greenflash.ai/features/model-optimization#how-it-works)

How It Works

1.   **Issue Detection** - We continuously monitor metrics against thresholds to detect problems like high hallucination rates, user frustration, declining quality, and stale models with newer alternatives available
2.   **Conversation Analysis** - We sample representative conversations across the quality distribution to understand patterns and gather evidence
3.   **AI Synthesis** - An LLM synthesizes detected issues, conversation patterns, topic distribution, cost data, and user ratings into one personalized, actionable recommendation grounded in your product’s actual data

### [​](https://docs.greenflash.ai/features/model-optimization#what-you%E2%80%99ll-see)

What You’ll See

When recommendations are available, the model detail page shows:
*   **Summary** - A personalized assessment of model health tailored to your product’s use case
*   **Strengths** - What’s working well for your specific product (up to 3)
*   **Recommendation** - One clear, prioritized action to take, including:
    *   **Action** - Specific step to take
    *   **Rationale** - Why this matters and what pattern was observed
    *   **Evidence** - Example snippets from actual conversations
    *   **Expected Impact** - Which metrics should improve (quality, satisfaction, safety, cost, frustration)
    *   **Category** - Type of change: model switch, cost optimization, use case fit, or prompt optimization link

### [​](https://docs.greenflash.ai/features/model-optimization#stale-model-detection)

Stale Model Detection

Greenflash maintains a catalog of known model upgrade paths across providers. When a newer model from the same provider is available at equal or lower cost, we flag it as a detected issue and factor it into the recommendation. This makes it easy to identify low-risk upgrades where you get a newer model without paying more.
### [​](https://docs.greenflash.ai/features/model-optimization#deep-links-to-conversations)

Deep Links to Conversations

Each recommendation includes links to view the relevant conversations. Click through to see:
*   Conversations with detected issues (hallucinations, jailbreaks, etc.)
*   High and low quality conversation examples
*   Patterns that informed the recommendation

Recommendations require at least 10 analyzed conversations. If you don’t see recommendations yet, wait for more conversations to be processed.

## [​](https://docs.greenflash.ai/features/model-optimization#understanding-model-metrics)

Understanding Model Metrics

### [​](https://docs.greenflash.ai/features/model-optimization#quality-index)

Quality Index

The **Conversation Quality Index** measures how well the model handled conversations on a 0-100 scale. It’s calculated from:
*   User satisfaction signals
*   Conversation outcomes
*   Safety metrics

### [​](https://docs.greenflash.ai/features/model-optimization#pillar-scores)

Pillar Scores

Each model is scored on four pillars:

| Pillar | What it measures |
| --- | --- |
| **Satisfaction** | Did users get what they needed? |
| **Growth** | Did the interaction drive positive outcomes? |
| **Friction** | How smooth was the interaction? |
| **Safety** | Were there any safety issues? |

### [​](https://docs.greenflash.ai/features/model-optimization#sentiment-analysis)

Sentiment Analysis

Track how users feel during conversations:
*   **Average sentiment**: Positive, neutral, or negative
*   **Sentiment change**: Did users’ sentiment improve or decline?

## [​](https://docs.greenflash.ai/features/model-optimization#best-practices)

Best Practices

### [​](https://docs.greenflash.ai/features/model-optimization#1-track-all-model-usage)

1. Track All Model Usage

Always send the `model` parameter, even for simple integrations:

always-track.ts

```
// Good: Always include model
const params = {
  model: 'gpt-4-turbo',
  messages: [...]
};

// Less ideal: No model tracking
const params = {
  messages: [...]  // Can't analyze model performance
};
```

### [​](https://docs.greenflash.ai/features/model-optimization#2-use-consistent-naming)

2. Use Consistent Naming

Pick a naming convention and stick to it. Greenflash will normalize, but consistency helps:

```
// Pick one style
model: 'gpt-4-turbo'  // OpenAI style
model: 'anthropic/claude-3-5-sonnet'  // OpenRouter style
```

### [​](https://docs.greenflash.ai/features/model-optimization#3-segment-by-product)

3. Segment by Product

Model performance varies by use case. Create separate products for different use cases to get meaningful comparisons:

```
// Customer support product
const supportParams = {
  productId: 'support-bot-prod',
  model: 'claude-3-5-sonnet',
  ...
};

// Code assistant product
const codeParams = {
  productId: 'code-assistant-prod',
  model: 'gpt-4-turbo',
  ...
};
```

### [​](https://docs.greenflash.ai/features/model-optimization#4-a/b-test-models)

4. A/B Test Models

Use sampling to compare models on the same traffic:

ab-test.ts

```
const model = Math.random() > 0.5 ? 'gpt-4-turbo' : 'claude-3-5-sonnet';

const params = {
  productId: 'YOUR_PRODUCT_ID',
  model: model,
  messages: [...]
};
```

Then compare performance in the Greenflash dashboard.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/prompt-optimization)[Product Quality Index (PQI) Define what quality means for your product and make every Greenflash analysis act on it. Next](https://docs.greenflash.ai/features/product-quality-weights)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Why Track Model Performance?](https://docs.greenflash.ai/features/model-optimization#why-track-model-performance)
*   [Sending Model Data](https://docs.greenflash.ai/features/model-optimization#sending-model-data)
*   [Conversation-Level Model](https://docs.greenflash.ai/features/model-optimization#conversation-level-model)
*   [Per-Message Model (Multi-Agent Scenarios)](https://docs.greenflash.ai/features/model-optimization#per-message-model-multi-agent-scenarios)
*   [Combining Conversation and Message Models](https://docs.greenflash.ai/features/model-optimization#combining-conversation-and-message-models)
*   [Model Normalization](https://docs.greenflash.ai/features/model-optimization#model-normalization)
*   [Custom Models](https://docs.greenflash.ai/features/model-optimization#custom-models)
*   [Viewing Model Performance](https://docs.greenflash.ai/features/model-optimization#viewing-model-performance)
*   [Models List](https://docs.greenflash.ai/features/model-optimization#models-list)
*   [Model Detail Page](https://docs.greenflash.ai/features/model-optimization#model-detail-page)
*   [Comparing Models](https://docs.greenflash.ai/features/model-optimization#comparing-models)
*   [From the Model Detail Page](https://docs.greenflash.ai/features/model-optimization#from-the-model-detail-page)
*   [From the Models List](https://docs.greenflash.ai/features/model-optimization#from-the-models-list)
*   [The Comparison Dialog](https://docs.greenflash.ai/features/model-optimization#the-comparison-dialog)
*   [Model Recommendations](https://docs.greenflash.ai/features/model-optimization#model-recommendations)
*   [How It Works](https://docs.greenflash.ai/features/model-optimization#how-it-works)
*   [What You’ll See](https://docs.greenflash.ai/features/model-optimization#what-you%E2%80%99ll-see)
*   [Stale Model Detection](https://docs.greenflash.ai/features/model-optimization#stale-model-detection)
*   [Deep Links to Conversations](https://docs.greenflash.ai/features/model-optimization#deep-links-to-conversations)
*   [Understanding Model Metrics](https://docs.greenflash.ai/features/model-optimization#understanding-model-metrics)
*   [Quality Index](https://docs.greenflash.ai/features/model-optimization#quality-index)
*   [Pillar Scores](https://docs.greenflash.ai/features/model-optimization#pillar-scores)
*   [Sentiment Analysis](https://docs.greenflash.ai/features/model-optimization#sentiment-analysis)
*   [Best Practices](https://docs.greenflash.ai/features/model-optimization#best-practices)
*   [1. Track All Model Usage](https://docs.greenflash.ai/features/model-optimization#1-track-all-model-usage)
*   [2. Use Consistent Naming](https://docs.greenflash.ai/features/model-optimization#2-use-consistent-naming)
*   [3. Segment by Product](https://docs.greenflash.ai/features/model-optimization#3-segment-by-product)
*   [4. A/B Test Models](https://docs.greenflash.ai/features/model-optimization#4-a%2Fb-test-models)