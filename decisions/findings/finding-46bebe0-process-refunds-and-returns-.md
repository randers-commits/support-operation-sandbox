# Finding decision · finding-46bebe0-process-refunds-and-returns-

Confirmed at 2026-12-16T16:54:07.930Z: drafted ticket "Wrong item shipped by warehouse is generating support contacts outside support's control".

Action marked taken at 2026-12-16T16:54:37.664Z; baseline 2 of 12 repeat contacts.

This file is written by Haven when a named person decides; the
platform store is only a cache of it. Haven maintains this branch
and main stays human-only.

```json haven-decision
{
  "kind": "finding",
  "id": "finding-46bebe0-process-refunds-and-returns-",
  "decision": {
    "confirm": true,
    "at": "2026-12-16T16:54:07.930Z",
    "artifact": {
      "kind": "ticket",
      "title": "Wrong item shipped by warehouse is generating support contacts outside support's control",
      "body": "## Story\n\nTwo of the twelve refunds-and-returns subjects in this pass were opened because the warehouse shipped something other than what was ordered. Both conversations read clean: the handling was correct, and the contact exists only because of the fulfilment error upstream.\n\nEvidence:\n\n- Z-1024 (Walter B.): “Wrong colour shelving delivered again”\n- Z-1023 (the agent): “Received a desk lamp, ordered a desk”\n\nThe word “again” in Z-1024 is the part worth passing on — it is the customer's word, not a confirmed repeat on our side, but it is the reason this is being written up rather than logged and closed.\n\nGuidance already covers what support does with these. Under \"Refund exceptions, permissions, and escalation\": the 6.95 return label fee \"is always waived when the return is our error: a faulty item, the wrong item shipped, or a delivery we could not complete,\" and the waiver must be said \"before the label is sent, never after the refund surprises someone.\" Both tickets fall squarely inside that exception. The gap is not in how support answers; it is that the contact is created before support is reachable.\n\nThis ticket is a hand-off to fulfilment. Nothing here changes refund handling, timing, or permissions.\n\n## What done looks like\n\n- Z-1024 and Z-1023 are passed to fulfilment with order numbers and the item ordered versus the item received for each.\n- Fulfilment confirms, in writing on this ticket, whether the two orders share a pick location, SKU pair, or shift.\n- Wrong-item-shipped is tagged distinctly in the refunds-and-returns queue, so the next pass can count it rather than re-read subjects by hand.\n- Both conversations are checked against the exception rule: the 6.95 fee was waived and the waiver was stated before the label went out. If either was stated late, that is noted here, not corrected silently.\n- The count is re-taken over a full pass rather than this sample of twelve before any process change is proposed.\n\n## How it will be measured\n\nRepeat contacts per wrong-item order: the number of conversations opened by the same customer against the same order after the first wrong-item contact, divided by wrong-item orders in the period. Counted from the tagged queue once tagging is in place. Baseline is unknown today — two subjects out of twelve in one pass is not a rate, and the first measurement establishes the starting number rather than confirming an improvement.\n\nSecond figure, reported alongside and not blended in: wrong-item contacts as a share of refunds-and-returns subjects per pass."
    },
    "baseline": {
      "kind": "repeat",
      "repeats": 2,
      "of": 12
    },
    "actionAt": "2026-12-16T16:54:37.664Z"
  }
}
```
