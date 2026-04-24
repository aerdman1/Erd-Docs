---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/webhooks#content-area)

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

Webhooks

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Data & Integrations](https://docs.greenflash.ai/intro/data-curation)

# Webhooks

Get notified instantly when quality drops or conversations need attention.

Webhooks let you receive real-time notifications when important events happen in your conversations. Instead of constantly polling our API to check if sentiment dropped or a conversation needs attention, we push the data to you the moment it matters.
## [​](https://docs.greenflash.ai/intro/webhooks#why-webhooks-matter)

Why webhooks matter

AI products fail in production. A user gets frustrated, sentiment tanks, your quality index drops—and you don’t know until it’s too late.Webhooks solve this. They give you instant visibility into quality issues so you can intervene, automate responses, or trigger alerts before damage compounds. Whether you’re escalating to human support, logging incidents in your internal systems, or building auto-recovery flows, webhooks allow for the real-time intervention in your AI product.
## [​](https://docs.greenflash.ai/intro/webhooks#available-events)

Available events

Greenflash tracks quality across conversations and products. You can subscribe to the following events:
### [​](https://docs.greenflash.ai/intro/webhooks#conversations)

Conversations

*   **`conversation.started`**: Triggered when a new conversation starts
*   **`conversation.quality_index`**: Triggered when a conversation quality index (CQI) drops below 60%
*   **`conversation.sentiment`**: Triggered when a conversation’s average sentiment becomes negative
*   **`conversation.frustration`**: Triggered when user frustration is detected (score > 0.5)
*   **`conversation.struggle`**: Triggered when user struggle is detected (score > 0.5)
*   **`conversation.commercial_intent`**: Triggered when commercial intent is detected (score > 0.4 with medium or high label)
*   **`conversation.rating`**: Triggered when a user gives a rating for a conversation

### [​](https://docs.greenflash.ai/intro/webhooks#products)

Products

*   **`product.quality_index`**: Triggered when a product quality index (PQI) drops below 60
*   **`product.sentiment`**: Triggered when product sentiment drops below 60%

### [​](https://docs.greenflash.ai/intro/webhooks#custom-analyses)

Custom Analyses

*   **`custom_analysis.guardrail_triggered`**: Triggered when a guardrail is violated
*   **`custom_analysis.expectation_failed`**: Triggered when an expectation check is not met
*   **`custom_analysis.evidence_found`**: Triggered when an evidence finder surfaces a match

**Want alerts that match your product?**[Custom Analyses](https://docs.greenflash.ai/features/custom-analyses) let you define your own guardrails, expectations, and evidence finders—then trigger webhooks when they fire.

## [​](https://docs.greenflash.ai/intro/webhooks#set-up-your-webhook-endpoint)

Set up your webhook endpoint

Create a webhook endpoint in your settings, choose which events you want to subscribe to, and we’ll start pushing event payloads to your URL.Your endpoint should:
1.   Respond with a `2xx` status code within 5 seconds
2.   Verify the webhook signature (see below)
3.   Process events asynchronously to avoid timeouts

We’ll retry failed deliveries with exponential backoff, but reliable endpoints are key to staying on top of quality issues in real time.
## [​](https://docs.greenflash.ai/intro/webhooks#verify-webhook-signatures)

Verify webhook signatures

Every webhook we send includes three headers you must verify to ensure the request actually came from Greenflash:
*   **`X-Greenflash-Signature`**: HMAC signature of the payload
*   **`X-Greenflash-Timestamp`**: Unix timestamp when the webhook was sent
*   **`X-Greenflash-Delivery`**: Unique delivery ID for this webhook

Here’s how to verify them securely in TypeScript and Python:

*   TypeScript 
*   Python 

verify-webhook.ts

```
import crypto from 'crypto';

function verifyWebhook(
  body: object,         // Your parsed webhook payload
  signature: string,    // X-Greenflash-Signature header
  timestamp: string,    // X-Greenflash-Timestamp header
  deliveryId: string,   // X-Greenflash-Delivery header
  secret: string        // Your webhook signing secret
): boolean {
  // Convert body to canonical JSON string (no whitespace)
  const bodyString = JSON.stringify(body);

  // Hash the body
  const bodyHash = crypto
    .createHmac('sha256', secret)
    .update(bodyString)
    .digest('hex');

  // Reconstruct the signed string
  const canonical = `${timestamp}.${deliveryId}.${bodyHash}`;

  // Compute expected signature
  const digest = crypto
    .createHmac('sha256', secret)
    .update(canonical)
    .digest('hex');

  const expected = `v1=${digest}`;

  // Compare securely (prevents timing attacks)
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expected)
  );
}

// Example usage
app.post('/webhook', (req, res) => {
  const signature = req.headers['x-greenflash-signature'];
  const timestamp = req.headers['x-greenflash-timestamp'];
  const deliveryId = req.headers['x-greenflash-delivery'];

  const isValid = verifyWebhook(
    req.body,
    signature,
    timestamp,
    deliveryId,
    process.env.WEBHOOK_SECRET
  );

  if (!isValid) {
    return res.status(401).json({ error: 'Invalid signature' });
  }

  // Process webhook...
  res.json({ received: true });
});
```

verify_webhook.py

```
import hmac
import hashlib
import json

def verify_webhook(
    body: dict,           # Your parsed webhook payload
    signature: str,       # X-Greenflash-Signature header
    timestamp: str,       # X-Greenflash-Timestamp header
    delivery_id: str,     # X-Greenflash-Delivery header
    secret: str           # Your webhook signing secret
) -> bool:
    # Convert body to canonical JSON string (no whitespace)
    body_string = json.dumps(body, separators=(',', ':'), sort_keys=False)

    # Hash the body
    body_hash = hmac.new(
        secret.encode(),
        body_string.encode(),
        hashlib.sha256
    ).hexdigest()

    # Reconstruct signed string
    canonical = f"{timestamp}.{delivery_id}.{body_hash}"

    # Compute expected signature
    digest = hmac.new(
        secret.encode(),
        canonical.encode(),
        hashlib.sha256
    ).hexdigest()
    expected = f"v1={digest}"

    # Compare securely (prevents timing attacks)
    return hmac.compare_digest(signature, expected)

# Example usage with Flask
@app.route('/webhook', methods=['POST'])
def webhook():
    signature = request.headers.get('X-Greenflash-Signature')
    timestamp = request.headers.get('X-Greenflash-Timestamp')
    delivery_id = request.headers.get('X-Greenflash-Delivery')

    is_valid = verify_webhook(
        request.json,
        signature,
        timestamp,
        delivery_id,
        os.environ['WEBHOOK_SECRET']
    )

    if not is_valid:
        return {'error': 'Invalid signature'}, 401

    # Process webhook...
    return {'received': True}
```

Always verify webhook signatures before processing the payload. Skipping verification exposes your endpoint to spoofed requests and potential security vulnerabilities.

## [​](https://docs.greenflash.ai/intro/webhooks#test-your-endpoint)

Test your endpoint

Once you’ve set up your webhook endpoint, use the “Test Delivery” button in settings to send a sample payload and verify everything works. You’ll see the response status, headers, and body so you can debug before real events start flowing.
## [​](https://docs.greenflash.ai/intro/webhooks#best-practices)

Best practices

*   **Respond quickly**: Acknowledge webhooks with a `200 OK` immediately, then process events in the background
*   **Monitor failures**: Check your webhook logs in settings to catch and fix delivery issues fast
*   **Validate timestamps**: Reject webhooks older than 5 minutes to prevent replay attacks

## [​](https://docs.greenflash.ai/intro/webhooks#what%E2%80%99s-next)

What’s next?

Now that you’re receiving real-time quality events, you can:
*   Auto-escalate low-sentiment conversations to human support
*   Log quality incidents in your internal monitoring systems
*   Build custom alerting workflows based on PQI drops
*   Trigger automated recovery flows when things go wrong

Webhooks turn passive quality monitoring into active intervention. Use them to catch problems before your users give up.

Was this page helpful?

Yes No

[Previous](https://docs.greenflash.ai/features/slack)[Workflow Integrations Trigger n8n, Zapier, Slack, and other workflows with Greenflash webhooks. Next](https://docs.greenflash.ai/intro/workflow-integrations)

⌘I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Why webhooks matter](https://docs.greenflash.ai/intro/webhooks#why-webhooks-matter)
*   [Available events](https://docs.greenflash.ai/intro/webhooks#available-events)
*   [Conversations](https://docs.greenflash.ai/intro/webhooks#conversations)
*   [Products](https://docs.greenflash.ai/intro/webhooks#products)
*   [Custom Analyses](https://docs.greenflash.ai/intro/webhooks#custom-analyses)
*   [Set up your webhook endpoint](https://docs.greenflash.ai/intro/webhooks#set-up-your-webhook-endpoint)
*   [Verify webhook signatures](https://docs.greenflash.ai/intro/webhooks#verify-webhook-signatures)
*   [Test your endpoint](https://docs.greenflash.ai/intro/webhooks#test-your-endpoint)
*   [Best practices](https://docs.greenflash.ai/intro/webhooks#best-practices)
*   [What’s next?](https://docs.greenflash.ai/intro/webhooks#what%E2%80%99s-next)