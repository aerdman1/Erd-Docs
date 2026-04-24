---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/greenflash-agent#content-area)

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

Getting Started

Greenflash Agent

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Getting Started](https://docs.greenflash.ai/intro/quickstart)

# Greenflash Agent

An AI analyst built into Greenflash that can answer questions about your data, surface correlations, generate reports, and take actions in your account.

Greenflash has a built-in AI agent that sits on top of all your conversation data, analyses, and product metrics. Instead of clicking through dashboards to find what you need, you can ask a question in plain English and get an answer grounded in your real data.The agent isn’t a search bar. It calls the same analytical tools that power the rest of the platform — product metrics, conversation lookups, user rankings, anomaly detection, root-cause analysis — and synthesizes the results into a single, contextualized response.
## [​](https://docs.greenflash.ai/intro/greenflash-agent#opening-the-agent)

Opening the agent

There are three ways to start a conversation:
*   **`Cmd+G`** — Opens the agent directly from anywhere in the app.
*   **Command palette (`Cmd+K`)** — Open the palette and type a question. The agent takes over when your input looks like a question rather than a navigation command.
*   **“Ask AI” chips** — Contextual prompts appear throughout pages (product detail, inbox, interactions). Click one to open the agent with that question pre-loaded.

![Image 5: Chat with Greenflash](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_starting_stage.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=a2f295bcd6bf486614c0dd28c5cf5132) The agent is aware of what page you’re on. If you’re viewing a specific product and ask “what’s trending?”, it scopes the answer to that product automatically. Same for conversations, users, segments, and inbox items.
## [​](https://docs.greenflash.ai/intro/greenflash-agent#what-you-can-ask)

What you can ask

The agent handles a wide range of questions. Here are the categories that come up most:
### [​](https://docs.greenflash.ai/intro/greenflash-agent#product-health)

Product health

> “How are my products doing?”

Get PQI trends, sentiment shifts, frustration levels, hallucination rates, and topic breakdowns across all your products — or drill into one. Useful for daily check-ins or when something feels off and you’re not sure where to look.
### [​](https://docs.greenflash.ai/intro/greenflash-agent#diagnostics)

Diagnostics

> “Why is the checkout assistant failing?”

The agent surfaces failing tools, error patterns, root causes, and affected users from real conversations. It goes beyond what the dashboard shows by correlating signals across dimensions — a tool failure that only affects one user segment, a prompt version that degrades quality for a specific topic, a model that hallucinates more during peak hours.![Image 6: Agent diagnostics and optimization recommendations](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_product_optimization.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=86c8f938f47c1c963b89e67bbee95603)
### [​](https://docs.greenflash.ai/intro/greenflash-agent#conversations-and-users)

Conversations and users

> “Show me the most frustrated users this week”

Rank users by frustration, struggle, sentiment, or commercial intent. Drill into any individual to see their full conversation history, segment membership, and quality scores. You can also search conversations with filters — by product, user, date range, or review status.![Image 7: Agent comparing user segments](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_user_research.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=d6e0ecedafb429843b082406c41d64ed)
### [​](https://docs.greenflash.ai/intro/greenflash-agent#prompts-and-models)

Prompts and models

> “How is the support-v3 prompt performing compared to v2?”

Compare prompt versions by quality index, hallucination rate, and user satisfaction. See model-level performance breakdowns with safety signals and usage patterns. The agent tells you what changed and whether it’s better or worse.
### [​](https://docs.greenflash.ai/intro/greenflash-agent#inbox-triage)

Inbox triage

> “What’s flagged for review?”

Pull your review inbox prioritized by severity — guardrail violations first, then safety issues, then low-quality interactions that need a human. Get the full context on any flagged item without leaving the conversation.
### [​](https://docs.greenflash.ai/intro/greenflash-agent#reports)

Reports

> “Generate a report on my top products for the last 30 days”

The agent kicks off a full insight report — an AI-composed narrative with evidence, recommendations, and charts. Reports generate asynchronously and are shareable with your team or stakeholders.
### [​](https://docs.greenflash.ai/intro/greenflash-agent#cross-entity-insights)

Cross-entity insights

> “Are there any non-obvious correlations in my data?”

This is where the agent goes beyond what dashboards can show. It scans across models, prompts, topics, time periods, and user segments to find patterns you wouldn’t think to look for — a topic that only causes frustration when handled by a specific model, a user segment whose quality dropped after a prompt change, a time-of-day effect on hallucination rates.
### [​](https://docs.greenflash.ai/intro/greenflash-agent#temporal-anomalies)

Temporal anomalies

> “Has anything unusual happened in the last week?”

Detects topic spikes, quality drops, and sentiment shifts compared to your baseline. Useful for catching regressions after a deployment or identifying emerging issues before they become trends.
## [​](https://docs.greenflash.ai/intro/greenflash-agent#how-it-works)

How it works

When you ask a question, the agent:
1.   **Reads the page context** — It knows what product, conversation, user, or inbox item you’re currently viewing and uses that to scope the query.
2.   **Selects the right tools** — The agent has access to over 20 specialized data-fetching tools covering products, conversations, users, segments, prompts, models, inbox items, anomalies, root causes, and more. It picks the ones relevant to your question.
3.   **Calls tools in parallel** — When multiple data points are needed, the agent fetches them simultaneously. You’ll see each tool call appear in real time as it executes.
4.   **Synthesizes a response** — Results from all tool calls are combined into a single, readable answer with specific numbers, evidence, and recommendations.

Multi-turn conversations work naturally. Follow up with “why?” or “dig deeper into that second point” and the agent maintains full context from the prior exchange.
## [​](https://docs.greenflash.ai/intro/greenflash-agent#contextual-awareness)

Contextual awareness

The agent adjusts its behavior based on where you are in the app:

| Page | Default behavior |
| --- | --- |
| **Product detail** | Scopes questions to that product. “Summarize” gives a full health overview. |
| **Interaction detail** | Uses that conversation as context. “Summarize” explains what happened and why it matters. |
| **Inbox item** | Explains why the conversation was flagged, with root cause analysis. |
| **Segment detail** | Answers from the perspective of that user segment, grounded in their actual conversations. |
| **Prompt detail** | Analyzes prompt performance, strengths, weaknesses, and version comparisons. |

You can always override the context by being specific: “Ignore this page — how are all my products doing?”
## [​](https://docs.greenflash.ai/intro/greenflash-agent#tips-for-getting-the-most-out-of-the-agent)

Tips for getting the most out of the agent

*   **Be specific when you can.** “Why is PQI dropping for the onboarding bot?” will get a more targeted answer than “what’s wrong?”
*   **Follow up.** The agent keeps context across turns, so “show me the worst conversations from that product” works naturally after a health overview.
*   **Use it from the right page.** If you’re already on a product detail page, the agent knows the product. You don’t need to name it.
*   **Ask for comparisons.** “Compare the support bot to the sales bot” or “how does v3 compare to v2?” — the agent handles side-by-side analysis well.
*   **Generate reports for stakeholders.** When your VP asks “how’s the AI product doing?”, ask the agent to generate a report. It produces a shareable document, not a chat transcript.

## [​](https://docs.greenflash.ai/intro/greenflash-agent#beyond-the-web-app)

Beyond the web app

The Greenflash Agent isn’t limited to the dashboard. You can access the same intelligence from other tools your team already uses:

## [Slack App Get weekly product summaries, inbox notifications, and chat with the agent directly in Slack. Install it from your workspace settings.](https://docs.greenflash.ai/features/slack)

## [Agent Skill Bring Greenflash into Claude Code or any Skills-compatible coding agent. Diagnose issues, optimize prompts, and implement fixes without leaving the terminal.](https://docs.greenflash.ai/features/agent-skill)

![Image 8: Greenflash Agent in Slack](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_slack.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=4e65df15f48bf98474bcf8e4c25544ec)![Image 9: Greenflash Agent in Claude Code](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_claude_code.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=9a4fbab922d34d72266bb02879a88313)

The Greenflash Agent requires a **Growth plan or higher**. [Upgrade here](https://www.greenflash.ai/app/settings/billing) if needed.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/intro/ai-product-optimization)[Prompt Optimization & Management Complete guide to recording, analyzing, managing, and optimizing prompts with Greenflash Next](https://docs.greenflash.ai/features/prompt-optimization)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Opening the agent](https://docs.greenflash.ai/intro/greenflash-agent#opening-the-agent)
*   [What you can ask](https://docs.greenflash.ai/intro/greenflash-agent#what-you-can-ask)
*   [Product health](https://docs.greenflash.ai/intro/greenflash-agent#product-health)
*   [Diagnostics](https://docs.greenflash.ai/intro/greenflash-agent#diagnostics)
*   [Conversations and users](https://docs.greenflash.ai/intro/greenflash-agent#conversations-and-users)
*   [Prompts and models](https://docs.greenflash.ai/intro/greenflash-agent#prompts-and-models)
*   [Inbox triage](https://docs.greenflash.ai/intro/greenflash-agent#inbox-triage)
*   [Reports](https://docs.greenflash.ai/intro/greenflash-agent#reports)
*   [Cross-entity insights](https://docs.greenflash.ai/intro/greenflash-agent#cross-entity-insights)
*   [Temporal anomalies](https://docs.greenflash.ai/intro/greenflash-agent#temporal-anomalies)
*   [How it works](https://docs.greenflash.ai/intro/greenflash-agent#how-it-works)
*   [Contextual awareness](https://docs.greenflash.ai/intro/greenflash-agent#contextual-awareness)
*   [Tips for getting the most out of the agent](https://docs.greenflash.ai/intro/greenflash-agent#tips-for-getting-the-most-out-of-the-agent)
*   [Beyond the web app](https://docs.greenflash.ai/intro/greenflash-agent#beyond-the-web-app)

![Image 10: Chat with Greenflash](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_starting_stage.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=aee9570bd0143990cd71c48c92606f5a)

![Image 11: Agent diagnostics and optimization recommendations](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_product_optimization.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=feed3bb0d2395cda214223cd3e48efa7)

![Image 12: Agent comparing user segments](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_user_research.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=78e80be6875cdb54fdbebf9857620a5c)

![Image 13: Greenflash Agent in Slack](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_slack.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=ce812ba2ff1cf80b467e872448860535)

![Image 14: Greenflash Agent in Claude Code](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/greenflash_agent_claude_code.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=737d988b212e1f8668e83c206ceb5df3)