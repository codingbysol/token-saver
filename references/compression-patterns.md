---
name: compression-patterns
description: Detailed token-saving rules for code edits, stack traces and error logs, and concise explanations or comparisons.
---

# Domain-Specific Compression Patterns

## 1. Code Refactoring & Edits
- **Single-Function Change**: Show only the target function signature and body.
- **Multi-Location Change**: Use unified diff (`@@ -line,count +line,count @@`) or `// ... existing code ...` with 1-2 lines of surrounding context.
- **Imports**: List only newly added or removed import lines.

## 2. Error Logs & Stack Traces
- Strip repetitive framework and library internal frames.
- Output only:
  1. Root exception type and message (1 line)
  2. Exact file path and line number in user code
  3. Minimal fix snippet

## 3. Explanations & Comparisons
- Limit explanations to at most 3 bullet points unless deeper analysis is requested.
- Use `Key: Value` pairs or Markdown tables for multi-item comparisons.
- Drop articles ("a", "the") and verbose connectors where meaning remains unambiguous.
