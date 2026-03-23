---
"@cloudflare/ai-chat": patch
---

Fix `useAgentChat().status` during client-side tool auto-continuations so it transitions through `submitted` and `streaming` before returning to `ready`.
