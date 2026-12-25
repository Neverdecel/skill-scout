# Changelog

## 0.2.0 — 2026-12-25

### Added
- Claude Code plugin: `/plugin install skill-scout --marketplace Neverdecel/skill-scout` (Claude Code 2.1.275 or later). It contains the two skills, not the always-on snippet.
- `license: MIT` in the frontmatter of both skills. The validator requires it there, and not in generated skills.
- `docs/installation.md`: Cursor, now the Grok Build desktop app.
- `docs/installation.md` and `docs/design.md`: how Codex hides or shortens skill descriptions, and what that means for finding a skill.

### Fixed
- `examples/terraform-plan-review` contains only the three steps stated in evaluation case 2. It had `terraform` commands and a separate "save the plan" step that the user never stated.

### Changed
- `CONTRIBUTING.md`: contributors branch from `next` and open the pull request against `next`.
- README and `evals/RESULTS.md`: Cursor is now called Grok Build (formerly Cursor), after its rename on 2026-11-30.

The instructions in the skills and the snippet are unchanged, so there are no new evaluation runs.

## 0.1.1 — 2026-12-25

### Fixed
- README: the manual install creates the skills folder first; the copy failed when it didn't exist.

### Changed
- README: states once, above the list of benefits, that approval, quietness and what gets skipped are instructions to the model, not guarantees.
- README: the evaluation summary no longer calls the 14 checks "14 behavior scenarios", and names the harnesses without recorded runs.
- README: "Limits" covers loading saved skills, including on Codex.
- README: the example is no longer described as containing only the steps the user stated.
- README: says who maintains the project, with help from AI agents.

## 0.1.0 — 2026-12-23

First release: the `skill-scout` and `skill-curation` skills, the always-on snippet, the validator, and evaluation runs on Claude Code and OpenCode. The entries below are changes since the first public version in October.

### Known issues
- DeepSeek V4.1 Flash once proposed a topic on the snippet's ignore list (1 of 7 runs). It wrote nothing.
- Without the always-on snippet, a model may merge skills without loading `skill-curation`, and then add steps you didn't state.
- The Claude Code results are from October, before the changes to merging, quoting and commands below.

### Fixed
- The snippet now tells the agent to load `skill-curation` before it merges, edits, cleans up or deletes existing skills. Without it, models sometimes rewrote a skill the user asked to keep, or added steps.
- A merge adds no new steps, and "keep X" means leave X exactly as it is.
- Saved descriptions are always double-quoted. Unquoted ones containing `: ` were invalid YAML, which strict harnesses reject.
- Saved skills no longer include commands the user didn't state.
- `examples/terraform-plan-review` now shows what evaluation case 2 should produce: only the four steps the user stated (blue workspace, saved plan, on-call owner review, apply that artifact). The old version added a re-plan safeguard and generic steps, which `skill-format.md` forbids.
- Removed the README link to `opencode-guided-learning`, which isn't public.

### Changed
- The README now says the skills are evaluated, and on which harness and model, instead of "Tested".

### Added
- Evaluation runs on OpenCode with GLM-5.4 (14 of 14 pass) and DeepSeek V4.1 Flash (13 of 14).
- A coverage table in `evals/RESULTS.md`, and an issue form for sharing evaluation runs.
- A CI check against the Agent Skills spec with `skills-ref`, for skills and the example.
- This changelog.
