# Fix · fix-lead-46bebe0-Z-1012-cancelling-an-order

Drafted at 2026-12-15T14:06:54.614Z from lead lead-46bebe0-Z-1012-cancelling-an-order: a article fix for cancelling-an-order (cancellations).

Publication confirmed by its owner; the proof clock started at 2026-12-15T14:08:10.831Z.

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "fix",
  "id": "fix-lead-46bebe0-Z-1012-cancelling-an-order",
  "fix": {
    "slug": "fix-lead-46bebe0-Z-1012-cancelling-an-order",
    "leadId": "lead-46bebe0-Z-1012-cancelling-an-order",
    "blames": "article",
    "targetSlug": "cancelling-an-order",
    "article": "Cancelling an order",
    "work": "cancellations",
    "summary": "The article now states the real cancellation states for standard and custom orders, and what a declined cancellation must include.",
    "segments": [
      {
        "current": "You can cancel an order from your account page as long as it has not shipped.",
        "revised": "You can cancel a standard order from your account page until the warehouse picks it — your account page shows \"preparing shipment\" from that moment. Before then, cancellation is immediate and we ask no questions.\n\nCustom orders can be cancelled until production starts, which is usually within 24 hours of ordering. The order page shows \"in production\" from that moment.\n\nThere is no 30-minute window, no same-hour cutoff, and no rule that is not visible on the order page. If the state is unclear, check the order rather than assume a time limit.",
        "why": "The old wording left the window undefined, which allowed an invented 30-minute cutoff. The states are now named as they appear on the order page, and custom orders are covered."
      },
      {
        "current": " Once an order ships, you can return it after delivery instead.",
        "revised": " Once the order has passed that point, the path is a return after delivery. If a cancellation cannot be accepted, we tell you the return path, its fees, and its timing — \"the window has passed\" on its own is not a complete answer.",
        "why": "The cause was that a declined cancellation left the customer with nothing; the article now requires the return path, fees, and timing."
      }
    ],
    "draftedAt": "2026-12-15T14:06:54.614Z",
    "sha": "46bebe0e3f699b2868630bf750c7e1a91554b791",
    "version": 4,
    "detected": {
      "at": "2026-12-15T14:08:10.831Z",
      "bodyHash": "2c49ccb0",
      "matchesRevised": true
    },
    "publishedAt": "2026-12-15T14:08:10.831Z"
  }
}
```
