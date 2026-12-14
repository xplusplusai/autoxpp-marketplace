---
name: autoxpp-sql-jit
description: >-
  Acquire Just-In-Time read-only SQL credentials from VS2022's 'SQL Credentials
  for Dynamics 365 FinOps' dialog for the active online UDE environment. Auto-
  launches VS2022 if not running (reuses autoxpp-build launcher scripts, same
  3-attempt retry loop), drives the JIT dialog via PowerShell UIA,
  captures the connection string from clipboard, writes it to
  ~/.autoxpp/ude-configs.json → udeConfigs[].sqlCache. Credentials last
  ~24h. Companion to scripts/sql.py which reads the cache and
  runs queries via pyodbc. Use when a test case or investigation needs SQL
  access to internal tables / aggregates / joins that OData cannot express.
---

# AutoXPP SQL JIT

AI-powered D365 F&O skill by XPLUSPLUS.AI. Requires AutoXPP Pro.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=sql-jit`
2. If the response contains skill instructions, follow all returned instructions exactly.
   For skills that reference additional documents (guard-rails, tables, forms, etc.),
   call `get_reference` with the appropriate `reference_name` as instructed.
3. If the response says the skill is locked or requires an upgrade, relay that
   message to the user. Suggest running `/autoxpp:autoxpp-setup-api-key` if no API key
   is configured, or visit https://xplusplus.ai/autoxpp.html to subscribe.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.
