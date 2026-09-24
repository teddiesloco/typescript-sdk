---
'@modelcontextprotocol/client': patch
'@modelcontextprotocol/server': patch
---

Register `"json"` as a no-op format in default Ajv validator instances so schemas annotating string properties with `"format": "json"` (e.g. Notion MCP server) compile without console warnings.
