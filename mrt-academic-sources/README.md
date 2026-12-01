# mrt-academic-sources

## Overview

A strict source policy you switch on when a task needs academic-grade sources.
Research and original official data come first. High-reputation news is allowed
only after a logged search shows there is not enough research. Magazines,
blogs, forums, wikis, social media, videos and other unbacked pages never
support a claim.

## Value Proposition

- Stops the "your sources are not good enough" problem: each cited source has a
  tier tag, was actually opened, and appears in a source ledger.
- Catches look-alikes, such as business magazines that read like journals, news
  stories standing in for the study they report, and statistics aggregators
  standing in for the original data.
- Gaps stay visible. When neither research nor reputable news backs a claim, it
  is reported as NOT FOUND instead of being filled with a weak source.
- Opt-in. It stays out of the way until you ask for it.

## Who It Is For

Students and writers whose teacher, reviewer or client expects academic
sources, and anyone who wants a stricter bar for one particular task.

## Technical Overview

- Frontmatter: `name: mrt-academic-sources`.
- Pure instruction skill, with no `scripts/` or `references/`.
- Needs web search and page fetching.
- Tiers: `[PEER]`, `[DATA]`, `[LIMITED]`, `[RECORD]`, `[NEWS]`, plus an
  excluded list.
- Includes a standalone source-policy block to paste into research subagent
  prompts, and rules for stacking on `mrt-research-proven` and
  `mrt-research-assignment`.
- Instructor, client or journal rules take precedence over the skill.

## Status

New. One forward test on four claims ran; the rules were tightened from its
findings and that revision has not been forward-tested again.

## Project Memory

No external state. The source ledger and gap log go to the user, or into the
project's research notes, never into the deliverable.

## Next Steps

Invoke it together with the skill that does the work, for example
`/mrt-research-proven /mrt-academic-sources`, or say "use mrt-academic-sources
for this task".
