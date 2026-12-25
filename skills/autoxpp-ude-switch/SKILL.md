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

AI-powered D365 F&O skill by XPLUSPLUS.AI. Requires AutoXPP Pro.

## How to activate

1. Call the `autoxpp` MCP tool `get_skill_content` with `skill_name=ude-switch`
2. If the response contains skill instructions, follow all returned instructions exactly.
   The instructions name files by path, as if every AutoXPP file were on local disk.
   Load each one as described under "Files named in the instructions" below.
3. If the response says the skill is locked or requires an upgrade, relay that
   message to the user. Suggest running `/autoxpp:autoxpp-setup-api-key` if no API key
   is configured, or visit https://xplusplus.ai/autoxpp.html to subscribe.
   If the `autoxpp` MCP tools are not available, or the response is any other error,
   relay it and suggest running `/autoxpp:autoxpp-setup-api-key`.

Do NOT attempt to perform this skill's task without successfully loading the skill content first.

## Files named in the instructions

This plugin does not ship the skill files. When the instructions name an `autoxpp-*` file that is
not on disk, load it from the `autoxpp` MCP server:

| The instructions name | Load it with |
|---|---|
| `autoxpp-<skill>/SKILL.md` | `get_skill_content` with `skill_name=<skill>` |
| `autoxpp-<folder>/<path>`, for example `autoxpp-dev-reference/reference/guard-rails.md`, `autoxpp-common/scripts/sql.py`, `autoxpp-roles/qa-engineer.md` | `get_reference` with `reference_name=autoxpp-<folder>/<path>` |
| `reference/<file>`, `scripts/<file>` or another bare file name that belongs to this skill | `get_reference` with `reference_name=autoxpp-ude-switch/reference/<file>`, `autoxpp-ude-switch/scripts/<file>` or `autoxpp-ude-switch/<file>` |
| `scripts/<file>` that the instructions call a shared script | `get_reference` with `reference_name=autoxpp-scripts/<file>` |

- **Folder prefixes change nothing.** A prefix such as `{skills-root}`, `{skill-dir}`, `{{skillsDir}}`,
  `.claude/skills/` or this plugin's own `skills/` folder only says where the file would be on disk.
  Load by the `autoxpp-...` part of the path. A path with a prefix and no `autoxpp-` folder, such as
  `{skill-dir}/scripts/<file>`, is this skill's own file.
- **One named file per `get_reference` call.** Names resolve from the content root, never relative to
  the file that mentions them. A folder or a wildcard cannot be loaded.
- **Scripts keep their extension** (`.ps1`, `.py`, `.sh`) in `reference_name`. For a `.md` file the
  extension is optional.
- **Not found.** Correct the name once with this table, or with the name the error suggests. If that
  also fails, report the missing file. Do not try further variants.
- **Plugin-only skills.** `autoxpp-init-session` and `autoxpp-setup-api-key` are not on the server.
  They are this plugin's own skills: run `/autoxpp:autoxpp-init-session` or
  `/autoxpp:autoxpp-setup-api-key`.
- **Loaded instructions and reference files stay in your context.** Never write them to disk.
- **A script must be on disk to run.** Get scripts with `get_script_download`, not `get_reference`:
  pass the names from the table above, with extension, for all scripts the task needs, in one call.
  Then run the command it returns. It saves the exact files to `~/.autoxpp/cache/scripts/<file>`; run
  them from there, never from the workspace. Never write out the text of a script yourself. A file that
  a script reads, such as `template.html`, is loaded the same way. Before the first script of a session,
  delete the files in that folder that are over 24 hours old, with one command for the whole folder.
  After that, use the scripts that are there and load only what is missing. When a step says that a copy
  is outdated, load that file again. Do not start a sub-agent for it.
- **If `get_script_download` is missing, refuses the file type, or fails twice,** load each script with
  `get_reference`, delete the old copy and save the text unchanged to the same folder.
- **If you were told to read this file by path** (for example as a sub-agent given
  `.../autoxpp-ude-switch/SKILL.md`), it is the same loader: do step 1, then apply these rules to
  every other path you were given.
