# Fix · fix-lead-46bebe0-Z-1019-returns-and-refunds

Drafted at 2026-12-18T10:54:50.508Z from lead lead-46bebe0-Z-1019-returns-and-refunds: a article fix for returns-and-refunds (refunds-and-returns).

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "fix",
  "id": "fix-lead-46bebe0-Z-1019-returns-and-refunds",
  "fix": {
    "slug": "fix-lead-46bebe0-Z-1019-returns-and-refunds",
    "leadId": "lead-46bebe0-Z-1019-returns-and-refunds",
    "blames": "article",
    "targetSlug": "returns-and-refunds",
    "article": "Returns and refunds",
    "work": "refunds-and-returns",
    "summary": "The refund window in the article becomes the real 10 business days from the warehouse scan.",
    "segments": [
      {
        "current": "You can return any order within 30 days of delivery. Start the return from your account page, print the label, and bring the parcel to any drop-off point. ",
        "revised": "You can return any order within 30 days of delivery. Start the return from your account page, print the label, and bring the parcel to any drop-off point. "
      },
      {
        "current": "Your refund is issued to the original payment method 5 to 7 business days after our warehouse scans the return.",
        "revised": "Your refund is issued to the original payment method up to 10 business days after our warehouse scans the return. The scan is what starts the clock — not the day you posted it or the day the courier collected it. If the refund is still missing after day 10 from the scan, contact us: we hand the case to our payments team with your order number and scan date, and we give you back the day they name.",
        "why": "The old 5-to-7-day figure contradicted the current 10-business-day window and led a handler to call a late refund on time. It now matches the policy and names what happens past day 10."
      },
      {
        "current": "\n\n\n\nIf that card is expired or closed, you do not need to contact your bank. The card issuer bounces the refund back to us, which takes up to 10 further business days, and we then re-issue the money by bank transfer. Your transfer details go through your account page — never send them in a chat or email.",
        "revised": "\n\n\n\nIf that card is expired or closed, you do not need to contact your bank. The card issuer bounces the refund back to us, which takes up to 10 further business days, and we then re-issue the money by bank transfer. Your transfer details go through your account page — never send them in a chat or email."
      }
    ],
    "draftedAt": "2026-12-18T10:54:50.508Z",
    "sha": "46bebe0e3f699b2868630bf750c7e1a91554b791",
    "version": 4
  }
}
```
