---
name: autoxpp-design-reviewer
description: >-
  Design review gate with three modes: pre-coding review/re-review (between
  req-analyzer and dev-v2, for complex/risky requirements) and post-implementation
  audit (after code-reviewer, cross-references code review findings against prior
  design approvals). Loads design-reviewer + senior-fo-developer roles, reads
  requirement.txt / work_items.md / test_cases.md / code_review.md (audit mode),
  and writes design_review.md with PASS / NEEDS-WORK / BLOCKED verdict.
---

# AutoXPP Design Reviewer

AI-powered D365 F&O skill by XPLUSPLUS.AI. Requires AutoXPP Pro.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=design-reviewer`
2. If the response contains skill instructions, follow all returned instructions exactly.
   For skills that reference additional documents (guard-rails, tables, forms, etc.),
   call `get_reference` with the appropriate `reference_name` as instructed.
3. If the response says the skill is locked or requires an upgrade, relay that
   message to the user. Suggest running `/autoxpp:autoxpp-setup-api-key` if no API key
   is configured, or visit https://xplusplus.ai/autoxpp.html to subscribe.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.
