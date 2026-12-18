---
"@lightpanda/browser": patch
---

Fix: `goto()` keeps resolving with the page when it lands on an HTTP error page or a bot challenge, which newer browsers report as an MCP error
