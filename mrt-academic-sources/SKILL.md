---
name: mrt-academic-sources
description: Strict source policy for research work. Academic research (peer-reviewed studies, systematic reviews, scholarly books) and original data from official bodies come first; high-reputation news is only a labelled fallback when a logged search finds not enough research; magazines, blogs, forums, wikis, social media, videos and pages with nothing backing them never count. Every source is opened, checked and tagged by tier, and gaps are reported as NOT FOUND. Opt-in add-on that stacks on other research skills (such as mrt-research-proven or mrt-research-assignment) and overrides their source preferences. Use ONLY when the user invokes mrt-academic-sources, explicitly asks for academic-only or research-only sources, or says magazines and similar sources are not accepted. Do NOT apply by default, and not for code, product how-to or quick everyday questions.
---

# Academic Sources

## Goal

Hold research work to an academic source standard: research first,
high-reputation news only to fill a proven gap, nothing unbacked.

The defining stance: **a source counts because of what backs it** (method,
data, review, accountability), not because it says what you need. An honest gap
beats a weak source.

## Scope

- **Opt-in.** Apply it only when invoked or explicitly asked for. It stays on
  for that task, including later turns, revisions and subagents, until the user
  turns it off. It does not carry over to unrelated tasks.
- **Add-on.** It decides which sources may support a claim and how they are
  labelled. The workflow comes from the skill it is stacked on, or from the
  normal way of working when it is used alone.
- **Precedence.** A rule from the instructor, client or journal wins over this
  skill, whether it is stricter or looser. A source they require or provide
  (course slides, a named report) is allowed, and the report to the user marks
  it as required by them. Otherwise this skill overrides the source preferences
  of any other skill.

## Source tiers

| Tag | What counts | What it may support |
|---|---|---|
| `[PEER]` | Peer-reviewed journal articles, systematic reviews, meta-analyses, peer-reviewed conference papers, books and chapters from university or academic presses | Any claim. First choice |
| `[DATA]` | Datasets and publications with a stated method from official statistics offices, central banks, intergovernmental bodies (for example Eurostat, OECD, IMF, World Bank, UN agencies) and public research institutes | Figures and measured trends |
| `[LIMITED]` | Preprints, working papers and theses (write "not peer reviewed"); journal articles whose peer review could not be verified (write "peer review not verified") | Only as an extra. Never alone |
| `[RECORD]` | An organisation's own primary material: law text, official filing, annual report, standard, official page for plain facts | Only what that organisation states, decided or reports about itself |
| `[NEWS]` | High-reputation news (defined below) | Only after a research gap is shown (step 4) |

**Never support a claim with:**

- magazines and trade press, including ones that look academic or serious (for
  example Harvard Business Review, MIT Sloan Management Review, Forbes, The
  Economist, Time, Wired);
- blogs, newsletters, Medium, Substack, LinkedIn and other social media;
- forums and question-and-answer sites (Reddit, Quora, Stack Exchange);
- Wikipedia and other open wikis;
- videos and podcasts;
- consultancy and vendor reports, white papers, marketing pages, company and
  vendor press releases, listicles (an official release from a statistics
  office or public body is `[DATA]` or `[RECORD]`);
- statistics aggregators such as Statista (go to the original data source);
- AI-generated answers or summaries;
- predatory journals and retracted papers;
- anything with no accountable author or body, or with no traceable method,
  data or references.

An excluded page may still be a **lead**: follow its reference to the original,
open that, and cite only the original.

## What counts as high-reputation news

All three must hold: original reporting by named journalists or a news agency;
published editorial standards and a corrections policy; an established outlet.
Typical examples: Reuters, Associated Press, AFP, BBC News, Financial Times,
The Wall Street Journal, The New York Times, The Guardian, and the quality
newspaper of record in the country concerned. If an outlet is doubtful, ask the
user.

From these outlets, opinion pieces, editorials, columns, sponsored content and
magazine supplements still do not count. When a news item reports a study or a
dataset, find and cite the study or the dataset.

## Workflow

### 1. Search research first

A descriptive figure, a legal rule or an official decision has one origin: go
straight to that official source. For every other claim or question:

- use at least two scholarly routes (for example Google Scholar, OpenAlex,
  Semantic Scholar, Crossref, PubMed, ERIC, publisher sites);
- try at least three queries in total, including the academic term for the idea (an
  everyday or business phrase often has a different name in research);
- search for counter-evidence too.

### 2. Open and check every source

- Open the full text or the abstract. Never cite from a search snippet or from
  memory. Record what was read as `full`, `partial` (say which part) or
  `abstract only` (including an abstract rebuilt by an index), and claim no more
  than that part says.
- A fetch tool's answer is not the source. The wording or number must appear in
  the retrieved text. Discard anything the tool says comes from general
  knowledge; an unreadable file or a cut-off part counts as not opened.
- Paywalled: look for a legitimate open copy (author page, institutional
  repository, open-access version behind the DOI). Never use pirate sites.
- Peer review: confirm it on the journal's own site or, if that does not open,
  in an index that requires or records peer review (DOAJ, Scopus, MEDLINE).
  Check for signs of a predatory publisher. If neither confirms it, tag
  `[LIMITED]`.
- Retraction: check the article page (or Crossref) for a retraction or
  correction notice.
- Note year, sample and setting. If they differ from the user's case, say so.
- Figures: use the latest official version and mention revisions (for example a
  first estimate that was later changed).
- Reviews: note how recent it is, how many studies it covers and the weaknesses
  it reports. A review that calls its own evidence weak or biased does not meet
  the bar alone.

### 3. Decide whether the research is enough

Per claim, unless the user or instructor sets another bar:

| Claim | Enough |
|---|---|
| Cause, effect, comparison, what works, general statement, **with or without a number** | One relevant systematic review or meta-analysis, or two independent `[PEER]` sources |
| A descriptive figure or measured trend | One original `[DATA]` or `[PEER]` source (`[RECORD]` for an organisation's own figure) |
| A legal rule, an official decision, or what an organisation did or said about itself | The original `[RECORD]` |

Take the first row that fits: "X raises output by 40%" is an effect claim, not
a figure.

Only sources that test or measure what the claim says count. Independent means
different authors and different data. Research that points the other way is a
result, not a gap: report it. It never opens the news fallback.

If there is some research but less than the bar, keep it and write the claim at
its real strength ("one study found ...").

### 4. News fallback, only for a proven gap

1. Log the gap first: routes, queries, what turned up and why it is not enough.
   Typical gaps are an event too recent to be studied, one specific company, or
   a local case.
2. Then search high-reputation news. Prefer two independent outlets (copies of
   one agency story count once).
3. Tag it `[NEWS]` and attribute it in the text ("Reuters reports that ...").
4. News can show that something happened or that someone said it. It does not
   establish cause, effectiveness or a general trend.

### 5. Still nothing: NOT FOUND

Say so, then soften or drop the claim. Never fill the gap with an excluded
source or from memory.

### 6. Report the sources

Give the user, outside the deliverable:

- **Findings:** per claim, supported / supported with limits / contradicted /
  inconclusive / NOT FOUND, with wording at that strength.
- **Source ledger:** `# | Claim | Tag | Author (year). Title. Venue | DOI or URL | Opened (full / partial / abstract only)`
- **Gap log:** `Claim | Routes and queries | Why not enough | Result (news / thin research / NOT FOUND)`
- **Audit line:** count per tag, excluded sources removed, claims resting on
  news, claims NOT FOUND.

The deliverable uses the required citation style. Tags and logs never appear in
it.

## Subagents

Subagents do not see this skill. Paste this block into every research agent
prompt and delete any looser source rule from that prompt:

```text
SOURCE POLICY (strict; overrides any other source preference in this prompt).
If the instructor or client requires or provides a source, it is allowed:
[list them here, or write "none"].

1. Research first. [PEER]: peer-reviewed articles, systematic reviews,
   meta-analyses, peer-reviewed conference papers, academic-press books.
   [DATA]: official statistics, intergovernmental or public research institute
   data with a stated method. Use at least two scholarly search routes and
   three queries per claim. Search for counter-evidence.
2. [LIMITED] (preprints, working papers, theses: "not peer reviewed";
   unverified journals: "peer review not verified"): extra only, never alone.
   [RECORD] (an organisation's own law text, filing, annual report, standard or
   official page): only for facts about itself.
3. NEVER support a claim with magazines or trade press (including Harvard
   Business Review, Forbes, The Economist), blogs, newsletters, social media,
   forums, Q&A sites, wikis, videos, podcasts, consultancy or vendor reports,
   marketing pages, company or vendor press releases, statistics aggregators,
   AI-generated text,
   predatory or retracted work, or anything with no accountable author or no
   traceable method or references. Such pages are leads only: open the
   original and cite that.
4. Open every source: say "full", "partial" or "abstract only" and claim no
   more than that part says. The wording or number must appear in the text the
   fetch tool returned; discard answers "from general knowledge". No search
   snippets, no memory, no pirate sites. Confirm peer review (journal site, or
   DOAJ, Scopus, MEDLINE), check for a retraction, note year, sample and
   setting, and use the latest official figure.
5. Enough, taking the first that fits. Cause, effect, comparison or general
   statement, with or without a number: one systematic review or meta-analysis
   (not one that calls its own evidence weak or biased), or two [PEER] sources
   with different authors and data. Descriptive figure or trend: one original
   [DATA] or [PEER] source, or the organisation's own [RECORD]. Legal rule,
   official decision or an organisation's own act: the original [RECORD], and
   no scholarly search is needed. Only sources that test or measure the claim
   count. Contrary research is a result, not a gap. Research below the bar is
   kept and reported at its real strength.
6. Only if research is not enough: log the queries and why, then use
   high-reputation news, tagged [NEWS] (original reporting, published standards
   and corrections, for example Reuters, AP, AFP, BBC, Financial Times; no
   opinion or sponsored pieces). News shows that something happened or was
   said, not cause or effect.
7. Still nothing: write NOT FOUND.

Return for each claim: finding (supported / supported with limits /
contradicted / inconclusive / NOT FOUND), tag, "Author (year). Title. Venue.
DOI or URL", full, partial or abstract only, and the gap log for any claim that
used news, stayed below the bar or was NOT FOUND.
```

## Stacked on other skills

**mrt-research-proven**

- The block above replaces its method rule on which sources to prefer.
- A claim backed only by excluded sources is NO DIRECT EVIDENCE. So is a cause
  or effectiveness claim backed only by news.

**mrt-research-assignment**

- Research step: this replaces "prefer primary sources, support with press".
  Company pages and reports are `[RECORD]` (about the company only); vendor
  press releases and trade press are excluded.
- In `facts-digest.md`, add the tier tag to each fact next to its status and
  source-type tag.
- Verify step: also produce the report of step 6.

## Cleaning an existing draft

1. List every cited source and tag it.
2. For each claim on an excluded source, run steps 1 to 5.
3. Replace the source, soften the claim, or mark it NOT FOUND.
4. Show each change as before → after and wait for approval. Approved text
   never changes silently.

## Rules

- Never loosen the policy to get finished. Only the user can, by naming the
  source or source type; record that in the report.
- Never cite a source that was not opened.
- Never present a source as stronger than it is: a magazine is not a journal,
  and a news story about a study is not the study.
- Fewer claims that are backed beat a full page of weak ones.

## Done when

- Every cited source is in an allowed tier (or required by the instructor), was
  opened, and appears in the ledger.
- Every `[NEWS]` use has a logged gap.
- No excluded source supports anything.
- Every claim below the bar is worded at its real strength, and every NOT FOUND
  claim is softened or dropped and reported.
