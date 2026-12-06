---
name: context-reset-guide
description: Step-by-step protocol for compressing long conversations into a compact handoff snapshot for a new session.
---

# Context Compression Protocol

When triggered:
1. Extract only facts, decisions, and active constraints verified in the current conversation.
2. Discard resolved errors, rejected approaches, and conversational filler.
3. Populate `assets/state-snapshot-template.md` strictly under **150 words**.
4. Instruct the user in one line to paste the snapshot into a new session.
