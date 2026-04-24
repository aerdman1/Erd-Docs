---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/ai-product-analysis#content-area)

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

AI Product Analysis

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Getting Started](https://docs.greenflash.ai/intro/quickstart)

# AI Product Analysis

Deep, multi-layered analysis of every conversation to understand quality, safety, and user behavior.

Greenflash analyzes every interaction between your users and AI products in real-time, transforming raw conversations into actionable intelligence. Our analysis engine processes messages as they arrive, builds contextual understanding at the conversation level, and aggregates insights across your entire product—all without you writing a single line of analysis code.
## [​](https://docs.greenflash.ai/intro/ai-product-analysis#the-three-layer-analysis-architecture)

The three-layer analysis architecture

Your AI product generates signals at multiple levels. A single toxic message matters, but so does the conversation’s overall trajectory and your product’s behavioral patterns. Greenflash’s three-layer architecture captures insights at every scale:
1.   **Message Analysis**: Real-time processing of every user message, assistant response, and tool call
2.   **Conversation Analysis**: Contextual understanding of entire interactions and their outcomes
3.   **Product Analysis**: Strategic insights from patterns across all conversations

Each layer feeds into the next, creating a comprehensive understanding of your AI product’s performance that you can’t get from logs or basic metrics alone.
## [​](https://docs.greenflash.ai/intro/ai-product-analysis#message-level-analysis)

Message-level analysis

Every message—whether from users, your AI, or tool calls—undergoes immediate analysis across multiple dimensions. This happens asynchronously within milliseconds of message ingestion.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#core-language-understanding)

Core language understanding

Our analysis engine extracts meaning from every message. Examples include:
*   **Sentiment Detection**: Precise classification as positive, neutral, or negative based on semantic meaning
*   **Topic Extraction**: High-level subject identification with automatic grouping into behavioral categories
*   **Keyword Extraction**: Relevant terms central to understanding, filtered for significance
*   **Named Entity Recognition**: Identification of people, organizations, locations, products, and events
*   **Emotion Analysis**: Detection of joy, frustration, confusion, anger, and other emotional signals

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#safety-&-risk-detection)

Safety & risk detection

Protect your product and users with comprehensive safety monitoring, including:
*   **Bias Detection**: Identifies biased language from both users and AI responses
*   **Toxicity Monitoring**: Catches harmful, offensive, or inappropriate content
*   **Jailbreak Detection**: Recognizes prompt injection and manipulation attempts
*   **Hallucination Detection**: Flags potentially fabricated or unsupported AI responses

Our analysis suite continuously expands based on emerging risks and customer needs.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#agentic-workflow-tracking)

Agentic workflow tracking

For AI agents and complex workflows, we also analyze:
*   Tool call success rates and failure patterns
*   Observation and thought processes
*   Workflow state transitions
*   Error recovery attempts
*   Latency and performance metrics

Each analysis generates a score, label, and supporting metadata, creating a rich dataset for understanding message-level quality.
## [​](https://docs.greenflash.ai/intro/ai-product-analysis#conversation-level-analysis)

Conversation-level analysis

Individual messages tell a story, but conversations reveal the plot. Our conversation analysis synthesizes message-level signals into meaningful patterns.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#conversation-quality-index-cqi)

Conversation Quality Index (CQI)

Every conversation receives a quality score from 0-100, calculated from:
*   Average user sentiment throughout the interaction
*   Change in sentiment from beginning to end
*   Frustration across the conversation
*   Struggle across the conversation
*   Commercial intent across the conversation
*   User and AI bias/toxicity detection rates
*   Jailbreak and hallucination occurrences
*   User-provided ratings (when available)
*   Custom metric contributions

This single metric lets you instantly identify which conversations need attention and track quality trends over time.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#contextual-intelligence)

Contextual intelligence

*   **Dynamic Summarization**: AI-generated summary of what happened and why it matters
*   **Topic Classification**: Primary subject with confidence scoring
*   **Behavioral Insights**: Two specific, actionable insights per conversation
*   **Outcome Analysis**: Whether the user’s goal was achieved
*   **System Prompt Suggestions**: Recommended improvements based on conversation patterns

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#aggregated-safety-metrics)

Aggregated safety metrics

*   Percentage of messages with bias, toxicity, or safety issues
*   Most common user emotion throughout the conversation
*   Risk scoring for sensitive scenarios
*   Compliance flag triggers

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#product-level-analysis)

Product-level analysis

Zoom out from individual conversations to see your entire AI product’s health through aggregated analytics and pattern recognition.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#product-quality-index-pqi)

Product Quality Index (PQI)

Like CQI for conversations, PQI provides a single 0-100 score for your entire product based on:
*   Average sentiment across all users
*   Aggregate change in sentiment patterns
*   Overall safety issue detection rates
*   Average conversation ratings
*   Custom metric performance

Track PQI over time to measure the impact of changes, compare products, and set quality benchmarks.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#trend-analysis)

Trend analysis

*   **Topic Evolution**: How conversation subjects change over time
*   **Keyword Patterns**: Emerging themes and declining interests
*   **Issue Clustering**: Common problems grouped by similarity
*   **Sentiment Trajectories**: Quality trends by hour, day, or custom timeframe

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#strategic-insights)

Strategic insights

Product-level analysis generates high-value insights like:
*   “Response quality drops 23% during peak hours—consider scaling compute”
*   “Users asking about ‘refunds’ have 3x higher churn rate”
*   “Enabling tool calling improved task completion by 41%”
*   “Conversations about pricing convert at 2x when sentiment stays positive”

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#user-segments-&-behavioral-analysis)

User segments & behavioral analysis

Not all users are equal. Greenflash automatically identifies key user segments and analyzes their unique behaviors.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#automatic-segmentation)

Automatic segmentation

Greenflash identifies key user segments automatically. Examples include:
*   **Churned Users**: Single-conversation users who never return
*   **Returning Users**: Multi-conversation engaged users
*   **Happy Users**: High satisfaction based on ratings and sentiment
*   **Power Users**: High-volume, deeply engaged users
*   **At-Risk Users**: Declining satisfaction patterns

Segments update dynamically as user behavior evolves, ensuring your understanding stays current.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#behavioral-intelligence)

Behavioral intelligence

For each segment, our AI analyzes conversation patterns to understand:
*   Why users behave the way they do
*   What differentiates successful vs failed interactions
*   Which features or responses drive satisfaction
*   How to improve outcomes for each group

Example insights:
*   “Churned users consistently encounter hallucinations when asking about pricing”
*   “Returning users value quick tool execution over conversational depth”
*   “Happy users receive 40% more structured data in responses”

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#custom-analyses)

Custom analyses

Your business has unique quality requirements. Custom analyses let you define your own metrics that run on every conversation.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#how-it-works)

How it works

1.   **Define in plain English**: “Did the user mention a competitor?”
2.   **Greenflash generates the spec**: We create evaluation criteria and evidence requirements
3.   **Automatic execution**: Your custom analysis runs on all future (and historical) conversations
4.   **Quality Index integration**: Include custom metrics in CQI/PQI calculations with your chosen weights

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#supported-metric-types)

Supported metric types

*   **Boolean**: Presence/absence detection (“Was pricing discussed?”)
*   **Classification**: Single or multiple labels (“What type of support request?”)
*   **Scoring**: 0-1 propensity scores (“How likely to convert?”)
*   **Counting**: Numeric measurements (“How many API calls failed?”)
*   **Extraction**: Verbatim text capture (“What was the resolution?”)

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#real-world-examples)

Real-world examples

*   Detect mentions of specific competitors or products
*   Track compliance with regulatory requirements
*   Measure sales qualification signals
*   Monitor custom tool usage patterns
*   Extract resolution reasons for support tickets

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#time-series-analysis)

Time-series analysis

Understanding change over time is crucial for product improvement. Every metric can be analyzed across temporal dimensions:
*   **Real-time monitoring**: Live quality metrics as conversations happen
*   **Historical trending**: Week-over-week, month-over-month comparisons
*   **Anomaly detection**: Automatic alerts when metrics deviate significantly
*   **Segment analysis**: Compare user groups across time periods
*   **Feature impact measurement**: Before/after analysis of changes

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#why-choose-greenflash-over-alternatives)

Why choose Greenflash over alternatives

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#vs-building-in-house)

vs. Building in-house

**Time to value**: 6 months of engineering vs. 5 minutes of integration
*   Skip building 12+ analysis models
*   Avoid maintaining ML infrastructure
*   No need to hire ML/NLP specialists
*   Eliminate ongoing model training costs
*   Focus your team on core product, not analytics infrastructure

**True cost comparison**:
*   In-house: 2-3 engineers × 6 months + ongoing maintenance = $500K+ year one
*   Greenflash: Integrate today, scale with usage-based pricing

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#vs-generic-analytics-tools)

vs. Generic analytics tools

Traditional analytics tell you what happened. Greenflash tells you what it means for AI products specifically.**AI-native understanding**:
*   Distinguishes between user, assistant, tool calls, and observations
*   Tracks conversation flow, not just isolated events
*   Understands hallucinations, jailbreaks, and AI-specific failures
*   Analyzes prompt effectiveness and system behavior

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#vs-observability-platforms)

vs. Observability platforms

Logs and traces show technical execution. Greenflash reveals user experience.**Beyond debugging**:
*   Quality scoring, not just error tracking
*   Sentiment analysis, not just latency metrics
*   Behavioral insights, not just system metrics
*   Business impact, not just technical performance

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#the-greenflash-difference)

The Greenflash difference

**1. Zero-effort intelligence** Send us messages, get back insights. No model training, no configuration, no maintenance. Our AI does the heavy lifting so yours can focus on serving users.**2. Production-hardened at scale** Processing millions of conversations across diverse AI products means our models have seen it all. Your edge cases are our Tuesday.**3. Continuous improvement without effort** As we enhance our models and add analyses, you automatically get smarter insights. No upgrades, no migrations, no retraining.**4. Purpose-built for AI products** Every feature is designed specifically for teams building with LLMs:
*   Native support for RAG, agents, and tool use
*   Multi-turn conversation understanding
*   Streaming and async message support
*   Model-agnostic analysis

**5. Actionable by default** We don’t just identify problems—we suggest solutions:
*   System prompt improvements based on failure patterns
*   Quality thresholds tuned to your baseline
*   Segment-specific recommendations
*   Direct integrations with your workflow tools

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#evidence-based-iteration)

Evidence-based iteration

Stop guessing what improves your AI product. Every change you make—from prompt tweaks to model switches—has measurable impact on quality metrics. A/B test with confidence, knowing exactly how changes affect user experience.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#compliance-&-safety-assurance)

Compliance & safety assurance

For regulated industries or sensitive use cases, comprehensive analysis provides audit trails, safety metrics, and compliance evidence. Know that your AI stays within bounds and catch problems before they become incidents.
### [​](https://docs.greenflash.ai/intro/ai-product-analysis#roi-that-compounds)

ROI that compounds

Every conversation analyzed makes your product better:
*   Identify patterns before they become problems
*   Reduce churn by catching quality issues early
*   Increase conversion by understanding what works
*   Accelerate development with clear success metrics
*   Build competitive moat through deep user understanding

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#data-privacy-&-ownership)

Data privacy & ownership

Your data remains yours:
*   **Full data ownership**: Export everything, anytime
*   **No model training on your data**: Your conversations stay private
*   **SOC 2 Type II compliant**: Enterprise-grade security
*   **Data residency options**: Choose where your data lives
*   **Immediate deletion**: Remove data instantly when needed
*   **Encrypted at rest and in transit**: Bank-level encryption throughout

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#built-for-scale)

Built for scale

Greenflash’s analysis engine is designed for production:
*   **Asynchronous processing**: Analyses never slow down your application
*   **Automatic scaling**: Handles spike traffic without degradation
*   **Intelligent batching**: Efficient processing of high message volumes
*   **Smart caching**: Frequently accessed insights served instantly
*   **API accessibility**: Every analysis available via REST or SDK

### [​](https://docs.greenflash.ai/intro/ai-product-analysis#performance-guarantees)

Performance guarantees

*   Message ingestion: < 100ms p99 latency
*   Analysis completion: < 5 seconds for all message analyses
*   Conversation analysis: < 30 seconds end-to-end
*   Product analysis: Updates every 2 hours or on-demand
*   Custom analyses: Same performance as built-in analyses
*   Webhook delivery: < 1 second from trigger to delivery

## [​](https://docs.greenflash.ai/intro/ai-product-analysis#getting-started)

Getting started

The moment you send your first messages to Greenflash, our analysis engine starts working. No configuration required—though you can customize everything from quality weights to analysis thresholds as you learn what matters most for your product.Start with the basics:
1.   View message-level analyses in real-time
2.   Monitor your Conversation Quality Index
3.   Track Product Quality trends
4.   Define your first custom analysis
5.   Set up webhooks for quality alerts

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/intro/quickstart)[AI Product Optimization AI-powered prompt engineering and system optimization based on real user interactions and business outcomes. Next](https://docs.greenflash.ai/intro/ai-product-optimization)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [The three-layer analysis architecture](https://docs.greenflash.ai/intro/ai-product-analysis#the-three-layer-analysis-architecture)
*   [Message-level analysis](https://docs.greenflash.ai/intro/ai-product-analysis#message-level-analysis)
*   [Core language understanding](https://docs.greenflash.ai/intro/ai-product-analysis#core-language-understanding)
*   [Safety & risk detection](https://docs.greenflash.ai/intro/ai-product-analysis#safety-%26-risk-detection)
*   [Agentic workflow tracking](https://docs.greenflash.ai/intro/ai-product-analysis#agentic-workflow-tracking)
*   [Conversation-level analysis](https://docs.greenflash.ai/intro/ai-product-analysis#conversation-level-analysis)
*   [Conversation Quality Index (CQI)](https://docs.greenflash.ai/intro/ai-product-analysis#conversation-quality-index-cqi)
*   [Contextual intelligence](https://docs.greenflash.ai/intro/ai-product-analysis#contextual-intelligence)
*   [Aggregated safety metrics](https://docs.greenflash.ai/intro/ai-product-analysis#aggregated-safety-metrics)
*   [Product-level analysis](https://docs.greenflash.ai/intro/ai-product-analysis#product-level-analysis)
*   [Product Quality Index (PQI)](https://docs.greenflash.ai/intro/ai-product-analysis#product-quality-index-pqi)
*   [Trend analysis](https://docs.greenflash.ai/intro/ai-product-analysis#trend-analysis)
*   [Strategic insights](https://docs.greenflash.ai/intro/ai-product-analysis#strategic-insights)
*   [User segments & behavioral analysis](https://docs.greenflash.ai/intro/ai-product-analysis#user-segments-%26-behavioral-analysis)
*   [Automatic segmentation](https://docs.greenflash.ai/intro/ai-product-analysis#automatic-segmentation)
*   [Behavioral intelligence](https://docs.greenflash.ai/intro/ai-product-analysis#behavioral-intelligence)
*   [Custom analyses](https://docs.greenflash.ai/intro/ai-product-analysis#custom-analyses)
*   [How it works](https://docs.greenflash.ai/intro/ai-product-analysis#how-it-works)
*   [Supported metric types](https://docs.greenflash.ai/intro/ai-product-analysis#supported-metric-types)
*   [Real-world examples](https://docs.greenflash.ai/intro/ai-product-analysis#real-world-examples)
*   [Time-series analysis](https://docs.greenflash.ai/intro/ai-product-analysis#time-series-analysis)
*   [Why choose Greenflash over alternatives](https://docs.greenflash.ai/intro/ai-product-analysis#why-choose-greenflash-over-alternatives)
*   [vs. Building in-house](https://docs.greenflash.ai/intro/ai-product-analysis#vs-building-in-house)
*   [vs. Generic analytics tools](https://docs.greenflash.ai/intro/ai-product-analysis#vs-generic-analytics-tools)
*   [vs. Observability platforms](https://docs.greenflash.ai/intro/ai-product-analysis#vs-observability-platforms)
*   [The Greenflash difference](https://docs.greenflash.ai/intro/ai-product-analysis#the-greenflash-difference)
*   [Evidence-based iteration](https://docs.greenflash.ai/intro/ai-product-analysis#evidence-based-iteration)
*   [Compliance & safety assurance](https://docs.greenflash.ai/intro/ai-product-analysis#compliance-%26-safety-assurance)
*   [ROI that compounds](https://docs.greenflash.ai/intro/ai-product-analysis#roi-that-compounds)
*   [Data privacy & ownership](https://docs.greenflash.ai/intro/ai-product-analysis#data-privacy-%26-ownership)
*   [Built for scale](https://docs.greenflash.ai/intro/ai-product-analysis#built-for-scale)
*   [Performance guarantees](https://docs.greenflash.ai/intro/ai-product-analysis#performance-guarantees)
*   [Getting started](https://docs.greenflash.ai/intro/ai-product-analysis#getting-started)