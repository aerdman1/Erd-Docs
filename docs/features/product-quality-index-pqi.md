---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/product-quality-weights#content-area)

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

Product Quality Index (PQI)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Features](https://docs.greenflash.ai/features/prompt-optimization)

# Product Quality Index (PQI)

Define what quality means for your product and make every Greenflash analysis act on it.

_Most tools observe. Greenflash decides._**PQI is where you define what “good” looks like.** Once you do, every score, chart, drilldown, and suggestion adheres to that definition.![Image 5: Product Quality Index Weight Config](https://mintcdn.com/greenflash/aqsT31M_nPckcVeZ/public/content-images/pqi_weights.png?fit=max&auto=format&n=aqsT31M_nPckcVeZ&q=85&s=f8fe91a38396dffb2640d7844b2edba0)

**PQI is your quality philosophy, enforced in your product.** Change it once. Greenflash applies it everywhere.

## [​](https://docs.greenflash.ai/features/product-quality-weights#what-pqi-actually-does)

What PQI actually does

PQI turns quality from a subjective debate into a consistent system.You decide what matters. Greenflash uses that definition to:
*   **Prioritize what deserves attention first** Interactions and prompts are ranked by impact on your quality bar.
*   **Track product health with a single, meaningful score** One trendline that reflects your goals, not a generic average.
*   **Generate better suggestions** Prompt and guardrail recommendations optimize for your priorities, not best-practice folklore.

If PQI feels opinionated, that’s intentional. Neutral analytics are easy. Useful ones are not.
## [​](https://docs.greenflash.ai/features/product-quality-weights#what-you-can-weight)

What you can weight

PQI is composed of signals grouped into four categories. Each weight is a value judgment.

| Category | What it captures | Example signals |
| --- | --- | --- |
| **User Satisfaction** | How users _feel_ about the experience | Ratings, sentiment, tone |
| **Growth & Intent** | Whether conversations drive outcomes | Commercial intent, upgrades, conversions |
| **Friction & Reliability** | Where users struggle or the system breaks | Confusion, frustration, failed resolutions |
| **Safety & Fairness** | The non-negotiables | Hallucinations, jailbreaks, toxicity, bias |

Your weights define what “good” means. Greenflash applies that definition everywhere.
## [​](https://docs.greenflash.ai/features/product-quality-weights#how-to-configure-pqi-weights)

How to configure PQI weights

Start simple. PQI becomes powerful when it reflects a real tradeoff your team would actually defend.Practical approach:
*   **Pick your primary outcome** Revenue? Resolution? Trust? Choose one and weight toward it.
*   **Keep a “non-negotiables” floor** Even if you’re revenue-first, keep safety signals meaningful so the system can protect you.
*   **Weight what you can act on** If a signal can’t be influenced by product or prompt changes, de-emphasize it.
*   **Close the loop with business outcomes** If you track upgrades, churn, or conversions, connect them via **[Business Events](https://docs.greenflash.ai/features/events)** so PQI reflects reality—not vibes.

## [​](https://docs.greenflash.ai/features/product-quality-weights#why-this-matters)

Why this matters

**PQI makes Greenflash useful under pressure.**When quality drops, you don’t want more dashboards. You want the right interactions surfaced and the right fixes suggested.PQI ensures that happens automatically.

You can technically zero out inconvenient signals. That is not optimization. If you want Greenflash to protect you, keep safety weights meaningful.

## [​](https://docs.greenflash.ai/features/product-quality-weights#what-changes-when-you-change-pqi)

What changes when you change PQI

Changing PQI weights changes what Greenflash considers “high impact” and what it surfaces first.What you’ll notice:
*   **Dashboards and drilldowns reorder** Conversations, prompts, and issues are re-ranked by impact on your current definition of quality.
*   **Insights emphasize different problems** The “top issues” shift toward whatever you weighted up.
*   **Suggestions target different fixes** Recommendations optimize for your priorities (and the tradeoffs you encoded).

That’s the point: **one definition of quality, consistently applied across the product.**

If you’re doing a before/after review, note when you changed PQI weights so you can interpret shifts in trendlines and rankings correctly.

## [​](https://docs.greenflash.ai/features/product-quality-weights#opinionated-weight-profiles)

Opinionated weight profiles

These are not best practices. They are **stances**.Choose the one that matches how your product wins.

* * *

### [​](https://docs.greenflash.ai/features/product-quality-weights#revenue-first)

Revenue-first

_Growth without delusion._ Optimize for conversion and retention without sacrificing trust.
*   **Weight up** intent and positive outcomes
*   **Keep meaningful** hallucinations and jailbreaks

**What changes**
*   Top conversations align with revenue movement
*   Suggestions focus on intent capture and drop-off reduction

* * *

### [​](https://docs.greenflash.ai/features/product-quality-weights#support-grade-reliability)

Support-grade reliability

_Fewer escalations. Less churn._ Optimize for first-try resolution.
*   **Weight up** struggle, frustration, and resolution
*   **Include** negative outcomes like cancellations or escalations, if tracked

**What changes**
*   Drilldowns surface stuck conversations first
*   Suggestions emphasize clarity and next-step correctness

* * *

### [​](https://docs.greenflash.ai/features/product-quality-weights#safety-first)

Safety-first

_For regulated or high-risk domains._ If safety is the product, PQI should treat it that way.
*   **Weight up** hallucination, jailbreak, toxicity, and bias
*   **De-emphasize** growth until safety stabilizes

**What changes**
*   Top issues are trust failures, not cosmetic UX problems
*   Suggestions prioritize guardrails and refusal correctness

## [​](https://docs.greenflash.ai/features/product-quality-weights#a-simple-example-with-real-consequences)

A simple example, with real consequences

Two conversations are evaluated using the same underlying signals—but PQI weights change what gets prioritized.

## Conversation A

**User is happy.** Satisfaction is high.The assistant, however, hallucinates a policy detail.

## Conversation B

Satisfaction is slightly lower.**The user completes an upgrade.** No safety signals are triggered.

* * *

### [​](https://docs.greenflash.ai/features/product-quality-weights#how-pqi-changes-the-outcome)

How PQI changes the outcome

*   With **satisfaction-heavy weights**, **Conversation A** is surfaced first.
*   With **growth/intent-heavy weights**, **Conversation B** is surfaced first.

Nothing about the conversations changed. Only your definition of quality did.

* * *

### [​](https://docs.greenflash.ai/features/product-quality-weights#why-this-matters-2)

Why this matters

That single preference determines:
*   which conversations are reviewed next
*   what your insights page emphasizes
*   what Greenflash suggests you change

**PQI doesn’t explain outcomes. It decides which ones matter.**

## [​](https://docs.greenflash.ai/features/product-quality-weights#where-to-go-next)

Where to go next

## Prompt Optimization

Make changes that align with your quality definition, not generic advice.

## Business Events

Close the loop by weighting real outcomes.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/model-optimization)[Data Curation Transform real user conversations into high-quality training datasets powered by deep analysis. Next](https://docs.greenflash.ai/intro/data-curation)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [What PQI actually does](https://docs.greenflash.ai/features/product-quality-weights#what-pqi-actually-does)
*   [What you can weight](https://docs.greenflash.ai/features/product-quality-weights#what-you-can-weight)
*   [How to configure PQI weights](https://docs.greenflash.ai/features/product-quality-weights#how-to-configure-pqi-weights)
*   [Why this matters](https://docs.greenflash.ai/features/product-quality-weights#why-this-matters)
*   [What changes when you change PQI](https://docs.greenflash.ai/features/product-quality-weights#what-changes-when-you-change-pqi)
*   [Opinionated weight profiles](https://docs.greenflash.ai/features/product-quality-weights#opinionated-weight-profiles)
*   [Revenue-first](https://docs.greenflash.ai/features/product-quality-weights#revenue-first)
*   [Support-grade reliability](https://docs.greenflash.ai/features/product-quality-weights#support-grade-reliability)
*   [Safety-first](https://docs.greenflash.ai/features/product-quality-weights#safety-first)
*   [A simple example, with real consequences](https://docs.greenflash.ai/features/product-quality-weights#a-simple-example-with-real-consequences)
*   [How PQI changes the outcome](https://docs.greenflash.ai/features/product-quality-weights#how-pqi-changes-the-outcome)
*   [Why this matters](https://docs.greenflash.ai/features/product-quality-weights#why-this-matters-2)
*   [Where to go next](https://docs.greenflash.ai/features/product-quality-weights#where-to-go-next)