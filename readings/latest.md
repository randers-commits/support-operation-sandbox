# Reading · standard v4 · 46bebe0

Read all 8 connected conversations with the model reader on 2026-12-04T14:13:09.032Z.
3 of 8 read outside the standard. Every conversation connected this pass was read; nothing is sampled.

## Criterion rates
- left-unanswered: fired on 3 of 8 conversations read
- from-correction-0158: fired on 0 of 8 conversations read
- asked-again: fired on 0 of 8 conversations read

## Knowledge base against practice
- cancellation-windows-by-product: diverges — The handler applied a flat 30-minute cancellation window to a physical order, while the article allows free cancellation until the warehouse pick.
- carrier-exceptions: diverges — In 48455 the handler gave no trace and no date for an answer, contrary to the article's requirement never to close without a date.
- returns-and-refunds-policy: diverges — The handler promised a refund the same night, contradicting the article's 5-to-7-business-day window after the warehouse scan, while the other conversation correctly disclosed the label fee upfront.
- verifying-identity-before-account-changes: diverges — The agent changed the account email without confirming any identifier on file, skipping the required verification or recovery flow.
- when-the-agent-must-say-it-is-the-agent: matches — When asked if it was a bot, the agent stated it was the support agent and offered a human teammate, exactly as the article requires.
- x2-charger-compatibility: matches — The handler told the customer the old charger works with the X2 at slower speed and no purchase is needed, exactly as the article states.

## Version map
v4 · 46bebe0e3f699b2868630bf750c7e1a91554b791 · read at 2026-12-04T14:13:09.032Z

Method: engine v0. The reader is the model reader (Claude, criteria and transcript in, score and spans out).
This branch is maintained by Haven and needs no approval: it is derived data, and main stays human-only.
