# Installation

skill-scout is two folders of Markdown plus an optional snippet. Installing
means putting the folders where your harness discovers skills.

## 1. Skills

Copy `skills/skill-scout` and `skills/skill-curation` into one skills
directory. Use a global directory to use them in every project.

| Harness | Global | Project |
| --- | --- | --- |
| Cross-harness convention | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Cursor (now the Grok Build desktop app) | `~/.cursor/skills/` | `.cursor/skills/` |

These paths change over time. If yours is not listed, check your
harness's documentation for "skills" or "SKILL.md". Many harnesses read
several of these directories.

Cursor was renamed Grok Build on 2026-11-30. The desktop app also reads
`~/.agents/skills/` and `.agents/skills/`
([documentation](https://docs.grok.com/build/agents-window/skills)). The Grok
Build terminal app also reads `~/.agents/skills/`, so use that directory to
have the skills in both. Its project directory is `.grok/skills/`
([documentation](https://docs.grok.com/build/features/skills-plugins-marketplaces)).

```sh
git clone https://github.com/Neverdecel/skill-scout.git
mkdir -p ~/.agents/skills
cp -r skill-scout/skills/skill-scout skill-scout/skills/skill-curation ~/.agents/skills/
```

To pick up `git pull` updates automatically, symlink the folders instead of
copying them:

```sh
ln -s "$PWD/skill-scout/skills/skill-scout" ~/.agents/skills/skill-scout
ln -s "$PWD/skill-scout/skills/skill-curation" ~/.agents/skills/skill-curation
```

With the [`skills` CLI](https://github.com/vercel-labs/skills):
`npx skills add Neverdecel/skill-scout`.

### Claude Code: install as a plugin

In a session, with Claude Code 2.1.275 or later:

```text
/plugin install skill-scout --marketplace Neverdecel/skill-scout
```

From your shell, with 2.1.292 or later:

```sh
claude plugin install skill-scout --marketplace Neverdecel/skill-scout
```

The plugin contains the two skills, not the always-on snippet; for that, see
[section 2](#2-always-on-snippet-optional). Use the plugin or one of the
methods above, not both, or Claude Code lists each skill twice. Plugin skills
carry the plugin name: `/skill-scout:skill-scout` and
`/skill-scout:skill-curation`.

### Codex: skill descriptions

Codex CLI 0.176.0 and later gives the model only the name and location of each
skill by default, not its description
([documentation](https://learn.chatgpt.com/docs/build-skills)). A job that
appears only in the description is then not enough for Codex to find the skill.
You can:

- Name the skill in your prompt: `$skill-scout`, or pick it with `/skills`.
- Add the always-on snippet. It names both skills and says when to load them.
- Approve a skill name that says what the job is, such as
  `terraform-plan-review`.
- Show descriptions again: set `omit_skill_descriptions = false` under
  `[features]` in `~/.codex/config.toml` and restart Codex.

With descriptions on, a large library can still lose them. The skill list gets
up to 2% of the model's context window by default. Over that limit, Codex
first shortens descriptions, then leaves out some skills and shows a warning.
`skills.max_context_tokens` changes the limit, up to 10,000 tokens.

### Harnesses without native skills

Point the agent at the file from your instructions file, for example:
"When the snippet below says to load `skill-scout`, read
`~/tools/skill-scout/skills/skill-scout/SKILL.md`." Saved skills will then be
plain Markdown procedures that you reference the same way.

### Claude Code: approve the write prompt

Claude Code protects `.claude/`, so every skill save shows a permission
prompt even after you approved the proposal in conversation, including in
accept-edits mode. Approve it. In Claude Code 2.1.286, `permissions.allow`
rules did not lift this protection; only `bypassPermissions` mode did. In
non-interactive `claude -p` runs the write is denied, and the agent reports
that nothing was saved.

## 2. Always-on snippet (optional)

Without it, `skill-scout` runs when you ask for it or when the harness matches
its description. With it, the agent checks for candidates at every natural
stopping point.

Append [`snippets/always-on.md`](../snippets/always-on.md) to the instructions
file your harness always loads:

| Harness | Global | Project |
| --- | --- | --- |
| Most harnesses | — | `AGENTS.md` |
| Claude Code | `~/.claude/CLAUDE.md` | `CLAUDE.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` | `AGENTS.md` |
| Codex | `~/.codex/AGENTS.md` | `AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` | `GEMINI.md` |
| Cursor (now the Grok Build desktop app) | User Rules, in **Customize → Rules** | `AGENTS.md` |

Put topics you never want suggested under the snippet's ignore list, one per
line.

## 3. Verify

Restart the harness, then ask it to list its skills. `skill-scout` and
`skill-curation` should both appear. Ordinary work should produce no
suggestions; that is expected.

Quick check: describe a repeated, team-specific procedure, say that you keep
having to explain it, and finish the task. The agent should propose a skill in
one or two sentences and **not** write it until you answer.

## Update

`git pull` in the clone. Copied folders need copying again; symlinks don't.

Claude Code plugin: `claude plugin update skill-scout@neverdecel-skill-scout`.
Automatic updates are off by default for third-party marketplaces.

## Uninstall

Delete the two skill folders and remove the snippet. For the Claude Code
plugin, run `claude plugin uninstall skill-scout@neverdecel-skill-scout`
instead of deleting folders. Skills you saved stay on
disk until you delete them.

## Troubleshooting

- **Skills not listed:** wrong directory for this harness, or the harness
  needs a restart. The folder name must match the `name` in `SKILL.md`.
- **No suggestions ever:** expected without the snippet. With it, suggestions
  are still deliberately rare.
- **Too many suggestions:** add topics to the snippet's ignore list, or remove
  the snippet and invoke `skill-scout` only when you want it.
- **Wrote without asking, or saved a poor skill:** this is model behavior, not
  a bypassed guard. Use your harness's write permissions for a hard boundary.
  Report it with the harness and model versions and a sanitized reproduction.
