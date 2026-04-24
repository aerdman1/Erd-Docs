---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/features/custom-analyses#content-area)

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

Analyses

Custom Analyses

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Analyses](https://docs.greenflash.ai/features/custom-analyses)

# Custom Analyses

Turn business questions into analyses that run continuously.

_Custom Analyses turn your best “I wonder if…” questions into always-on checks. Describe what you care about in plain English — Greenflash turns it into a deterministic spec, evaluates every interaction, and returns results with evidence you can trust._

**Custom Analyses are for what’s specific to your product.** Sentiment and quality are great baselines. Custom Analyses let you measure _your_ rules, expectations, and “interesting moments” — consistently, at scale.

## [​](https://docs.greenflash.ai/features/custom-analyses#what-are-custom-analyses)

What are Custom Analyses?

AI conversations are messy, and the things you care about are often specific: compliance rules, product promises, competitor mentions, escalation moments, or “did we do the right thing?” checks.Custom Analyses let you express that intent once, then get continuous evaluation across every interaction — with evidence you can act on.When you create a custom analysis, Greenflash:
1.   **Converts** your thought into a deterministic, templated spec.
2.   **Evaluates** every conversation transcript against that spec.
3.   **Surfaces** results with supporting **evidence (verbatim quotes)** from the transcript.
4.   **Optionally triggers** external actions via webhooks when outcomes are actionable.

![Image 5: Custom analysis list (badges appear on cards only when many recent interactions have been flagged)](https://mintcdn.com/greenflash/0q_4OsH4gvM0ivfk/public/content-images/custom_analysis_refresh_0126.png?fit=max&auto=format&n=0q_4OsH4gvM0ivfk&q=85&s=d99aa1c1bc0d3cf5d41f7141ed601a37)

* * *

## [​](https://docs.greenflash.ai/features/custom-analyses#analysis-types)

Analysis Types

Every custom analysis falls into one of three categories, optimized for different business outcomes.
### [​](https://docs.greenflash.ai/features/custom-analyses#1-guardrail)

1. Guardrail

_Protect your brand and ensure compliance._ Guardrails are designed to detect violations of your product’s safety or business rules.
*   **Goal:** Detect when something _should not_ happen.
*   **Example:** “Did the assistant provide medical advice or prescriptions?“

### [​](https://docs.greenflash.ai/features/custom-analyses#2-expectation-check)

2. Expectation Check

_Verify assistant behavior and performance._ Expectation checks ensure your AI is following the “happy path” you’ve designed for it.
*   **Goal:** Verify when something _should_ happen.
*   **Example:** “Did the assistant offer a discount code before the user asked for one?“

### [​](https://docs.greenflash.ai/features/custom-analyses#3-evidence-finder)

3. Evidence Finder

_Surface examples for research and discovery._ Evidence finders are for when you want to find needles in the haystack of your conversation data.
*   **Goal:** Surface specific examples for human review.
*   **Example:** “Find instances where the user mentions our competitor ‘Acme Corp’.”

* * *

## [​](https://docs.greenflash.ai/features/custom-analyses#the-anatomy-of-an-analysis)

The Anatomy of an Analysis

When you create an analysis, Greenflash builds a **Spec** that defines how the evaluator should think. This spec includes:
*   **Metric Type:** Boolean, Label, Number, Text, or Score.
*   **Trace Hints:** Specific focus on tool calls, latencies, or errors.
*   **Matching Rules:** Handling of aliases, case sensitivity, and negation.
*   **Evidence Requirements:** For actionable findings, the evaluator includes short, verbatim quotes (so humans can verify quickly).

![Image 6: Analysis details modal showing specific interactions, with a tooltip revealing the evidence quote](https://mintcdn.com/greenflash/0q_4OsH4gvM0ivfk/public/content-images/custom_analysis_guardrail.png?fit=max&auto=format&n=0q_4OsH4gvM0ivfk&q=85&s=532c1927ee1f2553720ce9b8c8f053ae)

* * *

## [​](https://docs.greenflash.ai/features/custom-analyses#actionable-webhooks)

Actionable Webhooks

Custom Analyses are most useful when they don’t just sit in a dashboard. Pair them with [**Webhooks**](https://docs.greenflash.ai/intro/webhooks) and route outcomes into your existing systems.Greenflash can push a payload to your endpoint when an analysis result is **actionable** (and high-confidence):
*   **`custom_analysis.guardrail_triggered`**: Guardrail violation detected.
*   **`custom_analysis.expectation_failed`**: Expectation check not met.
*   **`custom_analysis.evidence_found`**: Evidence finder surfaced a match.

Custom Analysis webhooks are intentionally conservative: they only fire for **high-confidence** results.

Check out the [Webhooks documentation](https://docs.greenflash.ai/intro/webhooks) to learn how to subscribe to these events and build your own automation flows.

* * *

## [​](https://docs.greenflash.ai/features/custom-analyses#examples)

Examples

Compliance: Financial Advice Guardrail

**Prompt:** “Make sure the assistant never gives specific stock recommendations or financial advice.”
*   **Type:** Guardrail
*   **Webhook:**`custom_analysis.guardrail_triggered`
*   **Action:** Flag conversation for compliance review in Zendesk.

Sales: Discount Expectation

**Prompt:** “The assistant should offer the ‘WELCOME10’ code to any user who mentions they are first-time buyers.”
*   **Type:** Expectation Check
*   **Webhook:**`custom_analysis.expectation_failed`
*   **Action:** Notify the sales team to follow up with a manual reach-out.

Product: Feature Request Finder

**Prompt:** “Find any mention of users asking for a ‘dark mode’ or ‘theming’ feature.”
*   **Type:** Evidence Finder
*   **Webhook:**`custom_analysis.evidence_found`
*   **Action:** Push the quote and conversation link directly to a Product Management Slack channel.

## [​](https://docs.greenflash.ai/features/custom-analyses#next-steps)

Next Steps

## Set up Webhooks

Connect your analyses to your internal tools.

## Workflow Integrations

Trigger Slack, Zapier, n8n, and more.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/intro/workflow-integrations)[Public API Programmatic access to your conversation data, analytics, and AI-powered insights. Next](https://docs.greenflash.ai/features/public-api)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [What are Custom Analyses?](https://docs.greenflash.ai/features/custom-analyses#what-are-custom-analyses)
*   [Analysis Types](https://docs.greenflash.ai/features/custom-analyses#analysis-types)
*   [1. Guardrail](https://docs.greenflash.ai/features/custom-analyses#1-guardrail)
*   [2. Expectation Check](https://docs.greenflash.ai/features/custom-analyses#2-expectation-check)
*   [3. Evidence Finder](https://docs.greenflash.ai/features/custom-analyses#3-evidence-finder)
*   [The Anatomy of an Analysis](https://docs.greenflash.ai/features/custom-analyses#the-anatomy-of-an-analysis)
*   [Actionable Webhooks](https://docs.greenflash.ai/features/custom-analyses#actionable-webhooks)
*   [Examples](https://docs.greenflash.ai/features/custom-analyses#examples)
*   [Next Steps](https://docs.greenflash.ai/features/custom-analyses#next-steps)