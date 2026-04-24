---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/slack#content-area)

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

Slack App

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Data & Integrations](https://docs.greenflash.ai/intro/data-curation)

# Slack App

Get weekly summaries, real-time inbox alerts, and chat with the Greenflash agent — all directly in Slack.

The Greenflash Slack App brings your product intelligence into the workspace where your team already operates. Install it once, connect a channel, and your team gets three things: weekly summaries, real-time notifications, and a conversational AI agent they can talk to directly.![Image 5: Greenflash Agent in Slack](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_slack.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=4e65df15f48bf98474bcf8e4c25544ec)
## [​](https://docs.greenflash.ai/features/slack#install)

Install

1.   Go to **Settings > Developers > Slack** in the Greenflash web app.
2.   Click **Connect to Slack** — this starts the OAuth flow.
3.   Authorize the app in your Slack workspace and pick a default channel.

That’s it. The app is now connected and will start delivering notifications to your default channel.![Image 6: Slack onboarding](https://mintcdn.com/greenflash/L3O5yP22HwYZxjPd/public/content-images/slack_onboarding.png?fit=max&auto=format&n=L3O5yP22HwYZxjPd&q=85&s=40d3fc80197824ff919ba924d697d209) You can manage the connection, pause delivery, or disconnect entirely from the same settings page.
## [​](https://docs.greenflash.ai/features/slack#weekly-summaries)

Weekly summaries

Every Monday morning, Greenflash posts a full health digest to your channel. No setup beyond connecting — the summary is always enabled.![Image 7: Weekly summary in Slack](https://mintlify.s3.us-west-1.amazonaws.com/greenflash/public/content-images/greenflash_slack_app_chat.png) The summary includes:
*   **Pillar scores** — Satisfaction, Growth, Friction, and Safety with week-over-week deltas.
*   **Leverage insights** — Which products are your biggest risks and rewards, with PQI trends.
*   **Highlights** — Key insights and anomalies from the past week.
*   **Narrative** — An AI-composed story connecting the data points into a coherent picture of how your AI products are performing.
*   **Metrics** — Conversation counts, revenue attribution, and changes from the previous period.

The summary is delivered as an `overview.summary` event and is available on all plans, including Free.
## [​](https://docs.greenflash.ai/features/slack#real-time-notifications)

Real-time notifications

When something happens that needs attention, Greenflash sends it to Slack immediately. Notifications are grouped into a few categories:
### [​](https://docs.greenflash.ai/features/slack#inbox-alerts)

Inbox alerts

When Greenflash flags a conversation in your review inbox, the alert lands in Slack with severity, confidence, and a direct link.
*   **Novel patterns** — A new topic or behavior pattern has been detected.![Image 8: Novel pattern notification](https://mintlify.s3.us-west-1.amazonaws.com/greenflash/public/content-images/greenflash_slack_app_novelty.png)
*   **Churn risk** — A user interaction shows signs of dissatisfaction or potential churn.

### [​](https://docs.greenflash.ai/features/slack#custom-analysis-events)

Custom analysis events

Your custom analyses can trigger Slack notifications when they fire:
*   **Guardrail violations** — A safety guardrail was tripped.![Image 9: Guardrail violation in Slack](https://mintcdn.com/greenflash/L3O5yP22HwYZxjPd/public/content-images/slack_guardrail_message.png?fit=max&auto=format&n=L3O5yP22HwYZxjPd&q=85&s=434efb756aed29fb50a3c36e089220cc)
*   **Expectation failures** — A defined expectation wasn’t met.
*   **Evidence found** — A pattern you’re tracking was detected.

### [​](https://docs.greenflash.ai/features/slack#conversation-events)

Conversation events

Get notified on conversation-level signals:
*   Quality index changes, sentiment shifts, frustration spikes
*   New ratings, commercial intent signals
*   Conversation started events

### [​](https://docs.greenflash.ai/features/slack#interactive-actions)

Interactive actions

Notifications aren’t just read-only. Each one includes interactive buttons:
*   **Show Details** — Opens a modal with the full conversation analysis and participant info.
*   **Flag for Review** — Instantly creates a review item in your Greenflash inbox with an optional reason and comment. Your team can triage directly from Slack without opening the web app.

When a flagged conversation is later resolved or dismissed in Greenflash, the original Slack message updates in place to show the resolution status.
## [​](https://docs.greenflash.ai/features/slack#chat-with-the-agent)

Chat with the agent

Mention **@Greenflash** in any channel or send a direct message, and the Greenflash agent responds with the same analytical capabilities as the [web app agent](https://docs.greenflash.ai/intro/greenflash-agent).Ask it anything you’d ask in the dashboard:
*   “What’s the single most important change I can make to my product right now?”
*   “Which users are churning this week?”
*   “How is the support bot performing compared to last month?”

The agent has access to the same 20+ data-fetching tools as the web UI — product metrics, user rankings, root-cause analysis, anomaly detection, conversation lookups, and more. It responds in-thread, so follow-up questions maintain context.While processing, the agent updates a placeholder message with the tools it’s calling (“Gathering data… analyzing sentiment…”) so your team can see the work happening in real time.
## [​](https://docs.greenflash.ai/features/slack#channel-routing)

Channel routing

Different events can go to different channels. Send safety alerts to `#incidents`, product quality to `#product`, and review flags to `#support`.To configure routing:
1.   Go to **Settings > Developers > Slack**.
2.   Add a channel and select which event types should be delivered there.
3.   Optionally scope subscriptions to a specific product — so only alerts from your checkout bot go to `#checkout-team`.
4.   Custom analysis events can also be scoped to a specific analysis spec.

Each channel shows its own delivery stats (total count, success rate, last delivery) so you can verify things are working.

You can send a **test message** to any channel from the settings page to confirm delivery before going live.

## [​](https://docs.greenflash.ai/features/slack#plan-limits)

Plan limits

| Feature | Free | Growth | Enterprise |
| --- | --- | --- | --- |
| Weekly summary | Included | Included | Included |
| Inbox notifications | 1 per day | Unlimited | Unlimited |
| Custom analysis events | — | Unlimited | Unlimited |
| Conversation events | — | Unlimited | Unlimited |
| Channels | 1 | Multiple | Multiple |
| Agent chat | — | Included | Included |

## [​](https://docs.greenflash.ai/features/slack#next-steps)

Next steps

## [Greenflash Agent Learn more about the AI agent that powers Slack chat, the web app, and coding agents.](https://docs.greenflash.ai/intro/greenflash-agent)

## [Webhooks Send the same events to your own HTTP endpoints for custom integrations.](https://docs.greenflash.ai/intro/webhooks)

## [Custom Analyses Define the guardrails and expectations that trigger Slack notifications.](https://docs.greenflash.ai/features/custom-analyses)

## [Workflow Integrations Connect Greenflash to n8n, Zapier, and other automation tools.](https://docs.greenflash.ai/intro/workflow-integrations)

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/sampling)[Webhooks Get notified instantly when quality drops or conversations need attention. Next](https://docs.greenflash.ai/intro/webhooks)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Install](https://docs.greenflash.ai/features/slack#install)
*   [Weekly summaries](https://docs.greenflash.ai/features/slack#weekly-summaries)
*   [Real-time notifications](https://docs.greenflash.ai/features/slack#real-time-notifications)
*   [Inbox alerts](https://docs.greenflash.ai/features/slack#inbox-alerts)
*   [Custom analysis events](https://docs.greenflash.ai/features/slack#custom-analysis-events)
*   [Conversation events](https://docs.greenflash.ai/features/slack#conversation-events)
*   [Interactive actions](https://docs.greenflash.ai/features/slack#interactive-actions)
*   [Chat with the agent](https://docs.greenflash.ai/features/slack#chat-with-the-agent)
*   [Channel routing](https://docs.greenflash.ai/features/slack#channel-routing)
*   [Plan limits](https://docs.greenflash.ai/features/slack#plan-limits)
*   [Next steps](https://docs.greenflash.ai/features/slack#next-steps)

![Image 10: Greenflash Agent in Slack](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_slack.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=ce812ba2ff1cf80b467e872448860535)

![Image 11: Slack onboarding](https://mintcdn.com/greenflash/L3O5yP22HwYZxjPd/public/content-images/slack_onboarding.png?w=840&fit=max&auto=format&n=L3O5yP22HwYZxjPd&q=85&s=786158d814631e3f1fa7b0dee36804df)

![Image 12: Guardrail violation in Slack](https://mintcdn.com/greenflash/L3O5yP22HwYZxjPd/public/content-images/slack_guardrail_message.png?w=840&fit=max&auto=format&n=L3O5yP22HwYZxjPd&q=85&s=b9c3d83a8cd3af9fac68b1a262a54071)