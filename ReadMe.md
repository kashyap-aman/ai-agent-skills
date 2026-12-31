# AI agent skills

One place for the skills and plugins I use across AI coding agents. A skill is a folder of instructions that an agent loads when a task calls for it.

If you are an AI agent, read [AGENTS.md](./AGENTS.md) instead.

## Skills

| Skill | What it does | By |
| --- | --- | --- |
| **Engineering** | | |
| [domain-modeling](./skills/engineering/domain-modeling/SKILL.md) | Builds a project's glossary and records architecture decisions | Matt Pocock |
| [frontend-design](./skills/engineering/frontend-design/SKILL.md) * | Guides distinctive visual design for new or reworked UI | Anthropic |
| [grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md) * | Interviews you about a plan and writes the docs as you go | Matt Pocock |
| [pr](./skills/engineering/pr/SKILL.md) | Writes pull request descriptions | Matt Pocock |
| [research](./skills/engineering/research/SKILL.md) | Researches a question from primary sources, with citations | Matt Pocock |
| [security-and-hardening](./skills/engineering/security-and-hardening/SKILL.md) | Reviews and hardens code against common vulnerabilities | Addy Osmani |
| **Productivity** | | |
| [asd-ste100](./skills/productivity/asd-ste100/SKILL.md) | Rewrites unclear text in Simplified Technical English | Dex Horthy |
| [grilling](./skills/productivity/grilling/SKILL.md) | Stress-tests a plan or idea with hard questions | Matt Pocock |
| [teach](./skills/productivity/teach/SKILL.md) * | Teaches you a topic over several sessions | Matt Pocock |

\* Runs only when you ask for it by name.

## Install

### Claude Code

```sh
claude plugin marketplace add kashyap-aman/ai-agent-skills
claude plugin install ai-agent-skills@akashyap
```

Plugin skills carry the plugin's name, for example `/ai-agent-skills:teach`.

To update later:

```sh
claude plugin marketplace update akashyap
claude plugin update ai-agent-skills@akashyap
```

### Any agent, with `npx skills`

[`skills`](https://github.com/vercel-labs/skills) is an open-source command-line tool from Vercel that installs skills from a Git repo into the skill folders of many agents at once, such as Claude Code, Codex and Cursor. It runs through `npx`, so there is nothing to install first. It needs Node.js 22.20 or later.

```sh
# See which skills it finds
npx skills add kashyap-aman/ai-agent-skills --list

# Install all of them for your user, for every agent it supports
npx skills add kashyap-aman/ai-agent-skills --all -g

# Install one skill for your user, for the agents you name
npx skills add kashyap-aman/ai-agent-skills --skill research -a claude-code -a pi -g
```

Leave out `-g` to install into the current project instead. Leave out `-a` to pick agents from a list. With no flags at all, it asks which skills and agents you want. Run `npx skills --help` for the other commands.

### Other agents, by hand

Clone the repo, then link the skills you want into the folder your agent reads skills from. For example, with `~/.agents/skills`:

```sh
git clone https://github.com/kashyap-aman/ai-agent-skills.git
cd ai-agent-skills
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/engineering/research" ~/.agents/skills/research
```

`grill-with-docs` also needs `grilling` and `domain-modeling`. A Codex plugin is not set up yet.

## Add a skill

Ask your agent to add it; [AGENTS.md](./AGENTS.md) has the steps. Read any third-party skill yourself first, because your agent will follow what it says.

## Credits and licences

Most of this is other people's work. Each skill has a `CREDITS.MD` with its author, source and licence, and the full licence texts are in [LICENSES](./LICENSES).
