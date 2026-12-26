# DidiDecks skill pack

Skills for people building investor and fundraise decks as code with
[DidiDecks](https://github.com/lossless-group/dididecks-ai). They cover the
work in order: get the source files into shape, set up a client's workspace,
gather the facts, get a first deck in, then improve it slide by slide.

### Build the deck

| Skill | Use it when | Try saying |
|---|---|---|
| [`setup-new-dddecks-workspace`](./skills/setup-new-dddecks-workspace/) *(stub)* | A new client needs a deck site | "Set up a workspace for Acme" |
| [`remake-deck`](./skills/remake-deck/) | You have their old deck and want several new designs of it | "Give me three takes on this pitch deck" |
| [`deck-iteration-workflow`](./skills/deck-iteration-workflow/) | You're writing a deck from its story, or managing variants | "Start the narrative for the seed deck" |
| [`slide-target`](./skills/slide-target/) | You want to work on one slide and leave the rest alone | "Let's work on slide 2" |

`setup-new-dddecks-workspace` names its phases, but most of them still wait to
be written from a real run.

### Get the source files ready

| Skill | Use it when | Try saying |
|---|---|---|
| [`convert-images-to-pdf`](./skills/convert-images-to-pdf/) | Their deck arrived as a folder of screenshots | "Stitch these into a PDF" |
| [`slim-file-sizes`](./skills/slim-file-sizes/) | The deck or dataroom is huge | "Why is this 100MB?" |

### Fill the slides

| Skill | Use it when | Try saying |
|---|---|---|
| [`crawl-fetch-ingest`](./skills/crawl-fetch-ingest/) | You need the team, portfolio, headshots and logos | "Pull the team and portfolio from their site" |
| [`market-capture-analysis`](./skills/market-capture-analysis/) | The market slide has to say how big it can get | "What happens at 5% penetration?" |
| [`timeline-scenario-analysis`](./skills/timeline-scenario-analysis/) | Growth has to say how fast it gets there | "How long until $100M?" |
| [`competitive-analysis`](./skills/competitive-analysis/) | The competition slide needs an honest map | "Who are the competitors?" |
| [`overlay-svg-text`](./skills/overlay-svg-text/) | A hero or share image needs a title on it | "Add a title to the banner" |

The three analysis skills were written for investment memos, so their examples
talk about memo sections. The analysis is the same one a deck has to stand up to.

## What you need

`remake-deck`, `slide-target` and `setup-new-dddecks-workspace` work inside a
checkout of `dididecks-ai`. `remake-deck` reads its plan and prompts from that
repo's `context-v/`, so the pipeline has one home. `deck-iteration-workflow`
works on any Astro deck site. The file and analysis skills work anywhere.

These skills lean on others that live elsewhere:

- [Astro Knots skill pack](https://github.com/lossless-group/astro-knots-skills-pack):
  `astro-knots`, `theme-system`, `maintain-design-md`,
  `generate-consistent-og-images`
- [lossless-agent-skills](https://github.com/lossless-group/lossless-agent-skills):
  `pseudomonorepos`, `context-vigilance`, `changelog-conventions`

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
