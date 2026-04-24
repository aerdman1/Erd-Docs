---
title: Greenflash Docs
hidden: false
deprecated: false
---

# Greenflash Docs

[Skip to main content](https://docs.greenflash.ai/intro/quickstart#content-area)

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

Quickstart

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Guides](https://docs.greenflash.ai/intro/quickstart)[API Reference](https://docs.greenflash.ai/api-reference/interactions/capture-interactions-and-messages)[SDKs](https://docs.greenflash.ai/sdks/typescript)[Agent Prompts](https://docs.greenflash.ai/prompts/sdk-integration-python)[Changelog](https://docs.greenflash.ai/changelog)

[Getting Started](https://docs.greenflash.ai/intro/quickstart)

# Quickstart

Get started with Greenflash in 10 minutes or less.

Let’s get you up and running with Greenflash. By the end of this guide, you’ll have conversations flowing into your dashboard and be ready to start understanding how your users interact with your AI products.
## [​](https://docs.greenflash.ai/intro/quickstart#create-your-account)

Create your account

First things first:

Get started with Greenflash in minutes. Set up your first product and start capturing conversations.

[Get started](https://www.greenflash.ai/sign-up)

Once you’ve signed up and created an organization, you’ll land on your dashboard. That’s home base.
## [​](https://docs.greenflash.ai/intro/quickstart#add-your-first-product)

Add your first Product

In Greenflash, **Products** are how you organize everything. Think of them as containers for the AI features you want to track—whether that’s a chatbot, an AI agent, an embedded copilot, or an internal tool.To create one:
1.   Click `Create Product` on your dashboard (or find it in the `Products` page in the sidebar)
2.   Fill in the details and add any collaborators
3.   Hit `Create`

You’ll see a **Product ID** on the next screen. This is what ties your conversations and ratings to this Product. Save it somewhere handy, or just come back here later—it’s not going anywhere.

Already been invited to an existing organization? Ask the owner to add you to the Product you’ll be working with.

### [​](https://docs.greenflash.ai/intro/quickstart#keep-dev-and-prod-separate)

Keep dev and prod separate

We recommend creating separate Products for development and production. This way you can test your integration freely without muddying your real data.
## [​](https://docs.greenflash.ai/intro/quickstart#integrate-greenflash)

Integrate Greenflash

**Using Claude Code or another Skills-compatible agent?** Skip the manual setup — the [Greenflash agent skill](https://docs.greenflash.ai/features/agent-skill) can handle the entire integration for you. Run `/greenflash-onboard` and it will install the SDK, create the client, and wire up conversation logging in your codebase automatically.

### [​](https://docs.greenflash.ai/intro/quickstart#api-keys)

API keys

Greenflash uses API keys for authentication. You’ll pass yours in the `Authorization` header as a Bearer token.Head to the `API Keys` page in the sidebar to create one. Once you have it, add it to your environment:

```
GREENFLASH_API_KEY=your_api_key_here
```

Our SDKs look for this exact name by default. If you’d rather use a different name, no problem—just pass the key explicitly when initializing.

### [​](https://docs.greenflash.ai/intro/quickstart#installing-the-sdk)

Installing the SDK

We have SDKs for Python and backend JavaScript/TypeScript (Node.js, Bun, Deno—take your pick).

install_typescript.sh

```
pnpm install greenflash
```

install_python.sh

```
pip install --pre greenflash
```

### [​](https://docs.greenflash.ai/intro/quickstart#initializing-the-sdk)

Initializing the SDK

Here’s how to get the client ready. If you’ve set `GREENFLASH_API_KEY` in your environment, the SDKs will pick it up automatically.

init-greenflash.ts

init_async_greenflash.py

init_sync_greenflash.py

```
import Greenflash from 'greenflash';

const client = new Greenflash({
  apiKey: process.env['GREENFLASH_API_KEY'], // This is the default and can be omitted
});
```

**Python users:** For better performance, consider installing the aiohttp version:

install_aiohttp.sh

```
pip install greenflash[aiohttp]
```

See the [Python SDK documentation](https://github.com/greenflash-ai/python?tab=readme-ov-file#with-aiohttp) for more details.
### [​](https://docs.greenflash.ai/intro/quickstart#using-the-api-directly)

Using the API directly

Prefer raw HTTP? All the same functionality is available at `https://www.greenflash.ai/api/v1`. The SDKs are just wrappers around these endpoints.
## [​](https://docs.greenflash.ai/intro/quickstart#sending-data-to-greenflash)

Sending data to Greenflash

Now for the fun part—actually sending data. Here’s what you can log:
*   **Messages and conversations** between users and your AI
*   **User profiles** so you can track individuals over time
*   **Organizations** to group users together
*   **Ratings** when users give feedback
*   **Business events** to tie conversations to real outcomes

### [​](https://docs.greenflash.ai/intro/quickstart#messages-and-conversations)

Messages and conversations

This is the core of Greenflash. The `/messages` endpoint lets you log what your users and AI are saying to each other.

Both the TypeScript and Python SDKs support async requests. **Use them.** You don’t want to block your main thread waiting for logging calls to complete—your users are waiting for their AI response.

You can send messages one at a time as they happen, or batch up a whole conversation in a single request. Whatever fits your architecture.

**Conversation identifiers:** Use `externalConversationId` with your own IDs (recommended for most integrations). Greenflash returns a `conversationId` in the response—you can use either for subsequent requests. Always include `productId` when starting a new conversation.

#### [​](https://docs.greenflash.ai/intro/quickstart#simple-chat-messages)

Simple chat messages

For straightforward chat apps, just use the `role` field to mark who said what: `user`, `assistant`, or `system`.

simple-messages-sdk.ts

simple_messages_sdk.py

simple-messages-api.ts

simple_messages_api.py

simple-messages-api.sh

```
const params = {
  externalUserId: 'YOUR_USER_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',
  productId: 'YOUR_PRODUCT_ID',
  model: 'gpt-4-turbo',  // Optional: track which AI model was used
  messages: [
    { role: 'user', content: 'What is the weather like today?' },
    { role: 'assistant', content: 'I can help you check the weather. What city are you in?' }
  ],
};

// not recommended to await the response if it would block your LLM's response to the user
client.messages.create(params);
```

**About billing:** Message `content` counts toward your token limit at the full rate. System prompts and template variables count at 50%. All other data (tool calls, agentic messages, etc.) does not count.

#### [​](https://docs.greenflash.ai/intro/quickstart#agentic-workflows)

Agentic workflows

Building something more sophisticated? AI agents with tool use, chain-of-thought reasoning, or complex message threading? The `messageType` field gives you fine-grained control.

agentic-messages-api.ts

agentic_messages_api.py

agentic-messages-api.sh

```
const apiKey = process.env.GREENFLASH_API_KEY;

const agenticData = {
  productId: 'YOUR_PRODUCT_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',
  externalUserId: 'YOUR_USER_ID',
  messages: [
    {
      messageType: 'user_message',
      content: 'What is the weather in San Francisco?',
      externalMessageId: 'user_msg_1'
    },
    {
      messageType: 'thought',
      content: 'I need to call the weather API to get current conditions for San Francisco.',
      parentExternalMessageId: 'user_msg_1'
    },
    {
      messageType: 'tool_call',
      toolName: 'get_weather',
      input: { 'city': 'San Francisco', 'units': 'fahrenheit' },
      content: 'Calling weather API for San Francisco',
      externalMessageId: 'tool_call_1'
    },
    {
      messageType: 'observation',
      output: { 'temperature': 68, 'condition': 'sunny', 'humidity': 65 },
      content: 'Weather data retrieved successfully',
      parentExternalMessageId: 'tool_call_1'
    },
    {
      messageType: 'final_response',
      content: 'The weather in San Francisco is currently 68°F and sunny with 65% humidity.',
      context: 'Retrieved from weather API at 2024-01-15T10:30:00Z'
    }
  ]
}

const response = fetch('https://www.greenflash.ai/api/v1/messages', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${apiKey}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify(agenticData)
});
```

Here’s what’s happening in that example:
*   **Message Types**: Different `messageType` values let you distinguish thoughts, tool calls, observations, and final responses
*   **Tool Integration**: Track what tools your agent called with `toolName`, `input`, and `output`
*   **Message Threading**: Use `parentExternalMessageId` to show how messages relate to each other
*   **Context Tracking**: Add extra context about where data came from or when things happened
*   **External IDs**: Your own identifiers for referencing specific messages later

Check out the full [messages API reference](https://docs.greenflash.ai/api-reference/log-conversations-and-messages) for everything you can do—system prompts, metadata, custom timestamps, and more.

**Handling high volume?** Both `/messages` and `/events` support sampling via `sampleRate` (0-1) and `forceSample`. Log a percentage of requests to control costs while ensuring critical data always gets through. See the [Sampling documentation](https://docs.greenflash.ai/features/sampling) for details.

#### [​](https://docs.greenflash.ai/intro/quickstart#automatic-message-de-duplication)

Automatic message de-duplication

If you include `externalMessageId` on your messages, Greenflash automatically de-duplicates them within a conversation. This means you can safely resend a batch of messages with new messages appended to the end — previously ingested messages will be skipped and only new ones will be inserted and analyzed.This is useful when you’re sending an entire conversation history on each request rather than just the latest turn. Each message in the response includes a `status` field (`"created"` or `"deduplicated"`) so you know exactly what happened.

```
// First request: sends 2 messages
{
  "messages": [
    { "externalMessageId": "msg-1", "role": "user", "content": "Hello" },
    { "externalMessageId": "msg-2", "role": "assistant", "content": "Hi!" }
  ]
}

// Second request: resends the same 2 + adds 1 new
{
  "messages": [
    { "externalMessageId": "msg-1", "role": "user", "content": "Hello" },       // deduplicated
    { "externalMessageId": "msg-2", "role": "assistant", "content": "Hi!" },     // deduplicated
    { "externalMessageId": "msg-3", "role": "user", "content": "How are you?" }  // created
  ]
}
```

Messages without `externalMessageId` are always inserted — de-duplication only applies when an external ID is provided.

### [​](https://docs.greenflash.ai/intro/quickstart#identifying-users)

Identifying users

When someone logs into your product, call the `/users` endpoint with a stable identifier. This lets Greenflash connect all their conversations over time.

Privacy-conscious? Hash the user ID before sending it. What matters is consistency—the same user should always have the same ID.

Only `externalUserId` is required, but the more you send (name, email, etc.), the easier it’ll be to find specific users in the dashboard.You can also link users to organizations by passing `externalOrganizationId`. If that org doesn’t exist yet, we’ll create it automatically.

users-sdk.ts

users_sdk.py

users-api.ts

users_api.py

users.sh

```
const params = {
  externalUserId: 'YOUR_USER_ID',  // required
  externalOrganizationId: 'YOUR_ORGANIZATION_ID',  // optional
  name: 'John Doe',
  email: 'john.doe@example.com',
  phone: '123-456-7890',
  properties: {
    'custom_field': 'custom_value'
  }
};

client.users.create(params);
```

See the full [users API reference](https://docs.greenflash.ai/api-reference/create-or-update-a-user-profile) for all the fields you can send.
### [​](https://docs.greenflash.ai/intro/quickstart#identifying-organizations)

Identifying organizations

Want to group users by company or team? The `/organizations` endpoint has you covered.

You can also create organizations implicitly by passing `externalOrganizationId` when creating users. If the org doesn’t exist, it gets created automatically.

Just `externalOrganizationId` is required. Throw anything else you want into `properties`.

organizations-sdk.ts

organizations_sdk.py

organizations-api.ts

organizations_api.py

organizations.sh

```
const params = {
  externalOrganizationId: 'YOUR_ORGANIZATION_ID',  // required
  properties: {
    'custom_field': 'custom_value'
  }
};

client.organizations.create(params);
```

See the full [organizations API reference](https://docs.greenflash.ai/api-reference/create-or-update-an-organization) for more options.
### [​](https://docs.greenflash.ai/intro/quickstart#ratings)

Ratings

When users give feedback—thumbs up, star ratings, whatever you’re collecting—send it to the `/ratings` endpoint. You can rate a specific message or an entire conversation.

ratings-sdk.ts

ratings_sdk.py

ratings.js

ratings.py

ratings.sh

```
const params = {
  externalConversationId: 'YOUR_CONVERSATION_ID',
  rating: 4,
  ratingMin: 1,
  ratingMax: 5,
  feedback: 'Very helpful response!'  // optional
};

client.ratings.create(params);
```

See the full [ratings API reference](https://docs.greenflash.ai/api-reference/log-conversation-or-message-ratings) for all the ways you can capture feedback.
### [​](https://docs.greenflash.ai/intro/quickstart#business-events)

Business events

This is where things get interesting. The `/events` endpoint lets you tie conversations to real business outcomes—purchases, signups, feature adoption, whatever matters to you.Did a user convert after chatting with your AI? Log it. Now you can actually measure ROI.

events-sdk.ts

events_sdk.py

events.js

events.py

events.sh

```
const params = {
  eventType: 'purchase',
  productId: 'YOUR_PRODUCT_ID',
  externalUserId: 'YOUR_USER_ID',
  externalConversationId: 'YOUR_CONVERSATION_ID',  // optional
  influence: 'positive',  // optional: 'positive', 'negative', or 'neutral'
  value: '99.99',
  valueType: 'currency',
  properties: {  // optional
    'product_name': 'Premium Plan',
    'subscription_length': '12 months'
  }
};

client.events.create(params);
```

See the full [events API reference](https://docs.greenflash.ai/api-reference/log-business-conversion-events) for all the ways you can track business outcomes.

Was this page helpful?

Yes No

[AI Product Analysis Deep, multi-layered analysis of every conversation to understand quality, safety, and user behavior. Next](https://docs.greenflash.ai/intro/ai-product-analysis)

Ctrl+I

[Powered by This documentation is built and hosted on Mintlify, a developer documentation platform](https://www.mintlify.com/?utm_campaign=poweredBy&utm_medium=referral&utm_source=greenflash)

On this page

*   [Create your account](https://docs.greenflash.ai/intro/quickstart#create-your-account)
*   [Add your first Product](https://docs.greenflash.ai/intro/quickstart#add-your-first-product)
*   [Keep dev and prod separate](https://docs.greenflash.ai/intro/quickstart#keep-dev-and-prod-separate)
*   [Integrate Greenflash](https://docs.greenflash.ai/intro/quickstart#integrate-greenflash)
*   [API keys](https://docs.greenflash.ai/intro/quickstart#api-keys)
*   [Installing the SDK](https://docs.greenflash.ai/intro/quickstart#installing-the-sdk)
*   [Initializing the SDK](https://docs.greenflash.ai/intro/quickstart#initializing-the-sdk)
*   [Using the API directly](https://docs.greenflash.ai/intro/quickstart#using-the-api-directly)
*   [Sending data to Greenflash](https://docs.greenflash.ai/intro/quickstart#sending-data-to-greenflash)
*   [Messages and conversations](https://docs.greenflash.ai/intro/quickstart#messages-and-conversations)
*   [Simple chat messages](https://docs.greenflash.ai/intro/quickstart#simple-chat-messages)
*   [Agentic workflows](https://docs.greenflash.ai/intro/quickstart#agentic-workflows)
*   [Automatic message de-duplication](https://docs.greenflash.ai/intro/quickstart#automatic-message-de-duplication)
*   [Identifying users](https://docs.greenflash.ai/intro/quickstart#identifying-users)
*   [Identifying organizations](https://docs.greenflash.ai/intro/quickstart#identifying-organizations)
*   [Ratings](https://docs.greenflash.ai/intro/quickstart#ratings)
*   [Business events](https://docs.greenflash.ai/intro/quickstart#business-events)