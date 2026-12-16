# Fix · fix-lead-46bebe0-Z-1003-tracking-your-order

Drafted at 2026-12-14T21:32:58.860Z from lead lead-46bebe0-Z-1003-tracking-your-order: a article fix for tracking-your-order (carrier-exceptions).

Publication confirmed by its owner; the proof clock started at 2026-12-14T21:39:28.317Z.

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "fix",
  "id": "fix-lead-46bebe0-Z-1003-tracking-your-order",
  "fix": {
    "slug": "fix-lead-46bebe0-Z-1003-tracking-your-order",
    "leadId": "lead-46bebe0-Z-1003-tracking-your-order",
    "blames": "article",
    "targetSlug": "tracking-your-order",
    "article": "Tracking your order",
    "work": "carrier-exceptions",
    "summary": "The article now says what happens when tracking stalls with no exception flagged: when we open a trace and when you get a date.",
    "segments": [
      {
        "current": "Every order has live tracking from your account page from the moment it leaves our warehouse. If tracking shows a delivery exception, we open a trace with the carrier and come back to you with a named day.",
        "revised": "Every order has live tracking from your account page from the moment it leaves our warehouse. If tracking shows a delivery exception, we open a trace with the carrier and come back to you with a named day."
      },
      {
        "current": "",
        "revised": " Sometimes tracking stays on \"in transit\" without any exception flagged. If there has been no scan for 5 working days, contact us and we open a trace with the carrier on the same day. The carrier has 3 working days to respond, and we come back to you with either a named delivery day or a replacement or refund. Until the trace closes we will not give you an estimated date, because we do not have one.",
        "why": "Adds the missing case of a stalled shipment with no exception, with the waiting period, when a trace opens, and when a date is given, so handlers stop offering vague reassurance."
      }
    ],
    "draftedAt": "2026-12-14T21:32:58.860Z",
    "sha": "46bebe0e3f699b2868630bf750c7e1a91554b791",
    "version": 4,
    "detected": {
      "at": "2026-12-14T21:39:28.317Z",
      "bodyHash": "baa4a609",
      "matchesRevised": true
    },
    "publishedAt": "2026-12-14T21:39:28.317Z"
  }
}
```
