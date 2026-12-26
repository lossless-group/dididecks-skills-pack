---
name: market-capture-analysis
description: "Size a market from sourced inputs, then answer the first foundational VC question — how big can it get? — by walking revenue and EBITDA across penetration steps of TAM / SAM / SOM. Use whenever sizing a market or an opportunity; whenever asked \"how big is this\", \"what's the TAM\", \"what's the size of the prize\", \"is this market number credible\", or \"what happens at 1% / 5% / 10% penetration\"; whenever writing or reviewing a deck's market slide or a memo's market section. Encodes the bottom-up count (buyers × annual price) with a source for every input, published totals as a cross-check only, the figures never to invent, and the line between an investor's what-if grid and a founder's claim. Says nothing about time, so pair it with timeline-scenario-analysis, which stress-tests the same grid against growth rates."
title: "Market Capture Analysis"
lede: "Size the market from inputs an investor can check, then see what the company earns at each step of market share."
date_authored_initial_draft: 2026-06-09
date_authored_current_draft: 2026-12-26
at_semantic_version: 0.0.1.0
usage_index: 0
publish: false
category: Reference
tags: [Market-Sizing, Market-Capture, TAM-SAM-SOM, Penetration-Grid, Revenue-Modeling, Investment-Memo]
authors:
  - Michael Staton
augmented_with: "Claude Code (Opus 4.7, Opus 5.6)"
---

# Market Capture Analysis

## The first foundational VC question

There are really only two questions a venture investor is asking:

1. **How big can it get?** ← this skill
2. **How fast can it get that big?** ← sibling skill [[timeline-scenario-analysis]]

This skill codifies the analytical structure for question 1. It is deliberately a **static, if-then picture** — it does not yet involve time. It is the size of the prize at each penetration step, with every assumption named so the reader can react to it. The companion timeline-scenario skill is what stress-tests the *path* to any cell in the grid. Doing this skill without its sibling produces a destination with no route; see *Why this skill alone is incomplete* below.

> Terminology note: this document uses the standard **SAM / SOM / TAM** triad (Serviceable Addressable Market / Serviceable Obtainable Market / Total Addressable Market). The author's original term `TOM` is parked here as a seam: if `TOM` means a distinct fourth concept (e.g., Total Obtainable Market — wider than SOM, narrower than SAM), it can be reintroduced as a fourth tier in a later version. Until then, the three-tier standard is used.

## Two steps

1. **Size the market.** Find the inputs, source each one, and build the number from the bottom up.
2. **Walk the grid.** Show what the company earns at each step of market share.

Don't start step 2 on a market number that hasn't been through step 1.

## What it answers

> *Given the company's existing pricing (or stated pricing assumptions) and existing business model, what is their top-line revenue and EBITDA at increasing levels of market penetration?*

## Inputs

| Input | Source |
|---|---|
| Pricing | Stated price card, contract data, or explicit assumption flagged as such |
| Business model | Subscription / transaction / take-rate / per-seat / etc. — must be named, not implied |
| Unit of sale | Whatever the company *actually* sells (seats, contracts, transactions, GMV, gallons) — not a generic "customer" |
| EBITDA margin assumption | At-scale or stage-appropriate; cite the comparable if it isn't the company's own |
| Buyer count | An official count of the buyers the company serves, by industry, size, occupation or region |
| SAM | Serviceable Addressable Market — the portion of TAM reachable with the current product and business model |
| SOM | Serviceable Obtainable Market — the portion of SAM realistically capturable given competition, distribution, and execution constraints |
| TAM | Total Addressable Market — total demand if 100% share |

## Step 1: Size the market

**Count it from the bottom up: buyers who fit a defined profile × what each pays per year.** Investors can check that number one input at a time. A published total only cross-checks it. Y Combinator recommends counting this way, and CRV describes investors using the published total as the check (see Sources).

### Find the inputs

- **Buyer count.** Government business or occupation statistics, an industry body, or a company filing. Match the geography and segment the company sells to today.
- **Annual price.** The company's own price, labeled "founder input". If it has none, a competitor's public price, labeled with its source.
- **Published market estimate.** From whoever did the original work, with its definition, geography, unit and year.

Keep the whole passage that states each number. A search snippet isn't a source.

### Build the number

- Write the formula out: `count × annual price = annual market at today's price`, with a source and year under each input.
- Report annual revenue. Transaction volume (GMV) and assets under management aren't revenue until a sourced take rate converts them.
- Set the founder's claim, the published estimate and the bottom-up figure side by side, each labeled with whose it is. Never call a published total "the company's TAM".
- If they differ by more than about three times, say so and treat it as an objection an investor will raise. Don't average it away.
- Give SOM only when sales capacity or the financial model supports it. Otherwise leave it out and say why.

### Never

- Invent a price, a buyer count, an adoption rate, a growth rate or a market share. An assumption is fine in the grid when it is labeled as one, with the reason for it. It never goes on a slide as a fact.
- Roll a figure forward to a future year, or use one with no year or no defined segment.
- Use a global or whole-industry figure for a product that serves one segment.
- Call a figure "verified" because it has a link. It is "from public sources" until a person checks it.

**No defensible number?** Say so. Make the case from who buys, what they spend now and how the market is structured, and list the missing number as a diligence question.

## Step 2: Walk the penetration grid

Walk revenue and EBITDA across each penetration step, for **each** of SAM / SOM / TAM you could support in step 1:

- **1%, 3%, 5%, 10%, 25%, 35%, 50%, 60%**

Eight steps × three market definitions × two outputs (revenue, EBITDA) is up to 48 values. The analyst's job is to surface the *handful* that matter for the deal, not to dump all 48 in the memo.

**The grid is a what-if, not a claim.** It answers an investor's question: if they got 5%, what would that be worth? It never says they will get 5%. Don't carry a share figure onto a founder's slide as a prediction. Investors distrust "we only need 1%", because nothing under it can be checked.

## Output shape

Following the same exhaustive-vs-synthesized discipline as [[competitive-analysis]]:

| Artifact | This skill lands as |
|---|---|
| Dedicated research file (exhaustive) | Full SAM/SOM/TAM × 8-step penetration × revenue + EBITDA grid, with every assumption cited |
| Memo section (synthesized) | One table, 3–5 chosen cells, base case named, anchored on the most defensible market definition (usually SAM) with TAM as a ceiling reference |

On a **deck's market slide**, show step 1, not the grid: the number, how it was built, and the inputs with their sources underneath, so an investor can check the arithmetic.

The memo synthesis must also state:

- A **named "base case"** — the penetration step the investment thesis implicitly assumes — called out explicitly so the reader can react to it.
- **Stated assumptions** for pricing, margin, and market sizing — every one of them is challengeable; hiding them is a credibility leak.

## Failure modes

- **A lone analyst figure.** One report's total shows a category exists. It doesn't show that this company's buyers do.
- **Picking the optimistic cell silently.** "At 25% of TAM the company is a $4B revenue business" is meaningless without saying why 25% and why TAM rather than SAM/SOM. Always state the cell *and* defend it.
- **Margin assumed from training data rather than from comparables or company guidance.** EBITDA margin is the single largest lever in the grid; a generic "30% SaaS margin" is a tell that no one did the work.
- **Conflating "unit of sale" with "customer."** A 10-seat customer at $50/seat is not the same as a 1-seat customer at $500/seat even though both are "1 customer" — the unit of sale drives every subsequent timeline scenario in the sibling skill.

## Why this skill alone is incomplete

Market capture alone produces a static set of cells with no path to any of them. The capture grid is the destination; the timeline scenarios in [[timeline-scenario-analysis]] are what test whether each destination is reachable and at what rate of growth. A memo that ships a capture grid but no timeline scenarios reads as a fantasy: "if the company captured 10% of SAM they'd be a $500M revenue business" is true and useless without an honest accounting of what it would take.

Run both skills. They are split to keep each focused, not because they are independent.

## Candidate for [[Grill-Me-Per-Section-User-Input-Moment]]

This section is a strong candidate for a `grill_me:` block. The judgment calls the model should not silently make:

- Which penetration cell is the **base case** the memo defends
- Which market definition (SAM vs. SOM vs. TAM) the synthesis table anchors on
- Whether to lead with revenue or EBITDA in the headline cell

Each has multiple defensible answers and depends on firm/partner/deal preference rather than corpus content.

## What this skill does NOT do

- Does not perform the calculations or pull the inputs — that belongs to runtime agents in `apps/memopop-orchestrator/src/agents/` (no dedicated market-capture agent exists yet at time of writing).
- Does not prescribe the exact memo table layout — that is brand/outline-specific and lives in `templates/outlines/`.
- Does not size a brand-new category from the value it might create. Those estimates rest on what buyers say they would pay, which public sources rarely show.
- Does not handle the time dimension — see sibling skill [[timeline-scenario-analysis]].

## See also

- [[timeline-scenario-analysis]] — sibling skill; answers *how fast?* and operates on this skill's output grid.
- [[competitive-analysis]] — same exhaustive-vs-synthesized discipline applied to competitors.
- [[Grill-Me-Per-Section-User-Input-Moment]] — proposed orchestrator checkpoint this section should adopt.
- `apps/memopop-orchestrator/templates/outlines/` — outline YAMLs that define the market section's guiding questions.

## Sources

Read on 2026-12-26:

- Y Combinator, [Practical Design: Pitching](https://www.ycombinator.com/blog/practical-design-pitching): bottom-up "is more credible, therefore we suggest using that."
- CRV, [How investors evaluate market size](https://www.crv.com/content/how-investors-evaluate-market-size): investors examine the bottom-up model and use the published total as a cross-check. Also covers GMV shown as revenue and market share with no basis.

## Provenance

The grid is ours. Step 1 is **Derived** from a market-sizing skill a collaborator wrote for a deck product, rewritten here. The "about three times" gap is their rule of thumb.
