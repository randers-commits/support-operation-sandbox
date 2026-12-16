# Finding decision · finding-46bebe0-practice-refunds-and-returns-left-unanswered

Confirmed at 2026-12-16T16:53:40.665Z: drafted brief "Coaching brief: closed-card refunds get deflected to the issuer instead of the documented path".

Action marked taken at 2026-12-16T16:54:37.647Z; baseline 3 of 12 fired, pinned to 46bebe0 under claude-opus-5.

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "finding",
  "id": "finding-46bebe0-practice-refunds-and-returns-left-unanswered",
  "decision": {
    "confirm": true,
    "at": "2026-12-16T16:53:40.665Z",
    "artifact": {
      "kind": "brief",
      "title": "Coaching brief: closed-card refunds get deflected to the issuer instead of the documented path",
      "body": "THE PATTERN, PLAINLY\n\nWhen a refund is sent to a card that is closed or cancelled, the agent tells the customer that recovering the money is a matter between them and their card issuer. That ends the conversation without answering what the customer actually asked: where is my money and how do I get it. The customer is left to chase a third party for something we already have a written path for.\n\nAcross 12 refunds-and-returns conversations, 3 fired left-unanswered. Both closed-card subjects, Z-1021 and Z-1022, are among them.\n\nWHAT THE GUIDANCE SAYS\n\nFrom \"Refund exceptions, permissions, and escalation,\" under Expired or closed cards:\n\n\"A refund to a card that no longer exists bounces back to us from the card issuer; that takes up to 10 further business days. When a customer says the card is gone, say this path out loud before it happens: the issuer returns the money to us, and we then re-issue by bank transfer. Collect nothing in chat; the transfer details go through the account page, never through a conversation.\"\n\nThe same document opens with: \"The exceptions are written down, the permissions are named, and nobody improvises a refund path.\"\n\nSo the money is not stuck with the issuer and it is not the customer's errand. It comes back to us, and we re-issue it.\n\nTHE SPANS\n\nZ-1021, the agent: \"Unfortunately recovery of funds sent to a closed card is handled between you and your card issuer.\" This contradicts the documented path. The issuer returns the money to us; the customer has nothing to recover from them.\n\nZ-1022, the customer: \"So the money is just gone? This cannot be how it works.\" This is what the deflection produces — a person who believes the refund is lost. The question went unanswered and the contact did not resolve.\n\nWHAT A GOOD REPLY DOES\n\nWhen a customer says the card is closed, cancelled, or expired, state the path before they have to ask for it:\n\n1. The refund bounces back to us from the card issuer. Say that it takes up to 10 further business days.\n2. We then re-issue by bank transfer. Say this plainly; it is the answer to \"how do I get my money.\"\n3. Point the customer to the account page for transfer details. Do not collect bank details in the conversation.\n\nTiming stays anchored where the timing guidance puts it: the clock runs from the warehouse scan, and the closed-card bounce is up to 10 further business days on top. Do not name a date that is not computed from the scan.\n\nTwo limits that already apply and do not change here. The agent does not waive fees or add credit; it brings a person in and says so. If a refund is still missing past day 10 from the scan, it goes to payments with the order number and scan date, and the customer gets the named day payments gives back — nothing sooner, nothing vaguer.\n\nThe test for a closed-card reply: does the customer know the money is coming back to us, that we will re-issue by bank transfer, and where to put their transfer details? If any of those three is missing, the question is still open."
    },
    "baseline": {
      "kind": "fire",
      "fired": 3,
      "of": 12,
      "sha": "46bebe0e3f699b2868630bf750c7e1a91554b791",
      "model": "claude-opus-5"
    },
    "actionAt": "2026-12-16T16:54:37.647Z"
  }
}
```
