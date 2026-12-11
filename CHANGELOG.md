# Changelog

## Unreleased

### Fixed
- `examples/terraform-plan-review` now shows what evaluation case 2 should produce: only the four steps the user stated (blue workspace, saved plan, on-call owner review, apply that artifact). The old version added a re-plan safeguard and generic steps, which `skill-format.md` forbids.
- Removed the README link to `opencode-guided-learning`, which isn't public.

### Changed
- The README now says the skills are evaluated, and on which harness and model, instead of "Tested".

### Added
- A coverage table in `evals/RESULTS.md`, and an issue form for sharing evaluation runs.
- A CI check against the Agent Skills spec with `skills-ref`, for skills and the example.
- This changelog.

## 0.1.0 (untagged)

- `skill-scout` and `skill-curation` skills, the always-on snippet, the validator, and the first evaluation run (Claude Code, Claude Opus 5.5).
