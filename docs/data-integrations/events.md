---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/events#content-area)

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

Data & Integrations

Events

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Data & Integrations](https://docs.greenflash.ai/intro/data-curation)

# Events

Close the loop between AI interactions and business outcomes.

_Connect real-world user actions to your AI conversations. By tracking timestamped business events, you enable Greenflash to validate which interactions drive revenue, retention, and delight—and which ones lead to churn._

**Events are the bridge between conversation and conversion.** While tools like Amplitude or PostHog track _what_ happened, Greenflash connects _why_ it happened by linking outcomes directly to the AI interactions that preceded them.

## [​](https://docs.greenflash.ai/features/events#why-track-events)

Why Track Events?

Greenflash provides powerful analytics on user interactions, giving you visibility into conversation quality, sentiment, and engagement. Tracking events adds a critical layer of business context to these insights.By correlating downstream user actions with upstream AI interactions, you can:
*   **Attribute Success:** Link specific AI responses directly to business outcomes like upgrades or purchases.
*   **Validate Quality:** Confirm heuristic signals (like sentiment) with tangible outcome data.
*   **Deepen Insights:** Train Greenflash to identify the conversation patterns that drive real-world results.

Events work for any AI product that drives user actions, not just chatbots. Whether you’re building AI-powered sales tools, workflow automation, or content generation, events let you measure what matters: real business outcomes.

## [​](https://docs.greenflash.ai/features/events#when-to-send-events)

When to Send Events

Capture moments that matter. Send an event whenever a user reaches a milestone that represents value creation (or loss).
### [​](https://docs.greenflash.ai/features/events#positive-indicators)

Positive Indicators

_Signals that the user is succeeding._
*   `signup_completed`
*   `trial_started`
*   `task_success`
*   `upgrade_purchased`

### [​](https://docs.greenflash.ai/features/events#negative-indicators)

Negative Indicators

_Signals of friction or churn._
*   `cancellation_requested`
*   `error_encountered`
*   `workflow_abandoned`

### [​](https://docs.greenflash.ai/features/events#contextual-indicators)

Contextual Indicators

_Neutral signals that provide usage context._
*   `feature_viewed`
*   `step_completed`
*   `usage_logged`

## [​](https://docs.greenflash.ai/features/events#integration-guide)

Integration Guide

Sending events is a simple API call. You can trigger this from your backend, frontend, or webhooks.
### [​](https://docs.greenflash.ai/features/events#the-endpoint)

The Endpoint

`POST https://www.greenflash.ai/api/v1/events`
### [​](https://docs.greenflash.ai/features/events#basic-example-customer-support-chatbot)

Basic Example: Customer Support Chatbot

Here’s how you might track a user upgrading to a “Pro” plan immediately after a helpful support chat:

```
curl --request POST \
  --url https://www.greenflash.ai/api/v1/events \
  --header 'Authorization: Bearer <token>' \
  --header 'Content-Type: application/json' \
  --data '{
    "eventType": "upgrade",
    "productId": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
    "conversationId": "3c90c3cc-0d44-4b50-8888-8dd25736052a",
    "influence": "positive",
    "value": "149.00",
    "valueType": "currency",
    "properties": {
      "plan": "pro",
      "billing_cycle": "annual"
    },
    "insertId": "unique-id-123"
  }'
```

### [​](https://docs.greenflash.ai/features/events#beyond-chatbots-other-ai-product-examples)

Beyond Chatbots: Other AI Product Examples

Events are valuable across many types of AI products. Here are some scenarios:

Sales Engagement: AI-Suggested Outreach

If your product helps sales teams with AI-generated comments or relationship-building suggestions, track when those interactions convert to real conversations:

```
# Track when a prospect replies to AI-suggested engagement
POST /api/v1/events
{
  "eventType": "prospect_replied",
  "conversationId": "abc-123",
  "influence": "positive",
  "value": "1",
  "valueType": "numeric",
  "properties": {
    "engagement_type": "linkedin_comment",
    "days_since_first_touch": 3
  }
}

# Track when the conversation advances to a meeting
POST /api/v1/events
{
  "eventType": "meeting_booked",
  "conversationId": "abc-123",
  "influence": "positive",
  "value": "50000",
  "valueType": "currency",
  "properties": {
    "pipeline_stage": "qualification",
    "engagement_touches": 5
  }
}
```

**The insight:** Which AI suggestions actually lead to pipeline? What patterns exist in successful engagement strategies vs. ignored ones?

Operations: AI Workflow Analysis

If your product uses AI to analyze and optimize business processes, track when recommendations get implemented:

```
# Track when an AI-identified improvement is acted on
POST /api/v1/events
{
  "eventType": "workflow_optimized",
  "conversationId": "workflow-session-456",
  "influence": "positive",
  "value": "40",
  "valueType": "numeric",
  "properties": {
    "process_area": "finance_operations",
    "improvement_type": "automation_identified",
    "estimated_hours_saved": 40
  }
}

# Track the business impact when automation goes live
POST /api/v1/events
{
  "eventType": "automation_deployed",
  "conversationId": "workflow-session-456",
  "influence": "positive",
  "value": "5000",
  "valueType": "currency",
  "properties": {
    "automation_type": "process_standardization",
    "departments_impacted": 3
  }
}
```

**The insight:** Are AI discovery sessions leading to real operational changes? Which types of insights drive the most value?

Lead Intelligence: AI Social Monitoring

If your product monitors conversations to identify high-intent prospects, track which signals lead to actual conversions:

```
# Track when an AI-identified lead responds to outreach
POST /api/v1/events
{
  "eventType": "lead_responded",
  "conversationId": "signal-789",
  "influence": "positive",
  "value": "1",
  "valueType": "numeric",
  "properties": {
    "intent_signal": "competitor_frustration",
    "platform": "reddit",
    "time_to_response_hours": 2
  }
}

# Track when that lead becomes a customer
POST /api/v1/events
{
  "eventType": "lead_converted",
  "conversationId": "signal-789",
  "influence": "positive",
  "value": "2500",
  "valueType": "currency",
  "properties": {
    "channel": "social_listening",
    "time_to_conversion_days": 14,
    "original_intent_type": "competitor_mention"
  }
}
```

**The insight:** Which intent signals convert vs. which are false positives? Optimize your monitoring criteria based on actual revenue data.

### [​](https://docs.greenflash.ai/features/events#key-fields)

Key Fields

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `eventType` | string | Yes | The name of the event (e.g., `upgrade`). |
| `productId` | uuid | Yes | Your Greenflash Product ID. |
| `value` | string | Yes | The measurable value (e.g., `"149.00"`). |
| `valueType` | enum | No | How to interpret `value`: `currency`, `numeric`, `text`, or `boolean`. Defaults to `text`. |
| `influence` | enum | No | `positive`, `negative`, or `neutral`. Defaults to `neutral`. |
| `qualityImpactScore` | number | No | Fine-grained quality impact from `-1.0` to `1.0`. Overrides `influence` if provided. |
| `conversationId` | uuid | No | Link this event to a specific Greenflash conversation. |
| `externalConversationId` | string | No | Link using your own conversation identifier. |
| `externalUserId` | string | No | Associate the event with a user in your system. |
| `eventAt` | ISO 8601 | No | When the event occurred. Defaults to now. Useful for importing historical data. |
| `insertId` | string | No | Unique key for idempotency. Prevents duplicate events on retry. |
| `properties` | object | No | Additional context as key-value pairs for filtering and analysis. |

For the complete API specification, check out the [API Reference](https://docs.greenflash.ai/api-reference/business-events/create-an-event).

## [​](https://docs.greenflash.ai/features/events#sampling)

Sampling

For high-volume applications, you can control the percentage of events that are ingested using the `sampleRate` field (0-1). Use `forceSample: true` for critical events that should never be dropped.

For detailed information on sampling behavior, including the differences between message and event sampling, see the [Sampling documentation](https://docs.greenflash.ai/features/sampling).

## [​](https://docs.greenflash.ai/features/events#the-impact-on-quality-scores)

The Impact on Quality Scores

Events directly feed into your **Product Quality Index (PQI)** and **Conversation Quality Index (CQI)**.
1.   **Weighted Scoring:** You can configure the impact of events in your quality settings. This allows you to weight business outcomes (like purchases) more heavily than other signals in your CQI and PQI scores.
2.   **Validation:** Events serve as the “ground truth” for your analytics. They turn assumptions into facts.

## [​](https://docs.greenflash.ai/features/events#recommended-workflow)

Recommended Workflow

1.   **Identify Milestones:** Pick events that define success for your product (e.g., “Onboarding Complete”, “Subscription Started”).
2.   **Instrument Your Code:** Add the API call to your backend logic where these events occur.
3.   **Link Conversations:** Whenever possible, pass the `conversationId` if the event happened during or shortly after an AI session.
4.   **Verify:** Check the Greenflash dashboard to see your events populating the **Business Outcomes** view.

## [​](https://docs.greenflash.ai/features/events#next-steps)

Next Steps

## Product Analytics

See how events drive your product metrics.

## Connect Conversations

Learn how to link events to specific chats.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/intro/data-curation)[Sampling Control data ingestion rates for high-volume applications Next](https://docs.greenflash.ai/features/sampling)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Why Track Events?](https://docs.greenflash.ai/features/events#why-track-events)
*   [When to Send Events](https://docs.greenflash.ai/features/events#when-to-send-events)
*   [Positive Indicators](https://docs.greenflash.ai/features/events#positive-indicators)
*   [Negative Indicators](https://docs.greenflash.ai/features/events#negative-indicators)
*   [Contextual Indicators](https://docs.greenflash.ai/features/events#contextual-indicators)
*   [Integration Guide](https://docs.greenflash.ai/features/events#integration-guide)
*   [The Endpoint](https://docs.greenflash.ai/features/events#the-endpoint)
*   [Basic Example: Customer Support Chatbot](https://docs.greenflash.ai/features/events#basic-example-customer-support-chatbot)
*   [Beyond Chatbots: Other AI Product Examples](https://docs.greenflash.ai/features/events#beyond-chatbots-other-ai-product-examples)
*   [Key Fields](https://docs.greenflash.ai/features/events#key-fields)
*   [Sampling](https://docs.greenflash.ai/features/events#sampling)
*   [The Impact on Quality Scores](https://docs.greenflash.ai/features/events#the-impact-on-quality-scores)
*   [Recommended Workflow](https://docs.greenflash.ai/features/events#recommended-workflow)
*   [Next Steps](https://docs.greenflash.ai/features/events#next-steps)