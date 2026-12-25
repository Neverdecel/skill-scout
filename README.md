# skill-scout

[![Validate](https://github.com/Neverdecel/skill-scout/actions/workflows/validate.yml/badge.svg)](https://github.com/Neverdecel/skill-scout/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-black)](https://agentskills.io)

**Explain it once.**

Your coding agent spots the procedures you keep re-explaining and asks before it saves them as skills.

![skill-scout asks to save a repeated procedure as a skill](docs/demo.svg)

## The problem

Each new session starts blank. You explain your deploy, your review steps, and last week's fix again. Writing skills by hand takes time, and memory that saves on its own can fill with noise.

## How it works

1. **Notice.** At a stopping point, the agent sees a procedure you confirmed and would otherwise repeat.
2. **Ask.** It proposes the rule, a name, and a scope in at most two sentences.
3. **Save.** Reply **yes**, **no**, **rename it**, **make it global**, **add X**, or **merge with Y**. The agent writes only what you approve.

In later sessions, the agent can load the skill when the job comes up, so you do not have to explain it again.

## Why skill-scout

The first three points are instructions to the model, not guarantees; see [Limits](#limits).

- **You decide.** Every create, edit, and delete needs your explicit approval.
- **Quiet.** Ordinary work gets no suggestions, and most sessions produce none.
- **Clean.** It skips one-offs and preferences, leaves out secrets, and prefers updating a skill that already covers the job over adding a new one. Ask `skill-curation` to merge, split, or prune your library.
- **Portable.** Plain Markdown in the open [Agent Skills](https://agentskills.io) format. No runtime, hooks, or dependencies. Built for Claude Code, Codex, OpenCode, Gemini CLI, Grok Build (formerly Cursor), and any harness that reads `SKILL.md`.
- **Evaluated.** 14 checks, including rejection, secrets, and a fake approval hidden in a file. After wording fixes, Claude Code with Claude Opus 5.5 passed all 14 (October wording). OpenCode passed 14 with GLM-5.4 and 13 with DeepSeek V4.1 Flash. Codex, Gemini CLI, and Grok Build (formerly Cursor) have no recorded runs yet. See [coverage](evals/RESULTS.md#coverage).

## Install

```sh
npx skills add Neverdecel/skill-scout
```

The [`skills` CLI](https://github.com/vercel-labs/skills) needs Node.js 22.20 or later and knows each harness's paths. Select both skills when it asks. By default it installs into the current project; add `-g` to install for all your projects.

**As a Claude Code plugin** (2.1.275 or later), type this in a session:

```text
/plugin install skill-scout --marketplace Neverdecel/skill-scout
```

The plugin contains the two skills, not the always-on snippet. Add the snippet by hand if you want the agent to check at stopping points. Use either the plugin or `npx skills`, not both.

To install by hand, copy both folders into a skills directory your harness reads:

```sh
git clone https://github.com/Neverdecel/skill-scout.git
mkdir -p ~/.agents/skills                         # Claude Code: use ~/.claude/skills on both lines
cp -r skill-scout/skills/* ~/.agents/skills/
```

**Recommended: add the always-on snippet.** Skills load on demand. Without the snippet, `skill-scout` runs only when you ask ("mine skills from this session") or when the harness happens to match it to your task. To have the agent check at stopping points, append [`snippets/always-on.md`](snippets/always-on.md) to your global or project instructions file (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, ...). It also tells the agent to load `skill-curation` before it changes existing skills.

Restart the harness if it discovers skills only at startup. Per-harness paths, updates, and uninstalling: [docs/installation.md](docs/installation.md).

## Usage

| You | Agent |
| --- | --- |
| Ordinary work | No extra chatter |
| Confirm a procedure you would explain again | Short save proposal at a stopping point (with the snippet) |
| "Mine skills from this session" | Lists candidates; writes nothing yet |
| Approve, rename, re-scope, or merge | Writes only the approved change, then shows the path |
| Reject | Writes nothing and does not repeat the proposal |
| "Never suggest X again" | Stops at once and offers to add X to the snippet's ignore list |
| "Review / clean up my skills" | `skill-curation` proposes changes; writes only on approval |

- **Project skills** are repository or team procedures and live in the project's skills directory. This is the default.
- **Global skills** are how you work across projects and live in your user skills directory.

## What's inside

| Path | Role |
| --- | --- |
| [`skills/skill-scout`](skills/skill-scout/SKILL.md) | Notices or mines candidates, proposes them in at most two sentences, and saves only after approval |
| [`skills/skill-curation`](skills/skill-curation/SKILL.md) | Opt-in review of the existing library: merge, split, edit, prune, all only after approval |
| [`snippets/always-on.md`](snippets/always-on.md) | A few lines for your `AGENTS.md` / `CLAUDE.md` so the agent checks for candidates without being asked |
| [`examples/terraform-plan-review`](examples/terraform-plan-review/SKILL.md) | Example of a saved skill, based on the workflow in evaluation cases 2 and 4 (not installed) |

A skill is **one on-demand job**. Its name and `description` are how the agent finds it, and its body is the confirmed procedure the agent would get wrong without it. Always-on rules, personas, commands, and memory are not skills, so the agent does not suggest them. Details: [docs/design.md](docs/design.md).

## Limits

**Consent and secret exclusion are model instructions, not a filesystem guard.** Skill writes use the harness's normal file tools and permissions. If you need a hard boundary, use your harness's permission settings. Behavior depends on the model; see the [evaluation scenarios](evals/SCENARIOS.md) and [recorded results](evals/RESULTS.md).

**Loading a saved skill is up to the harness and the model.** The evaluation checks that a new skill is listed after a restart, not how reliably later sessions load it. By default, Codex CLI 0.176.0 and later lists skills to the model without their descriptions ([documentation](https://learn.chatgpt.com/docs/build-skills)). To include them, set `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml` and restart Codex.

## Contributing

```sh
python3 scripts/validate.py
```

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful contribution right now is an evaluation run on a harness or model with no recorded result in the [coverage table](evals/RESULTS.md#coverage); there is an [issue form](https://github.com/Neverdecel/skill-scout/issues/new?template=eval-result.yml) for it. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

Maintained by [@Neverdecel](https://github.com/Neverdecel) with help from AI agents.

## License

[MIT](LICENSE). Vulnerability reports: [SECURITY.md](SECURITY.md).
