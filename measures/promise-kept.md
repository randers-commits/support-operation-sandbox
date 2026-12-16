---
measure: promise-kept
owner: priyak
kind: promise-kept
scope: per-work
works: refunds-and-returns
window_days: 14
include_reopens: false
---
# Of the dated promises we made, how many did the thing actually beat?

A promise is a computable date in a handler's message: a named day
("by 9 December", "by Thursday") or a window computable from a stated
anchor ("10 business days from your 28 November scan"). "Shortly" and
"soon" are not promises for this measure; vague dating is the
standard's business to forbid.

A promise is kept or missed only on the customer's own words, in the
same conversation: they say it arrived, or they say the promised day
passed without it. Everything else is unknown and is reported as
unknown — the helpdesk cannot see the payment rails, and silence is
not success. Rates are computed over known outcomes only, and the
known count is always shown beside the rate.

The fix effect is the kept rate for the work group after the fix
timestamp against the rate before it, both pinned to this measure's
version.

What this measure cannot observe, stated wherever it is shown:
outcomes the customer never mentioned, and promises made outside the
connected helpdesk.
