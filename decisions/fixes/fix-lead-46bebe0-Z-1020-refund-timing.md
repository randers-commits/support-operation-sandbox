# Fix · fix-lead-46bebe0-Z-1020-refund-timing

Drafted at 2026-12-16T10:01:32.718Z from lead lead-46bebe0-Z-1020-refund-timing: a guidance fix for refund-timing (refunds-and-returns).

Shipped as proposal PR 11: https://github.com/randers-commits/support-operation-sandbox/pull/11

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "fix",
  "id": "fix-lead-46bebe0-Z-1020-refund-timing",
  "fix": {
    "slug": "fix-lead-46bebe0-Z-1020-refund-timing",
    "leadId": "lead-46bebe0-Z-1020-refund-timing",
    "blames": "guidance",
    "targetSlug": "refund-timing",
    "article": "Refund timing, the inside view",
    "work": "refunds-and-returns",
    "summary": "Refund timing now says up to 10 business days from the scan, matching the processor since November.",
    "segments": [
      {
        "current": "# The refund clock starts at the warehouse scan, and we never promise a date we do not control.\n\nA refund is issued to the original payment method ",
        "revised": "# The refund clock starts at the warehouse scan, and we never promise a date we do not control.\n\nA refund is issued to the original payment method "
      },
      {
        "current": "5 to 7 business days\nafter our warehouse scans the returned item.",
        "revised": "up to 10 business days\nafter our warehouse scans the returned item.",
        "why": "The processor has settled refunds in up to 10 business days since November; 5 to 7 sets a date we miss."
      },
      {
        "current": " The scan is the start of\nthe clock; the courier handing it over, the customer posting it, and\nthe order of events inside the warehouse are not.\n\nWhat we say, exactly:\n\n- Before the scan: \"the refund window starts when our warehouse scans\n  your return; from the scan it is ",
        "revised": " The scan is the start of\nthe clock; the courier handing it over, the customer posting it, and\nthe order of events inside the warehouse are not.\n\nWhat we say, exactly:\n\n- Before the scan: \"the refund window starts when our warehouse scans\n  your return; from the scan it is "
      },
      {
        "current": "5 to 7 business days.\"",
        "revised": "up to 10 business days.\"",
        "why": "Same corrected figure in the words we actually say before the scan."
      },
      {
        "current": " Give the\n  scan state if asked — we can see whether it happened.\n- After the scan: \"your return was scanned on <day>; the refund lands\n  within ",
        "revised": " Give the\n  scan state if asked — we can see whether it happened.\n- After the scan: \"your return was scanned on <day>; the refund lands\n  within "
      },
      {
        "current": "5 to 7 business days",
        "revised": "10 business days",
        "why": "The post-scan quote must name the same window the processor actually settles in."
      },
      {
        "current": " of that, so by <day>.\" Count business\n  days, name the day.\n- Never a bare \"tomorrow\", \"by morning\", or any date not computed from\n  the scan. A promised date we do not control is the single most common\n  cause of a second contact in this work.\n\nPast ",
        "revised": " of that, so by <day>.\" Count business\n  days, name the day.\n- Never a bare \"tomorrow\", \"by morning\", or any date not computed from\n  the scan. A promised date we do not control is the single most common\n  cause of a second contact in this work.\n\nPast "
      },
      {
        "current": "day 7",
        "revised": "day 10",
        "why": "Escalation starts past day 10 from the scan, matching the exceptions guidance."
      },
      {
        "current": ", with the scan confirmed: do not restart the window. Hand\nthe case to payments with the order number and scan date, and tell the\ncustomer the named day payments gives back. See\nguidance/refund-exceptions.md for card problems and fee questions.",
        "revised": ", with the scan confirmed: do not restart the window. Hand\nthe case to payments with the order number and scan date, and tell the\ncustomer the named day payments gives back. See\nguidance/refund-exceptions.md for card problems and fee questions."
      }
    ],
    "draftedAt": "2026-12-16T10:01:32.718Z",
    "sha": "46bebe0e3f699b2868630bf750c7e1a91554b791",
    "version": 4,
    "pr": {
      "number": 11,
      "url": "https://github.com/randers-commits/support-operation-sandbox/pull/11"
    }
  }
}
```
