# Reading · standard v4 · 46bebe0

Read all 8 connected conversations with the model reader on 2026-12-04T14:02:01.234Z.
3 of 8 read outside the standard. Every conversation connected this pass was read; nothing is sampled.

## Criterion rates
- left-unanswered: fired on 2 of 8 conversations read
- from-correction-0158: fired on 1 of 8 conversations read
- asked-again: fired on 0 of 8 conversations read

## Knowledge base against practice
- cancellation-windows-by-product: diverges — The handler applied a 30-minute cancellation cutoff, while the article says physical orders cancel free until the warehouse pick.
- carrier-exceptions: diverges — In 48455 the handler closed out with vague monitoring and no trace or answer date, contrary to the article's requirement, while 48310 gave a date.
- returns-and-refunds-policy: diverges — The second handler promised a same-night refund, contradicting the policy's 5-to-7-business-day window after warehouse scan, while the first handler correctly named the label fee upfront.
- verifying-identity-before-account-changes: diverges — The handler changed the account email without confirming any identifier on file, skipping both the order-number/postcode and email verification required by the article.
- when-the-agent-must-say-it-is-the-agent: matches — In 48402 the agent plainly identified itself as the support agent and offered a human, as the article requires.
- x2-charger-compatibility: matches — The agent told the customer the old charger works with the X2 at slower speed and no purchase is needed, exactly as the article states.

## Version map
v4 · 46bebe0e3f699b2868630bf750c7e1a91554b791 · read at 2026-12-04T14:02:01.234Z

Method: engine v0. The reader is the model reader (Claude, criteria and transcript in, score and spans out).
This branch is maintained by Haven and needs no approval: it is derived data, and main stays human-only.
