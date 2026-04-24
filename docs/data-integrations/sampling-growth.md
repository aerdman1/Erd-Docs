---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/sampling#content-area)

[Greenflash home page![Image 1: light logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=5b0635308575d5082ba3214adf289bfa)![Image 2: dark logo](https://mintcdn.com/greenflash/dolPuTTMnm2vInVv/public/greenflash_logo_dark_mode.png?fit=max&auto=format&n=dolPuTTMnm2vInVv&q=85&s=c2f8c735e19145c5f28c6d2e8e7fc15e)](https://docs.greenflash.ai/)

Search...

Ctrl K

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

Ctrl K

*   [Status](https://greenflash.instatus.com/)
*   [GitHub](https://github.com/greenflash-ai)
*   [Support](mailto:support@greenflash.ai)

Search...

Navigation

Data & Integrations

Sampling

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Data & Integrations](https://docs.greenflash.ai/intro/data-curation)

# Sampling

Control data ingestion rates for high-volume applications

For high-volume applications, you can control the percentage of data that is ingested using sampling. This helps manage costs while still capturing representative data and ensuring critical information always gets through.
## [​](https://docs.greenflash.ai/features/sampling#how-sampling-works)

How Sampling Works

Both `/messages` and `/events` endpoints support sampling via two fields:

| Field | Type | Description |
| --- | --- | --- |
| `sampleRate` | number (0-1) | The probability that this request will be ingested. `0.1` means 10% of requests are stored. Defaults to `1.0` (all requests). |
| `forceSample` | boolean | When `true`, bypasses sampling and ensures the request is always ingested. |

**Free plan customers** are not affected by sampling. All data is ingested regardless of the `sampleRate` value.

## [​](https://docs.greenflash.ai/features/sampling#messages-vs-events)

Messages vs. Events

Sampling works differently for messages and events to optimize for their distinct use cases:
### [​](https://docs.greenflash.ai/features/sampling#messages-conversation-level-sampling)

Messages: Conversation-Level Sampling

For `/messages`, sampling is **deterministic per conversation**. Either all messages in a conversation are ingested or none are.This ensures:
*   Complete conversation context is preserved
*   No fragmented conversations with missing messages
*   Consistent behavior across retries and multiple message batches

```
# All messages for this conversation will be kept or dropped together
curl --request POST \
  --url https://www.greenflash.ai/api/v1/messages \
  --header 'Authorization: Bearer <token>' \
  --header 'Content-Type: application/json' \
  --data '{
    "externalConversationId": "conv-123",
    "productId": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
    "messages": [{"role": "user", "content": "Hello"}],
    "sampleRate": 0.1
  }'
```

### [​](https://docs.greenflash.ai/features/sampling#events-per-event-sampling)

Events: Per-Event Sampling

For `/events`, sampling is **non-deterministic per event**. Each event has an independent probability of being ingested.This ensures:
*   Even distribution across all organizations and event types
*   No entire buckets (org, eventType) are permanently included or excluded
*   Representative sampling across your entire event stream

```
# Each event is independently sampled
curl --request POST \
  --url https://www.greenflash.ai/api/v1/events \
  --header 'Authorization: Bearer <token>' \
  --header 'Content-Type: application/json' \
  --data '{
    "eventType": "feature_used",
    "productId": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
    "value": "search",
    "sampleRate": 0.1
  }'
```

## [​](https://docs.greenflash.ai/features/sampling#when-to-use-sampling)

When to Use Sampling

### [​](https://docs.greenflash.ai/features/sampling#high-frequency-data)

High-Frequency Data

If you’re tracking high-volume data like general usage events or routine conversations, sample at 10-20% to capture trends without storing every occurrence.

```
# Sample 10% of routine feature usage
{
  "eventType": "page_view",
  "sampleRate": 0.1
}
```

### [​](https://docs.greenflash.ai/features/sampling#critical-data)

Critical Data

Always use `forceSample: true` for high-value data that should never be dropped:
*   **Events:**`purchase_completed`, `subscription_started`, `churn_detected`
*   **Messages:** Support escalations, error conversations, VIP customer interactions

```
# Always capture purchase events
{
  "eventType": "purchase_completed",
  "influence": "positive",
  "value": "299.00",
  "valueType": "currency",
  "forceSample": true
}
```

## [​](https://docs.greenflash.ai/features/sampling#response-for-dropped-requests)

Response for Dropped Requests

When a request is dropped due to sampling, the API returns a `204 No Content` response. This indicates the request was valid but intentionally not processed.Your integration should handle this gracefully:

```
const response = await fetch('https://www.greenflash.ai/api/v1/events', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    eventType: 'feature_used',
    productId: productId,
    sampleRate: 0.1
  })
});

if (response.status === 204) {
  // Request was valid but dropped due to sampling - this is expected
  console.log('Event sampled out');
} else if (response.ok) {
  // Event was ingested
  const data = await response.json();
  console.log('Event created:', data.eventId);
}
```

## [​](https://docs.greenflash.ai/features/sampling#best-practices)

Best Practices

1.   **Start with 100% sampling** during development and initial rollout to ensure your integration is working correctly.
2.   **Reduce sampling gradually** as volume increases. Monitor your analytics to ensure you’re still capturing representative data.
3.   **Never sample critical business events.** Use `forceSample: true` for events that directly impact revenue or customer success metrics.
4.   **Consider conversation importance** when sampling messages. High-value customer conversations or error scenarios should use `forceSample: true`.
5.   **Monitor the 204 response rate** to verify your sampling is working as expected.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/events)[Slack App Get weekly summaries, real-time inbox alerts, and chat with the Greenflash agent — all directly in Slack. Next](https://docs.greenflash.ai/features/slack)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [How Sampling Works](https://docs.greenflash.ai/features/sampling#how-sampling-works)
*   [Messages vs. Events](https://docs.greenflash.ai/features/sampling#messages-vs-events)
*   [Messages: Conversation-Level Sampling](https://docs.greenflash.ai/features/sampling#messages-conversation-level-sampling)
*   [Events: Per-Event Sampling](https://docs.greenflash.ai/features/sampling#events-per-event-sampling)
*   [When to Use Sampling](https://docs.greenflash.ai/features/sampling#when-to-use-sampling)
*   [High-Frequency Data](https://docs.greenflash.ai/features/sampling#high-frequency-data)
*   [Critical Data](https://docs.greenflash.ai/features/sampling#critical-data)
*   [Response for Dropped Requests](https://docs.greenflash.ai/features/sampling#response-for-dropped-requests)
*   [Best Practices](https://docs.greenflash.ai/features/sampling#best-practices)