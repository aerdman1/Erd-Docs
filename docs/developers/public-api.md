---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/public-api#content-area)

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

Developers

Public API

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Developers](https://docs.greenflash.ai/features/public-api)

# Public API

Programmatic access to your conversation data, analytics, and AI-powered insights.

_Everything Greenflash knows about your AI product is available through the API. Embed analytics in your own product, build custom dashboards, automate workflows, or power AI-assisted experiences through the chat endpoint._

* * *

## [​](https://docs.greenflash.ai/features/public-api#authentication)

Authentication

Every request requires your API key in the `Authorization` header:

```
Authorization: Bearer YOUR_API_KEY
```

Generate keys at [Settings → Developers → API Keys](https://www.greenflash.ai/app/settings/developers?section=api-keys).

* * *

## [​](https://docs.greenflash.ai/features/public-api#what%E2%80%99s-available)

What’s Available

### [​](https://docs.greenflash.ai/features/public-api#data-endpoints-all-plans)

Data Endpoints (All Plans)

Core data — your conversations, users, organizations, and configuration. Available on every plan, including Free.

Messages & Interactions

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/v1/messages` | Log conversation messages |
| `GET` | `/v1/interactions` | List conversations |
| `GET` | `/v1/interactions/{id}` | Get conversation detail |

Users

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/users` | List users |
| `POST` | `/v1/users` | Create or upsert a user |
| `PUT` | `/v1/users/{userId}` | Update a user |
| `GET` | `/v1/users/{userId}/segments` | Get user segment memberships |

Organizations

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/organizations` | List organizations |
| `POST` | `/v1/organizations` | Create an organization |
| `PUT` | `/v1/organizations/{id}` | Update an organization |

Products

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/products` | List products |
| `GET` | `/v1/products/{productId}` | Get product detail |

Prompts

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/prompts` | List prompts |
| `POST` | `/v1/prompts` | Create a prompt |
| `GET` | `/v1/prompts/{id}` | Get prompt detail |
| `PUT` | `/v1/prompts/{id}` | Update a prompt |
| `DELETE` | `/v1/prompts/{id}` | Delete a prompt |

Models, Segments & More

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/v1/models` | List models |
| `GET` | `/v1/models/{modelId}` | Get model detail |
| `GET` | `/v1/segments` | List segments |
| `POST` | `/v1/segments` | Create a custom segment |
| `GET` | `/v1/segments/{segmentId}` | Get segment detail |
| `GET` | `/v1/inbox` | List inbox items |
| `GET` | `/v1/inbox/{conversationId}` | Get inbox item detail |
| `POST` | `/v1/ratings` | Log a user rating |
| `POST` | `/v1/events` | Create a business event |

### [​](https://docs.greenflash.ai/features/public-api#analytics-endpoints-growth+)

Analytics Endpoints (Growth+)

Computed insights, AI-generated summaries, and aggregated metrics. These require a Growth or Enterprise plan.

| Method | Endpoint | What you get |
| --- | --- | --- |
| `GET` | `/v1/products/{productId}/analytics` | Product-level quality, topics, keywords, sentiment |
| `GET` | `/v1/interactions/{id}/analytics` | Per-conversation analysis scores |
| `GET` | `/v1/users/{userId}/analytics` | User behavior patterns and quality metrics |
| `GET` | `/v1/organizations/{id}/analytics` | Organization-level aggregates |
| `GET` | `/v1/segments/{segmentId}/analytics` | Segment health and comparison data |
| `GET` | `/v1/models/{modelId}/analytics` | Model performance and quality scores |
| `GET` | `/v1/prompts/{id}/analytics` | Prompt effectiveness and optimization data |

### [​](https://docs.greenflash.ai/features/public-api#chat-endpoint-growth+)

Chat Endpoint (Growth+)

| Method | Endpoint | What you get |
| --- | --- | --- |
| `POST` | `/v1/chat` | AI-powered conversational analytics with SSE streaming |

* * *

## [​](https://docs.greenflash.ai/features/public-api#analysis-modes)

Analysis Modes

Analytics endpoints support two modes. Pick the one that matches your use case.

## Simple Mode

**Fast. No rate limits.** Returns numeric aggregates only — averages, counts, distributions. Ideal for dashboards, polling, and high-frequency requests.

```
?mode=simple
```

## Insights Mode

**Deep. Rate limited.** Full AI analysis including topic extraction, keyword analysis, and generated summaries. Default when no mode is specified.

```
?mode=insights
```

* * *

## [​](https://docs.greenflash.ai/features/public-api#chat-endpoint)

Chat Endpoint

The chat endpoint is the same Greenflash AI assistant available in-app and via Slack — now accessible through the API. It streams responses using Server-Sent Events (SSE).

```
curl -sS -N \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{"question": "What are the top issues my users are facing?"}' \
  "https://www.greenflash.ai/api/v1/chat"
```

**SSE event types:**

| Event | Description |
| --- | --- |
| `tool_call` | The agent is calling an internal tool (e.g., `getProductAnalytics`) |
| `tool_result` | Tool call completed |
| `text_delta` | Partial response text — concatenate these into the final answer |
| `done` | Stream complete. Contains `conversationId` for follow-up turns |
| `error` | Something went wrong. Contains `error` and `code` |

**Multi-turn conversations:** Capture the `conversationId` from the `done` event and pass it back in subsequent requests along with a `messages` array to maintain context.

```
curl -sS -N \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{
    "question": "Which users are most affected?",
    "conversationId": "conv_abc123",
    "messages": [
      {"role": "user", "content": "What are the top issues my users are facing?"},
      {"role": "assistant", "content": "Based on your recent conversations..."}
    ]
  }' \
  "https://www.greenflash.ai/api/v1/chat"
```

* * *

## [​](https://docs.greenflash.ai/features/public-api#example-end-to-end-setup)

Example: End-to-End Setup

Here’s the full loop — create a user, log a conversation, then retrieve analytics.
### [​](https://docs.greenflash.ai/features/public-api#1-identify-a-user)

1. Identify a user

```
curl -sS -X POST https://www.greenflash.ai/api/v1/users \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "externalUserId": "user-456",
    "externalOrganizationId": "acme-corp-123",
    "name": "Jane Doe",
    "email": "jane@acme.com",
    "properties": {
      "plan": "enterprise",
      "role": "admin"
    }
  }'
```

### [​](https://docs.greenflash.ai/features/public-api#2-log-a-conversation)

2. Log a conversation

```
curl -sS -X POST https://www.greenflash.ai/api/v1/messages \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "productId": "YOUR_PRODUCT_ID",
    "externalConversationId": "conv-789",
    "externalUserId": "user-456",
    "model": "gpt-4o",
    "systemPrompt": "You are a helpful customer support assistant.",
    "messages": [
      {
        "role": "user",
        "content": "How do I reset my password?",
        "externalMessageId": "msg-001"
      },
      {
        "role": "assistant",
        "content": "Go to Settings → Security → Reset Password. You will receive a confirmation email within 60 seconds.",
        "externalMessageId": "msg-002"
      }
    ]
  }'
```

### [​](https://docs.greenflash.ai/features/public-api#3-retrieve-analytics)

3. Retrieve analytics

```
curl -sS https://www.greenflash.ai/api/v1/products/YOUR_PRODUCT_ID/analytics?mode=insights \
  -H "Authorization: Bearer YOUR_API_KEY"
```

```
{
  "totalConversations": 487,
  "averageUserSentiment": { "label": "positive", "score": 0.68 },
  "averageConversationRating": 4.3,
  "averageConversationQualityIndex": 0.82,
  "topics": [
    { "name": "Billing Questions", "count": 142 },
    { "name": "Technical Support", "count": 98 },
    { "name": "Feature Requests", "count": 87 }
  ],
  "keywords": [
    { "name": "billing", "count": 234 },
    { "name": "invoice", "count": 156 }
  ]
}
```

### [​](https://docs.greenflash.ai/features/public-api#4-ask-the-ai-agent)

4. Ask the AI agent

```
curl -sS -N \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{"question": "Why are billing conversations rated so poorly?"}' \
  "https://www.greenflash.ai/api/v1/chat"
```

The chat agent investigates your data, surfaces root causes with evidence, and recommends specific fixes.

* * *

## [​](https://docs.greenflash.ai/features/public-api#pagination)

Pagination

All list endpoints use **Link header pagination** (RFC 8288).

```
curl -sS https://www.greenflash.ai/api/v1/interactions?page=1&limit=50 \
  -H "Authorization: Bearer YOUR_API_KEY"
```

*   Response body: a flat JSON array of items
*   Pagination info: returned in the `Link` HTTP header
*   No `rel="next"` link means you’re on the last page

```
Link: [https://www.greenflash.ai/api/v1/interactions?page=2&limit=50](https://www.greenflash.ai/api/v1/interactions?page=2&limit=50); rel="next"
```

* * *

## [​](https://docs.greenflash.ai/features/public-api#rate-limits)

Rate Limits

**Insights mode analytics** are rate limited on a rolling hourly window:

| Plan | Analytics (insights mode) | Chat |
| --- | --- | --- |
| Growth | 50 / hour | 20 / hour |
| Enterprise | Custom | Custom |

**Simple mode** analytics are not rate limited.**Caching:** Repeated requests with the same parameters return cached results without consuming your rate limit. Use consistent query parameters to maximize cache hits.

Use `mode=simple` for dashboards and high-frequency polling. Reserve `mode=insights` for deep analysis.

* * *

## [​](https://docs.greenflash.ai/features/public-api#white-labeling)

White Labeling

Embed Greenflash analytics directly in your product under your own brand. Deliver user- or organization-specific insights powered by Greenflash, with full control over branding and domain.
*   **Brand control** — Remove all Greenflash branding for a fully native experience
*   **Tenant isolation** — Per-customer domains and isolated analytics environments
*   **Dual modes** — Use `simple` for real-time dashboards, `insights` for deep analysis

Available on the Enterprise plan. [Contact us](mailto:founders@greenflash.ai) to get started.

* * *

## [​](https://docs.greenflash.ai/features/public-api#error-handling)

Error Handling

| Status | Meaning | What to do |
| --- | --- | --- |
| `401` | Invalid or missing API key | Check your key at [Developer Settings](https://www.greenflash.ai/app/settings/developers?section=api-keys) |
| `403` | Plan doesn’t include this feature | [Upgrade your plan](https://www.greenflash.ai/app/settings/billing) |
| `404` | Resource not found | Verify the ID and try again |
| `429` | Rate limit exceeded | Wait and retry, or switch to `mode=simple` |

* * *

## [​](https://docs.greenflash.ai/features/public-api#next-steps)

Next Steps

## API Reference

Full endpoint documentation with request/response schemas.

## SDK Quickstart

Get your first insight in under 5 minutes.

## Claude Code Skill

Use Greenflash directly from your coding agent.

## Business Events

Link conversations to real business outcomes.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/custom-analyses)[Agent Skill Bring Greenflash insights directly into your coding agent — ask questions, diagnose issues, and implement fixes without leaving the terminal. Next](https://docs.greenflash.ai/features/agent-skill)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Authentication](https://docs.greenflash.ai/features/public-api#authentication)
*   [What’s Available](https://docs.greenflash.ai/features/public-api#what%E2%80%99s-available)
*   [Data Endpoints (All Plans)](https://docs.greenflash.ai/features/public-api#data-endpoints-all-plans)
*   [Analytics Endpoints (Growth+)](https://docs.greenflash.ai/features/public-api#analytics-endpoints-growth%2B)
*   [Chat Endpoint (Growth+)](https://docs.greenflash.ai/features/public-api#chat-endpoint-growth%2B)
*   [Analysis Modes](https://docs.greenflash.ai/features/public-api#analysis-modes)
*   [Chat Endpoint](https://docs.greenflash.ai/features/public-api#chat-endpoint)
*   [Example: End-to-End Setup](https://docs.greenflash.ai/features/public-api#example-end-to-end-setup)
*   [1. Identify a user](https://docs.greenflash.ai/features/public-api#1-identify-a-user)
*   [2. Log a conversation](https://docs.greenflash.ai/features/public-api#2-log-a-conversation)
*   [3. Retrieve analytics](https://docs.greenflash.ai/features/public-api#3-retrieve-analytics)
*   [4. Ask the AI agent](https://docs.greenflash.ai/features/public-api#4-ask-the-ai-agent)
*   [Pagination](https://docs.greenflash.ai/features/public-api#pagination)
*   [Rate Limits](https://docs.greenflash.ai/features/public-api#rate-limits)
*   [White Labeling](https://docs.greenflash.ai/features/public-api#white-labeling)
*   [Error Handling](https://docs.greenflash.ai/features/public-api#error-handling)
*   [Next Steps](https://docs.greenflash.ai/features/public-api#next-steps)