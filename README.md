# DidiDecks skill pack

Skills for people building investor and fundraise decks as code with
[DidiDecks](https://github.com/lossless-group/dididecks-ai). They cover the
work in order: set up a client's workspace, get a first deck into it, then
improve it slide by slide.

| Skill | Use it when | Try saying |
|---|---|---|
| [`setup-new-dddecks-workspace`](./skills/setup-new-dddecks-workspace/) *(stub)* | A new client needs a deck site | "Set up a workspace for Acme" |
| [`remake-deck`](./skills/remake-deck/) | You have their old deck and want several new designs of it | "Give me three takes on this pitch deck" |
| [`deck-iteration-workflow`](./skills/deck-iteration-workflow/) | You're writing a deck from its story, or managing variants | "Start the narrative for the seed deck" |
| [`slide-target`](./skills/slide-target/) | You want to work on one slide and leave the rest alone | "Let's work on slide 2" |

`setup-new-dddecks-workspace` names its phases, but most of them still wait to
be written from a real run.

## What you need

`remake-deck`, `slide-target` and `setup-new-dddecks-workspace` work inside a
checkout of `dididecks-ai`. `remake-deck` reads its plan and prompts from that
repo's `context-v/`, so the pipeline has one home. `deck-iteration-workflow`
works on any Astro deck site.

These skills lean on others that live elsewhere:

- [Astro Knots skill pack](https://github.com/lossless-group/astro-knots-skills-pack):
  `astro-knots`, `theme-system`, `maintain-design-md`,
  `generate-consistent-og-images`
- [lossless-agent-skills](https://github.com/lossless-group/lossless-agent-skills):
  `crawl-fetch-ingest`, `overlay-svg-text`, `pseudomonorepos`,
  `context-vigilance`, `changelog-conventions`

## Install

In Claude Code:

```
/plugin marketplace add lossless-group/dididecks-skills-pack
/plugin install dididecks@dididecks-skills-pack
```

For any harness that reads Agent Skills, clone the repo and link each skill
into its skills directory:

```bash
for d in skills/*/; do ln -s "$PWD/$d" ~/.claude/skills/; done
```

Use one or the other. Both together load every skill twice.

## Where it's mounted

This repo is the one place to edit these skills. It is mounted as a submodule in:

- [`lossless-agent-skills`](https://github.com/lossless-group/lossless-agent-skills),
  at `skill-packs/dididecks/`
- [`dididecks-ai`](https://github.com/lossless-group/dididecks-ai), at
  `context-v/agent-skills/skill-packs/dididecks/`

Why packs exist: `context-v/explorations/Organize-Our-Skills-into-Skill-Packs.md`
in `lossless-agent-skills`.
