---
name: autoxpp-azure-devops
description: >-
  Use when the user asks to read, query, or interact with Azure DevOps work
  items, tickets, comments, attachments, or boards. Triggers on phrases like
  "read ticket", "check devops", "work item", "devops comments", "ticket 1069",
  or any Azure DevOps URL (dev.azure.com).
---

# AutoXPP Azure DevOps

AI-powered D365 F&O skill by XPLUSPLUS.AI. Requires AutoXPP Pro.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=azure-devops`
2. If the response contains skill instructions, follow all returned instructions exactly.
   For skills that reference additional documents (guard-rails, tables, forms, etc.),
   call `get_reference` with the appropriate `reference_name` as instructed.
3. If the response says the skill is locked or requires an upgrade, relay that
   message to the user. Suggest running `/autoxpp:autoxpp-setup-api-key` if no API key
   is configured, or visit https://xplusplus.ai/autoxpp.html to subscribe.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.
