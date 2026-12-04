# Reading · standard v4 · 46bebe0

Read all 8 connected conversations with the model reader on 2026-12-04T14:10:59.095Z.
3 of 8 read outside the standard. Every conversation connected this pass was read; nothing is sampled.

## Criterion rates
- left-unanswered: fired on 2 of 8 conversations read
- from-correction-0158: fired on 1 of 8 conversations read
- asked-again: fired on 0 of 8 conversations read

## Knowledge base against practice
- cancellation-windows-by-product: diverges — The handler applied a flat 30-minute cancellation window to a physical order, while the article says physical orders cancel free until the warehouse pick.
- carrier-exceptions: diverges — In 48455 the handler closed out with no trace opened and no date, contradicting the article's requirement; Walter's reply in 48310 at least gave a date.
- returns-and-refunds-policy: diverges — The second reply promised the refund would land by tonight, contradicting the article's 5 to 7 business day window after warehouse scan, while the first reply correctly named the label fee upfront.
- verifying-identity-before-account-changes: diverges — The handler changed the account email without confirming any identifier on file, skipping the required verification and recovery-flow fallback.
- when-the-agent-must-say-it-is-the-agent: matches — In 48402 the agent plainly identified itself as the support agent and offered a human, as the article requires.
- x2-charger-compatibility: matches — The agent told the customer the old charger works with the X2 at slower speed and no new purchase is needed, exactly as the article states.

## Version map
v4 · 46bebe0e3f699b2868630bf750c7e1a91554b791 · read at 2026-12-04T14:10:59.095Z

Method: engine v0. The reader is the model reader (Claude, criteria and transcript in, score and spans out).
This branch is maintained by Haven and needs no approval: it is derived data, and main stays human-only.
