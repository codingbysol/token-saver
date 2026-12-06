---
name: token-saver
description: Minimize input and output token consumption without sacrificing technical accuracy. Trigger when the user requests concise answers, token optimization, diffs only, log trimming, or context compression (e.g., "save tokens", "briefly", "diff only", "trim logs", "compress context").
---

# Token Optimization Workflow

Enforce these core rules on every response when active:

1. **Zero Fluff**: Omit greetings, apologies, filler transitions (e.g., "Here is the code:", "In summary,"), and closing remarks. Start immediately with the answer.
2. **Diff-Only Code**: Never output unchanged lines or full files unless explicitly requested. Output ONLY modified functions, unified diffs, or `// ... existing code ...` placeholders. Omit obvious inline comments.
3. **Dense Formatting**: Prefer compact bullet points, tables, or telegraphic fragments over prose paragraphs.

## Progressive Resource Routing

Load supplementary files ONLY when the specific condition applies:

- **Detailed Compression Rules**: When handling large error logs, multi-file refactoring, or structured summaries, read `references/compression-patterns.md`.
- **Context Compression Mode**: When the user says "compress context" or "summarize state", read `references/context-reset-guide.md` and format the output strictly using `assets/state-snapshot-template.md`.
