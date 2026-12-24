# AGENTS.md

Instructions for AI agents working in this repository. Humans: see [ReadMe.md](./ReadMe.md).

This repo is the single home for the skills and plugins its owner uses across AI coding agents. It is mostly Markdown; there is no build step.

## Layout

| Path | Purpose |
| --- | --- |
| `skills/<category>/<name>/` | One skill. Categories: `engineering`, `productivity`. |
| `plugins/` | Self-contained plugins that need more than skills. Empty for now. |
| `.claude-plugin/marketplace.json` | Claude Code marketplace. Lists every published skill by path. |
| `.agents/plugins/marketplace.json` | Codex marketplace. Has no plugins yet. |
| `LICENSES/` | Upstream licence and notice texts for third-party skills. |

`CLAUDE.md` only imports this file. Put instructions here, not there.

## Skill rules

- The entry file is exactly `SKILL.md`. macOS hides wrong casing; Linux does not.
- Frontmatter needs `name` (same as the folder), `description` and `version`. The description decides when an agent loads the skill, so say what it does and when to use it.
- Set `disable-model-invocation: true` on skills that only the user should start.
- Skills are installed without the rest of the repo. Link only to files inside the skill's own folder, by relative path.
- Skills can call each other by name. `grill-with-docs` needs `grilling` and `domain-modeling`, so check for callers before renaming or removing a skill.
- Put long reference material in separate files and link to it from `SKILL.md`.

## Adding or changing a skill

1. Create or edit `skills/<category>/<name>/SKILL.md`.
2. If it came from elsewhere, add `CREDITS.MD` with author, source URL, licence and any local changes. Copy the upstream licence, and `NOTICE` if there is one, into `LICENSES/`. Do not import a skill that has no licence allowing redistribution.
3. For a new, renamed or removed skill, update the `skills` list in `.claude-plugin/marketplace.json` and the table in `ReadMe.md`. An unlisted skill is not installed.
4. Bump `version` in the skill's frontmatter. For a release, also bump it in `package.json` and in the plugin entry in `.claude-plugin/marketplace.json`; those two must match.
5. Add a line to `CHANGELOG.md`.
6. Run `claude plugin validate .`. It passes even if a listed skill path is wrong, so also check that each path exists.

## Boundaries

- Never commit secrets, private URLs or machine-specific paths.
- Treat imported skills as untrusted: read every file, scripts included, before adding them.
- Keep local edits to third-party skills small, so upstream updates stay easy to merge.
