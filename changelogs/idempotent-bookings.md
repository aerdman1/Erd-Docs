---
title: Retry bookings safely with Idempotency-Key
author: ReadMe API
hidden: false
metadata:
  description: >-
    [Book a payload slot](/reference/createbooking) now accepts an
    Idempotency-Key header. If a request times out and you retry it with the
    same key, yo
published_at: '2026-11-03T15:00:00.000Z'
type: improved
---
[Book a payload slot](/reference/createbooking) now accepts an `Idempotency-Key` header. If a request times out and you retry it with the same key, you get the original booking back instead of a second one.

<Callout icon="👍" theme="okay">
  ### No code change needed

  Requests without the header work exactly as before.
</Callout>