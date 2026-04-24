---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/data-curation#content-area)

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

Data Curation

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Data & Integrations](https://docs.greenflash.ai/intro/data-curation)

# Data Curation

Transform real user conversations into high-quality training datasets powered by deep analysis.

Greenflash helps you build training datasets from real production conversations, filtered and organized by comprehensive quality analysis.
## [​](https://docs.greenflash.ai/intro/data-curation#intelligent-data-selection)

Intelligent data selection

Greenflash’s analysis engine identifies which conversations make good training examples and which demonstrate patterns to avoid.
### [​](https://docs.greenflash.ai/intro/data-curation#quality-based-curation)

Quality-based curation

Export conversations filtered by:
*   Quality scores (high for positive training, low for negative examples)
*   User ratings and satisfaction metrics
*   Edge cases and unusual patterns
*   Specific topics or use cases

Every export includes:
*   Full conversation transcript
*   Quality metrics and analysis scores
*   User ratings and feedback
*   Topic classification and keywords
*   Sentiment progression
*   Safety issue flags

### [​](https://docs.greenflash.ai/intro/data-curation#custom-filtering)

Custom filtering

Build datasets that match your exact training needs:
*   Filter by sentiment trajectory (improving vs. declining)
*   Select specific error types (hallucinations, refusals, confusion)
*   Choose conversation lengths and complexity levels
*   Include only rated conversations with explicit feedback
*   Combine multiple criteria for precise curation

## [​](https://docs.greenflash.ai/intro/data-curation#training-data-that-matters)

Training data that matters

### [​](https://docs.greenflash.ai/intro/data-curation#positive-examples)

Positive examples

Greenflash identifies what makes conversations successful:
*   High user satisfaction scores
*   Positive sentiment throughout
*   Successful task completion
*   Efficient problem resolution
*   No safety or quality issues

### [​](https://docs.greenflash.ai/intro/data-curation#negative-examples)

Negative examples

Learn from what goes wrong:
*   Hallucination occurrences with context
*   Sentiment drops with triggering messages
*   Failed task attempts with breakdown points
*   Safety violations with specific patterns
*   User frustration signals

### [​](https://docs.greenflash.ai/intro/data-curation#balanced-datasets)

Balanced datasets

Greenflash helps create representative training sets:
*   Topic coverage across categories
*   Varied conversation complexity
*   Balance of positive and negative examples
*   Representative user interaction patterns

## [​](https://docs.greenflash.ai/intro/data-curation#export-capabilities)

Export capabilities

Each exported conversation includes:
*   Complete message transcripts with metadata
*   Quality scores and analysis results
*   Sentiment, topic, and safety annotations
*   Tool calls and system prompts
*   User ratings and feedback

Available formats:
*   CSV for analysis and filtering
*   JSON for model training pipelines
*   Custom schemas for your requirements

## [​](https://docs.greenflash.ai/intro/data-curation#workflow)

Workflow

1.   Deploy your AI with Greenflash monitoring
2.   Accumulate and analyze real conversations
3.   Export curated datasets based on quality metrics
4.   Fine-tune models with production data
5.   Measure improvement and iterate

## [​](https://docs.greenflash.ai/intro/data-curation#privacy-and-compliance)

Privacy and compliance

*   **Data ownership**: Your conversations remain yours
*   **Filtering controls**: Exclude sensitive information
*   **Anonymization**: Remove PII before export
*   **Audit trails**: Track what data was exported when
*   **Access controls**: Limit who can export data

## [​](https://docs.greenflash.ai/intro/data-curation#common-use-cases)

Common use cases

*   **Fine-tuning**: Select high-quality conversations for model training
*   **Evaluation**: Build test sets from real edge cases
*   **Error analysis**: Export and study failure patterns
*   **RLHF**: Curate examples with clear quality signals

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/product-quality-weights)[Events Close the loop between AI interactions and business outcomes. Next](https://docs.greenflash.ai/features/events)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Intelligent data selection](https://docs.greenflash.ai/intro/data-curation#intelligent-data-selection)
*   [Quality-based curation](https://docs.greenflash.ai/intro/data-curation#quality-based-curation)
*   [Custom filtering](https://docs.greenflash.ai/intro/data-curation#custom-filtering)
*   [Training data that matters](https://docs.greenflash.ai/intro/data-curation#training-data-that-matters)
*   [Positive examples](https://docs.greenflash.ai/intro/data-curation#positive-examples)
*   [Negative examples](https://docs.greenflash.ai/intro/data-curation#negative-examples)
*   [Balanced datasets](https://docs.greenflash.ai/intro/data-curation#balanced-datasets)
*   [Export capabilities](https://docs.greenflash.ai/intro/data-curation#export-capabilities)
*   [Workflow](https://docs.greenflash.ai/intro/data-curation#workflow)
*   [Privacy and compliance](https://docs.greenflash.ai/intro/data-curation#privacy-and-compliance)
*   [Common use cases](https://docs.greenflash.ai/intro/data-curation#common-use-cases)