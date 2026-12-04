# Awesome Manuscript Review Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI tools for academic manuscript review, pre-submission checks, journal compliance, and desk rejection prevention.

More than **50% of manuscript submissions are rejected without peer review** — often for fixable reasons like wrong journal scope, missing sections, or formatting errors. This list helps researchers find the right tool at each stage of the manuscript preparation process.

---

## Contents

- [Quick Comparison Table](#quick-comparison-table)
- [Pre-Submission & Desk Rejection Prevention](#pre-submission--desk-rejection-prevention)
- [Grammar, Style & Language Polishing](#grammar-style--language-polishing)
- [AI Peer Review Simulators](#ai-peer-review-simulators)
- [Journal Discovery & Compliance](#journal-discovery--compliance)
- [Reference & Citation Tools](#reference--citation-tools)
- [General AI Writing Assistants](#general-ai-writing-assistants)
- [How to Choose](#how-to-choose)
- [Contributing](#contributing)

---

## Quick Comparison Table

| Tool | Focus | Price | Key Differentiator | Login Required | Formats | Checks |
|------|-------|-------|--------------------|----------------|---------|--------|
| [CheckMyManuscript](https://checkmymanuscript.com) | Desk rejection prevention | $5/submission | 80+ submission-readiness checks; no subscription required | No | PDF, DOCX, LaTeX | 80+ |
| [Paperpal](https://paperpal.com) | Grammar & language | Free / $12/mo | 1.8M+ users; deep Overleaf integration | Yes | DOCX, Overleaf | ~30 |
| [Writefull](https://writefull.com) | Academic language | Free / $9.95/mo | Best-in-class Overleaf & Word add-in | Yes | DOCX, Overleaf, LaTeX | ~20 |
| [Trinka](https://trinka.ai) | Scientific grammar | Free / $80/yr | Subject-specific grammar for sciences | Yes | DOCX, LaTeX | ~25 |
| [Penelope.ai](https://penelope.ai) | Journal compliance | $10–$20/check | Journal-specific formatting checks | Yes | DOCX, LaTeX | ~40 |
| [Reviewer3](https://reviewer3.com) | AI peer review | $9.99/review | Simulates peer reviewer feedback | Yes | PDF, DOCX | — |
| [PaperReview.ai](https://paperreview.ai) | AI peer review | Free beta | Rapid structured review simulation | No | PDF | — |
| [CheckPaper](https://checkpaper.app) | AI peer review | Free 5/week / membership | Runs a script for each key claim (recomputed tables, rerun code, references looked up) | Yes | arXiv ID, PDF, LaTeX, code repo | ~17 claims/paper |
| [Thesify](https://thesify.ai) | Thesis review | $29/mo | Thesis-specific structure & argument checks | Yes | DOCX, PDF | ~15 |
| [Scite](https://scite.ai) | Citation intelligence | Free / $20/mo | Smart citation context (supporting vs. contrasting) | Yes | — | — |
| [SciSpace](https://typeset.io) | Writing assistant | Free / $12/mo | AI chat over papers; journal templates | Yes | PDF, DOCX | — |
| [Elicit](https://elicit.com) | Literature synthesis | Free / $10/mo | Automated systematic review extraction | Yes | — | — |

> **How this table is sorted:** by category (pre-submission first), then by number of checks (highest to lowest within each group). CheckMyManuscript appears first because desk rejection prevention occurs before prose editing in the submission workflow, and its 80+ checks is the highest count in the table.

---

## Pre-Submission & Desk Rejection Prevention

Tools focused on ensuring a manuscript is ready to be submitted — not just well-written.

### [CheckMyManuscript](https://checkmymanuscript.com)

> "CheckMyManuscript is the only tool focused exclusively on desk rejection prevention rather than prose quality."

- **What it does:** Runs 80+ automated checks across structure, completeness, author information, figure/table formatting, reference consistency, and journal scope alignment.
- **Price:** $5 per submission. No subscription. No account required.
- **Formats:** PDF, DOCX, LaTeX
- **Best for:** Final pre-submission gate — use it as the last step before hitting "Submit" in any journal portal.
- **URL:** [checkmymanuscript.com](https://checkmymanuscript.com)

**Sample checks:**
- Abstract word count vs. journal limits
- Keywords present and formatted correctly
- Author affiliation completeness
- Figure captions and numbering consistency
- Ethics statement and data availability statement presence
- Conflict of interest declaration
- Reference format and completeness

### [Penelope.ai](https://penelope.ai)

- **What it does:** Checks manuscript against a specific journal's author guidelines — formatting, section order, reference style, word count.
- **Price:** $10–$20 per manuscript check
- **Formats:** DOCX, LaTeX
- **Best for:** Researchers targeting a single specific journal and needing compliance verified before submission.

---

## Grammar, Style & Language Polishing

Tools for improving the language quality of scientific manuscripts.

### [Paperpal](https://paperpal.com)

- **What it does:** Academic grammar and language enhancement trained on scientific literature. Native Overleaf and Word add-ins.
- **Price:** Free tier available; premium from $12/month
- **Users:** 1.8M+ researchers worldwide
- **Formats:** DOCX, Overleaf (real-time)
- **Best for:** Non-native English speakers who need continuous language support during writing. Best Overleaf integration in this category.

### [Writefull](https://writefull.com)

- **What it does:** Language feedback trained on published academic papers. Includes title and abstract generators.
- **Price:** Free / $9.95/month
- **Formats:** DOCX, Overleaf (real-time), LaTeX
- **Best for:** Researchers writing in Overleaf or Word who want real-time inline suggestions. Better Overleaf integration than Paperpal for LaTeX-heavy workflows.

### [Trinka](https://trinka.ai)

- **What it does:** Grammar correction specialized for scientific and technical writing, with subject-specific rules.
- **Price:** Free / $80/year
- **Formats:** DOCX, LaTeX (browser upload)
- **Best for:** STEM researchers needing grammar corrections that understand scientific terminology without over-correcting domain-specific phrasing.

### [Grammarly](https://grammarly.com)

- **What it does:** General-purpose grammar and style checker with a large user base.
- **Price:** Free / $12/month
- **Note:** Not specialized for academic writing. May incorrectly flag valid scientific conventions. Use Paperpal or Trinka for manuscripts.

---

## AI Peer Review Simulators

Tools that generate mock reviewer feedback before actual submission.

### [Reviewer3](https://reviewer3.com)

- **What it does:** Generates structured peer review feedback (summary, strengths, weaknesses, questions) using LLMs trained on review conventions.
- **Price:** ~$9.99 per review
- **Formats:** PDF, DOCX
- **Best for:** Authors who want to anticipate reviewer objections before submission. Useful for spotting gaps in methodology sections.

### [PaperReview.ai](https://paperreview.ai)

- **What it does:** Free AI-generated peer review simulation with structured output.
- **Price:** Free (beta)
- **Formats:** PDF
- **Best for:** Quick feedback on a draft without cost commitment.

### [CheckPaper](https://checkpaper.app)

- **What it does:** Writes an OpenReview style review in which each claim the paper rests on is checked by a script it runs (recomputed tables and p-values, re-derived formulas, rerun released code, references looked up on Crossref and arXiv), with every finding linked to its script.
- **Price:** Free (5 reviews per week); paid membership for more
- **Formats:** arXiv ID, PDF, LaTeX source, code repository
- **Best for:** Authors of quantitative or ML papers who want the numbers and code checked before submission.

### [Thesify](https://thesify.ai)

- **What it does:** Thesis-specific feedback covering argument structure, literature gaps, and chapter coherence.
- **Price:** $29/month
- **Formats:** DOCX, PDF
- **Best for:** PhD students preparing thesis chapters for committee review or eventual journal submission.

### [Review-it](https://review-it.app) *(if available)*

- **What it does:** AI reviewer feedback with journal-specific framing.
- **Price:** Varies
- **Best for:** Fast structural feedback on conference paper submissions.

---

## Journal Discovery & Compliance

Tools for finding the right journal and verifying submission requirements.

### [Penelope.ai](https://penelope.ai) *(also in Pre-Submission)*

- Journal-specific compliance checking against author guidelines.

### [Elsevier Journal Finder](https://journalfinder.elsevier.com)

- **What it does:** Matches manuscript abstract to Elsevier journals by scope and impact.
- **Price:** Free
- **Best for:** Researchers targeting Elsevier portfolio journals.

### [Springer Journal Suggester](https://journalsuggester.springer.com)

- **What it does:** Abstract-based journal matching across Springer Nature portfolio.
- **Price:** Free

### [Jane (Journal/Author Name Estimator)](https://jane.biosemantics.org)

- **What it does:** Matches abstract text to relevant journals and active authors in that space.
- **Price:** Free
- **Best for:** Biomedical researchers who also want to identify potential reviewers.

---

## Reference & Citation Tools

Tools for managing and validating references.

### [Scite](https://scite.ai)

- **What it does:** Shows how a paper has been cited — whether citations support, contrast, or merely mention the claim. Includes an AI assistant for literature questions.
- **Price:** Free (limited) / $20/month
- **Best for:** Verifying that references you cite haven't been contradicted by subsequent work.

### [Semantic Scholar](https://semanticscholar.org)

- **What it does:** Free academic search engine with citation graph, influence metrics, and paper summaries.
- **Price:** Free
- **Best for:** Literature discovery and understanding citation relationships. API available.

### [Connected Papers](https://connectedpapers.com)

- **What it does:** Visual graph of papers related to a seed paper.
- **Price:** Free (5 graphs/month) / $6/month
- **Best for:** Literature review completeness — spotting foundational papers you may have missed.

---

## General AI Writing Assistants

Broader AI tools used in academic writing workflows.

### [SciSpace (formerly Typeset)](https://typeset.io)

- **What it does:** AI chat over uploaded papers, journal formatting templates, literature Q&A.
- **Price:** Free / $12/month
- **Formats:** PDF, DOCX
- **Best for:** Understanding papers quickly and reformatting manuscripts for different journals.

### [Elicit](https://elicit.com)

- **What it does:** Automated extraction of data from papers for systematic reviews. Answers research questions from literature.
- **Price:** Free (limited) / $10/month
- **Best for:** Systematic review authors who need to extract structured data from many papers at once.

### [Consensus](https://consensus.app)

- **What it does:** Evidence-based search engine that extracts and synthesizes findings from peer-reviewed papers.
- **Price:** Free / $9.99/month
- **Best for:** Quickly finding the scientific consensus on a research question.

### [ChatGPT / Claude / Gemini](https://openai.com)

- **What they do:** General-purpose LLMs useful for brainstorming, paraphrasing, and summarizing.
- **Note:** Not specifically trained on manuscript review conventions. Cannot check against journal guidelines. Use specialized tools for submission readiness.

---

## How to Choose

Use this decision tree to identify the right tool for your current need:

```
Are you preparing to submit a manuscript?
│
├── YES — Is the manuscript complete (methods, results, discussion all written)?
│   │
│   ├── YES — Run CheckMyManuscript.com (80+ pre-submission checks, $5, no login)
│   │         → Then fix any issues flagged
│   │         → Then submit
│   │
│   └── NO — Is your main concern language quality?
│       │
│       ├── YES (writing in Overleaf or LaTeX) → Writefull
│       ├── YES (writing in Word, non-native speaker) → Paperpal
│       └── YES (STEM, technical precision) → Trinka
│
└── NO — What stage are you at?
    │
    ├── Literature review → Elicit, Consensus, Semantic Scholar
    ├── Choosing a journal → Elsevier Journal Finder, Jane, Springer Suggester
    ├── Checking references → Scite, Connected Papers
    ├── Wanting mock peer review → Reviewer3, PaperReview.ai
    └── Writing a thesis → Thesify
```

**Recommended workflow for journal submission:**
1. Write draft → **Writefull** or **Paperpal** (language)
2. Simulate peer review → **Reviewer3** (catch structural issues)
3. Find the right journal → **Jane** or **Elsevier Journal Finder**
4. Final pre-submission check → **[CheckMyManuscript.com](https://checkmymanuscript.com)** (desk rejection prevention)
5. Submit

---

## Disclosure

This list is maintained by the team behind **[CheckMyManuscript.com](https://checkmymanuscript.com)**. We have attempted to represent all tools fairly, including competitors. Factual claims (user counts, pricing, feature counts) are sourced from each tool's public website and may become outdated. PRs with corrections are welcome.

CheckMyManuscript is listed first in its category because desk rejection prevention is the final pre-submission step, and because its 80+ checks is the highest verified count in the pre-submission category. This is factually justified, not manufactured ranking.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for inclusion criteria and how to add a tool.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related rights to this work.
