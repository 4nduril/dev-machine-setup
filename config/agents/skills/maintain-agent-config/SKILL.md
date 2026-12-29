---
name: maintain-agent-config
description: >-
  Create, revise or relocate agent instructions, rules and skills in the
  dev-machine-setup layout. Use when asked to capture a lesson, change how
  agents work, or teach a reusable workflow across projects or machines.
---

# Maintain agent instructions and skills

Find the existing source before writing. Follow links with `readlink -f` and
check the setup checkout and `~/.config/agent-config/` for an existing rule
or skill. A linked instruction file may be generated from two sources.
Never edit the generated copy under `~/.local/state/`.

## Choose the audience

Use the narrowest scope that matches the request. When an existing rule
changes, update its source and remove contradictions in that same scope.

| Intended audience | Persistent instructions | On-demand workflows |
| --- | --- | --- |
| All machines, safe to publish | Setup repo `config/agents/AGENTS.md` | `config/agents/skills/<name>/SKILL.md` |
| One group of machines | `~/.config/agent-config/AGENTS.md` | `~/.config/agent-config/skills/<name>/SKILL.md` |
| Claude in that group | `~/.config/agent-config/rules/<topic>.md` | Use a group skill for portable procedures |
| One project | The project's instruction file | Follow the project's existing skills layout |
| One machine | Agent-specific local rules | An unmanaged local skill directory |

Keep hostnames, internal conventions and private workflows out of the public
setup repository. Never write credentials into instructions. For instance,
a preferred PR structure might be global while a company's review checklist
belongs to that company's context.

Make tracked edits in a feature worktree. Make context changes on the sending
machine. A receiver may only have a synchronized copy. If the origin is unclear,
check the local hosts list and sync state before deciding where to edit.

## Write and verify

- **Rule** — state the condition and expected behavior in a sentence. Include
  an exception when it changes the decision. For Claude rules used only on
  matching files, add a `paths` list in YAML frontmatter.
- **Skill** — choose a unique lowercase kebab-case directory. Start `SKILL.md`
  with YAML `name` matching the directory and a `description` that identifies
  the task and when to use it. Describe the procedure and how to verify the
  outcome. Keep supporting paths relative to the skill.
- Check one request that should trigger the guidance and one that should not.
  Test any scripts in isolation. Review the diff for private details.
- Run `scripts/setup-agents` from the installed setup checkout after a context
  edit or once shared changes have landed there. Test unmerged changes with
  a temporary HOME so live links never target a disposable worktree.
- Only distribute when requested. Check `sync-agent-config --status` and the
  destinations first. Use `--shared-only` for Git-only updates. Report any
  conflicts and preserve receiver edits.
