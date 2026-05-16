# devin-skills

Personal collection of Devin skills (reusable procedures Devin can invoke).

Skills live under `.agents/skills/<skill-name>/SKILL.md` and are auto-discovered
by Devin once this repo is connected to the workspace.

## Skills

- **grill-me** — stress-test a plan by interviewing you on every decision branch.
  Source: https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md
- **handoff** — compact the current conversation into a handoff doc for a fresh agent.
  Source: https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md

Skills authored by Matt Pocock, licensed under the upstream repo's license.

## Usage

Once this repo is connected to Devin, you can invoke skills explicitly with
`@skills:grill-me` or `@skills:handoff "what the next session is for"`,
or just mention them by name in your prompt.
