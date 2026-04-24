---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/agent-skill#content-area)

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

Developers

Agent Skill

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Developers](https://docs.greenflash.ai/features/public-api)

# Agent Skill

Bring Greenflash insights directly into your coding agent — ask questions, diagnose issues, and implement fixes without leaving the terminal.

_Stop alt-tabbing to a dashboard. Ask your coding agent what’s broken, who’s struggling, or which prompt needs work — and get answers grounded in real conversation data. Then fix it without leaving the editor._

**Works with any Skills-compatible agent.** The examples below use Claude Code, but the skill installs on any agent that supports the [Skills CLI](https://github.com/anthropics/skills).

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#install)

Install

Three commands. No environment setup.

Skills CLI (any agent)

Claude Code Marketplace

```
npx skills add greenflash-ai/agent-skills
```

On first run, the skill asks for your [API key](https://www.greenflash.ai/app/settings/developers?section=api-keys) and saves it to the project. That’s it — every subsequent run just works.

Source code and full README: [github.com/greenflash-ai/agent-skills](https://github.com/greenflash-ai/agent-skills)

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#why-this-exists)

Why This Exists

Dashboards are great for monitoring. They’re terrible for fixing.When something breaks in your AI product, the workflow usually looks like: notice a dip in a chart → click around for 10 minutes → find a bad conversation → figure out what went wrong → switch to your editor → find the code → make the change. That’s 30 minutes of context switching for a 2-minute fix.The Greenflash skill collapses that loop. You ask a question in natural language, the skill queries your real conversation data, and you get an answer with evidence — often with a code fix you can apply immediately.

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#what-you-can-do)

What You Can Do

The skill routes your question to the right workflow automatically. You don’t need to memorize commands — just describe what you want.
### [​](https://docs.greenflash.ai/features/agent-skill#check-product-health)

Check product health

```
/greenflash how are my products doing?
```

Get quality scores, sentiment trends, safety flags, and anomalies across all your products. Spot regressions before your users report them.
### [​](https://docs.greenflash.ai/features/agent-skill#diagnose-what%E2%80%99s-broken)

Diagnose what’s broken

```
/greenflash why is the checkout assistant failing?
```

Surfaces failing tools, error rates, root causes, and affected users from real conversations. Then offers to fix the code directly — finds the file, suggests the edit, applies it on confirmation.![Image 5: Greenflash Diagnose](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/claude_skill.png?fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=479e4685b8e884b4e36a61c5328d063e)
### [​](https://docs.greenflash.ai/features/agent-skill#optimize-prompts-and-models)

Optimize prompts and models

```
/greenflash which prompt has the most hallucinations?
```

Compares prompt versions by quality index, hallucination rate, and user sentiment. Shows what changed between versions and recommends specific edits. Say “fix it” and the agent locates the prompt file and applies the change.
### [​](https://docs.greenflash.ai/features/agent-skill#find-struggling-users)

Find struggling users

```
/greenflash who's churning this week?
```

Returns users with high frustration or struggle scores, grouped by segment. Drill into any user to see their full conversation history and understand what went wrong.
### [​](https://docs.greenflash.ai/features/agent-skill#triage-your-inbox)

Triage your inbox

```
/greenflash what's flagged?
```

Pulls your review inbox prioritized by severity — guardrail violations first, then safety issues, then low-quality interactions that need a human.
### [​](https://docs.greenflash.ai/features/agent-skill#set-up-the-sdk)

Set up the SDK

```
/greenflash-onboard
```

Walks you through adding the Greenflash SDK to your project. Installs the package, creates the client, wires up conversation logging, identifies users — typically 5-6 lines of code. Supports both Python and TypeScript.

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#common-workflows)

Common Workflows

### [​](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dsomething-broke-and-i-need-to-fix-it-now%E2%80%9D)

”Something broke and I need to fix it now”

```
/greenflash what's broken?
```

The diagnostic skill surfaces the biggest problems across your products: failing tools, root causes, guardrail violations, dissatisfaction patterns. For each issue it shows who’s affected and suggests a concrete fix.When you’re ready: _“Fix it.”_ The agent searches your codebase, finds the relevant file, and applies the change. It adds a `// greenflash:diagnose` comment at the fix site so future developers know the change was data-driven.
### [​](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dmy-vp-wants-a-status-update%E2%80%9D)

”My VP wants a status update”

```
/greenflash give me a health overview of Customer Support Bot
```

Returns a product-level health summary: quality trends, anomaly detection, safety signals, sentiment shifts. If something looks off, follow up in the same conversation — the skill maintains context across turns.
### [​](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Di-just-deployed-a-new-prompt-and-want-to-know-if-it%E2%80%99s-better%E2%80%9D)

”I just deployed a new prompt and want to know if it’s better”

```
/greenflash how is the support-v3 prompt performing compared to v2?
```

Compares versions by CQI, hallucination rate, user satisfaction, and topic distribution. If v3 is worse in some dimension, the skill tells you exactly where and recommends what to change.
### [​](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Di-want-to-understand-a-specific-user%E2%80%99s-experience%E2%80%9D)

”I want to understand a specific user’s experience”

```
/greenflash show me what's happening with user jane@acme.com
```

Returns the user’s conversation history, quality scores, frustration signals, and segment membership. Useful for debugging a specific support ticket or understanding a churn event.
### [​](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dset-up-greenflash-in-a-new-project%E2%80%9D)

”Set up Greenflash in a new project”

```
/greenflash-onboard
```

The unified onboarding skill auto-detects your codebase (Python or TypeScript), installs the SDK, creates a client, and wires up conversation logging. Follow-up skills handle prompt tracking (`/greenflash-onboard-prompts`), business events (`/greenflash-onboard-events`), and agentic message types (`/greenflash-onboard-agentic`).

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#how-it-works)

How It Works

1.   **You ask a question** in natural language — or invoke a specific sub-skill directly.
2.   **The router classifies your intent** and delegates to the right workflow (health, inbox, users, prompts, diagnostics, or onboarding).
3.   **The skill calls the Greenflash Chat API**, which runs a multi-step investigation using your real conversation data.
4.   **Results stream back** with progress indicators, then a final answer with evidence.
5.   **Follow-ups reuse the same conversation**, so you can drill deeper without re-explaining context.
6.   **When a fix is identified**, the skill can search your codebase and apply the change directly — with your confirmation.

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#all-skills)

All Skills

### [​](https://docs.greenflash.ai/features/agent-skill#analytics-&-diagnostics)

Analytics & Diagnostics

| Skill | What it does |
| --- | --- |
| `greenflash` | Entry point — classifies your question and routes to the right workflow |
| `greenflash-health` | Quality trends, anomalies, safety issues, and sentiment across products |
| `greenflash-inbox` | Triage flagged conversations, prioritized by severity |
| `greenflash-users` | User behavior, segments, cohorts, and individual lookups |
| `greenflash-prompts` | Prompt and model quality, optimization recommendations, and direct fixes |
| `greenflash-diagnose` | Root cause analysis for failing tools, friction patterns, and guardrail violations |

### [​](https://docs.greenflash.ai/features/agent-skill#sdk-integration)

SDK Integration

| Skill | What it does |
| --- | --- |
| `greenflash-onboard-unified` | One-command setup — auto-detects your codebase and walks through everything |
| `greenflash-onboard` | Core SDK integration (Python & TypeScript) |
| `greenflash-onboard-prompts` | System prompt logging for versioning and optimization |
| `greenflash-onboard-agentic` | Tool calls, reasoning traces, and agent workflow logging |
| `greenflash-onboard-events` | Business event tracking — link conversations to outcomes |
| `greenflash-verify` | Verify your integration is working: API key, SDK, client, and data flow |

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#configuration)

Configuration

The skill resolves your API key in this order:
1.   `$GREENFLASH_API_KEY` environment variable
2.   `.greenflash` file in the project root
3.   Interactive prompt (key is saved to `.greenflash` for future runs)

The `.greenflash` file is automatically added to `.gitignore` to prevent accidental commits.

For local development, set `GREENFLASH_API_URL` to point at your local API instance.

Analytics and Chat endpoints require a **Growth plan or higher**. Data and lookup endpoints work on all plans. [Upgrade here](https://www.greenflash.ai/app/settings/billing) if needed.

* * *

## [​](https://docs.greenflash.ai/features/agent-skill#next-steps)

Next Steps

## [GitHub Repository Source code, issues, and contribution guide.](https://github.com/greenflash-ai/agent-skills)

## [Public API Access Greenflash data programmatically.](https://docs.greenflash.ai/features/public-api)

## [SDK Quickstart Get your first insight in under 5 minutes.](https://docs.greenflash.ai/intro/quickstart)

## [Custom Analyses Turn business questions into always-on checks.](https://docs.greenflash.ai/features/custom-analyses)

Was this page helpful?

Yes No

[Previous Public API Programmatic access to your conversation data, analytics, and AI-powered insights.](https://docs.greenflash.ai/features/public-api)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Install](https://docs.greenflash.ai/features/agent-skill#install)
*   [Why This Exists](https://docs.greenflash.ai/features/agent-skill#why-this-exists)
*   [What You Can Do](https://docs.greenflash.ai/features/agent-skill#what-you-can-do)
*   [Check product health](https://docs.greenflash.ai/features/agent-skill#check-product-health)
*   [Diagnose what’s broken](https://docs.greenflash.ai/features/agent-skill#diagnose-what%E2%80%99s-broken)
*   [Optimize prompts and models](https://docs.greenflash.ai/features/agent-skill#optimize-prompts-and-models)
*   [Find struggling users](https://docs.greenflash.ai/features/agent-skill#find-struggling-users)
*   [Triage your inbox](https://docs.greenflash.ai/features/agent-skill#triage-your-inbox)
*   [Set up the SDK](https://docs.greenflash.ai/features/agent-skill#set-up-the-sdk)
*   [Common Workflows](https://docs.greenflash.ai/features/agent-skill#common-workflows)
*   [”Something broke and I need to fix it now”](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dsomething-broke-and-i-need-to-fix-it-now%E2%80%9D)
*   [”My VP wants a status update”](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dmy-vp-wants-a-status-update%E2%80%9D)
*   [”I just deployed a new prompt and want to know if it’s better”](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Di-just-deployed-a-new-prompt-and-want-to-know-if-it%E2%80%99s-better%E2%80%9D)
*   [”I want to understand a specific user’s experience”](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Di-want-to-understand-a-specific-user%E2%80%99s-experience%E2%80%9D)
*   [”Set up Greenflash in a new project”](https://docs.greenflash.ai/features/agent-skill#%E2%80%9Dset-up-greenflash-in-a-new-project%E2%80%9D)
*   [How It Works](https://docs.greenflash.ai/features/agent-skill#how-it-works)
*   [All Skills](https://docs.greenflash.ai/features/agent-skill#all-skills)
*   [Analytics & Diagnostics](https://docs.greenflash.ai/features/agent-skill#analytics-%26-diagnostics)
*   [SDK Integration](https://docs.greenflash.ai/features/agent-skill#sdk-integration)
*   [Configuration](https://docs.greenflash.ai/features/agent-skill#configuration)
*   [Next Steps](https://docs.greenflash.ai/features/agent-skill#next-steps)

![Image 6: Greenflash Diagnose](https://mintcdn.com/greenflash/1sUQuWzUVf0hQGio/public/content-images/claude_skill.png?w=840&fit=max&auto=format&n=1sUQuWzUVf0hQGio&q=85&s=6bf3a6f90248e7e19be2c3c17e590323)