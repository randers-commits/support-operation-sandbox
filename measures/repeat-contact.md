---
measure: repeat-contact
owner: maeveb
scope: per-work
window_days: 14
include_reopens: true
---
# A customer coming back about the same work, after we called it solved, counts once.

A conversation counts as a repeat contact when the same requester opens
a conversation in the same work group within 14 days of a solved
conversation, or reopens the solved conversation.

The fix effect is the repeat-contact rate for the work group after the
fix timestamp against the rate before it, both pinned to this measure's
version.

What this measure cannot observe, stated wherever it is shown: contacts
that happen outside the connected helpdesk.
