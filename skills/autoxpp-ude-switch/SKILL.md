---
name: autoxpp-ude-switch
description: >
  Quick-switch Visual Studio 2022 UDE between multiple online D365 F&O
  environments (different customers) on a single machine. Use when user
  says "switch UDE", "switch FO env", "change to customer X env",
  "connect to <url>", or wants to change which online Dataverse the
  current UDE is pointed at. Reads UDE list from
  C:\Users\[user]\.autoxpp\ude-configs.json. Handles the full
  Power Platform Tools connection flow (Tools menu → Reconnect prompt
  → Login → URL entry → Select Solution → Client assets download) via
  UIA, then retargets the custom metadata folder in the auto-generated
  XPP config so UDEs don't collide on the same metadata path.
---

# AutoXPP UDE Switch

AI-powered D365 F&O skill by XPLUSPLUS.AI. Free — requires an AutoXPP API key.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=ude-switch`
2. If the response contains skill instructions, follow all returned instructions exactly.
   For skills that reference additional documents (guard-rails, tables, forms, etc.),
   call `get_reference` with the appropriate `reference_name` as instructed.
3. If the response indicates an error, relay the message to the user.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.
