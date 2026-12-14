---
name: autoxpp-browser-v2
description: >-
  D365 Finance & Operations browser automation, built on playwright-cli. Use this
  skill - not raw playwright-cli - whenever a task opens, navigates, tests, or
  captures evidence in a D365 F&O / UDE / Dataverse / Power Apps canvas app web
  UI (any *.operations.dynamics.com, *.crm.dynamics.com, or apps.powerapps.com
  URL, a canvas app running locally via Vite, or any mention of a D365 form, menu
  path, workspace, or sales/purchase/warehouse screen). Adds F&O-aware
  authentication (Chrome-profile reuse that survives OAuth blocks and
  deployments), form-URL (mi=) and menu-tree navigation, canvas-app iframe and
  control handling, async-render handling,
  self-learning site patterns, cross-skill integration, and structured evidence
  capture on top of the built-in playwright-cli skill. Site-specific knowledge
  lives in reference/ files.
---

# AutoXPP Browser V2

AI-powered D365 F&O skill by XPLUSPLUS.AI. Requires AutoXPP Pro.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=browser-v2`
2. If the response contains skill instructions, follow all returned instructions exactly.
   For skills that reference additional documents (guard-rails, tables, forms, etc.),
   call `get_reference` with the appropriate `reference_name` as instructed.
3. If the response says the skill is locked or requires an upgrade, relay that
   message to the user. Suggest running `/autoxpp:autoxpp-setup-api-key` if no API key
   is configured, or visit https://xplusplus.ai/autoxpp.html to subscribe.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.
