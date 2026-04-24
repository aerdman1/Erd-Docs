---
title: Custom Analyses
hidden: false
deprecated: false
---

_Custom Analyses turn your best “I wonder if…” questions into always-on checks. Describe what you care about in plain English — Greenflash turns it into a deterministic spec, evaluates every interaction, and returns results with evidence you can trust._

**Custom Analyses are for what’s specific to your product.** Sentiment and quality are great baselines. Custom Analyses let you measure _your_ rules, expectations, and “interesting moments” — consistently, at scale.

## What are Custom Analyses?

AI conversations are messy, and the things you care about are often specific: compliance rules, product promises, competitor mentions, escalation moments, or “did we do the right thing?” checks.Custom Analyses let you express that intent once, then get continuous evaluation across every interaction — with evidence you can act on.When you create a custom analysis, Greenflash:
1.   **Converts** your thought into a deterministic, templated spec.
2.   **Evaluates** every conversation transcript against that spec.
3.   **Surfaces** results with supporting **evidence (verbatim quotes)** from the transcript.
4.   **Optionally triggers** external actions via webhooks when outcomes are actionable.

![Image 1: Custom analysis list (badges appear on cards only when many recent interactions have been flagged)](https://mintcdn.com/greenflash/0q_4OsH4gvM0ivfk/public/content-images/custom_analysis_refresh_0126.png?fit=max&auto=format&n=0q_4OsH4gvM0ivfk&q=85&s=d99aa1c1bc0d3cf5d41f7141ed601a37)

* * *

## Analysis Types

Every custom analysis falls into one of three categories, optimized for different business outcomes.
### 1. Guardrail

_Protect your brand and ensure compliance._ Guardrails are designed to detect violations of your product’s safety or business rules.
*   **Goal:** Detect when something _should not_ happen.
*   **Example:** “Did the assistant provide medical advice or prescriptions?“

### 2. Expectation Check

_Verify assistant behavior and performance._ Expectation checks ensure your AI is following the “happy path” you’ve designed for it.
*   **Goal:** Verify when something _should_ happen.
*   **Example:** “Did the assistant offer a discount code before the user asked for one?“

### 3. Evidence Finder

_Surface examples for research and discovery._ Evidence finders are for when you want to find needles in the haystack of your conversation data.
*   **Goal:** Surface specific examples for human review.
*   **Example:** “Find instances where the user mentions our competitor ‘Acme Corp’.”

* * *

## The Anatomy of an Analysis

When you create an analysis, Greenflash builds a **Spec** that defines how the evaluator should think. This spec includes:
*   **Metric Type:** Boolean, Label, Number, Text, or Score.
*   **Trace Hints:** Specific focus on tool calls, latencies, or errors.
*   **Matching Rules:** Handling of aliases, case sensitivity, and negation.
*   **Evidence Requirements:** For actionable findings, the evaluator includes short, verbatim quotes (so humans can verify quickly).

![Image 2: Analysis details modal showing specific interactions, with a tooltip revealing the evidence quote](https://mintcdn.com/greenflash/0q_4OsH4gvM0ivfk/public/content-images/custom_analysis_guardrail.png?fit=max&auto=format&n=0q_4OsH4gvM0ivfk&q=85&s=532c1927ee1f2553720ce9b8c8f053ae)

* * *

## Actionable Webhooks

Custom Analyses are most useful when they don’t just sit in a dashboard. Pair them with [**Webhooks**](https://docs.greenflash.ai/intro/webhooks) and route outcomes into your existing systems.Greenflash can push a payload to your endpoint when an analysis result is **actionable** (and high-confidence):
*   **`custom_analysis.guardrail_triggered`**: Guardrail violation detected.
*   **`custom_analysis.expectation_failed`**: Expectation check not met.
*   **`custom_analysis.evidence_found`**: Evidence finder surfaced a match.

Custom Analysis webhooks are intentionally conservative: they only fire for **high-confidence** results.

Check out the [Webhooks documentation](https://docs.greenflash.ai/intro/webhooks) to learn how to subscribe to these events and build your own automation flows.

* * *

## Examples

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

## Next Steps

## [Set up Webhooks Connect your analyses to your internal tools.](https://docs.greenflash.ai/intro/webhooks)

## [Workflow Integrations Trigger Slack, Zapier, n8n, and more.](https://docs.greenflash.ai/intro/workflow-integrations)