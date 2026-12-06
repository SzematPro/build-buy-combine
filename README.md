<p align="center"><a href="https://szemat.pro/en/resources/build-buy-combine/"><img src="assets/cover-en.jpg" alt="Tabletop model on concrete: a road with a green light line splits into three, toward a house under construction, a newly delivered prefabricated module and a module with a wooden extension." width="100%"></a></p>
<p align="center"><sub>AI-generated image.</sub></p>

# Build, buy or combine: a decision map

**A manual for executive committees. What changed with AI and what didn't.**

Edition 1.0 · December 2026 · 62 pages · English and Spanish · Free to read

[Download the PDF](pdf/build-buy-combine-ed1.0-en.pdf) · [Read the article](https://szemat.pro/en/writing/build-buy-combine/) · [Manual page](https://szemat.pro/en/resources/build-buy-combine/) · [Leer en español](README.es.md)

Do not pick one path for the whole system. Buy what is the same across the industry and build only what sets your company apart, and only if someone can sustain it. For each piece, you are deciding who the business ends up depending on and what that dependency costs over the years. AI made the first version cheaper; it did not change the decisions that come after it.

## Download

| Language | File | Pages | Size | SHA-256 |
|---|---|---|---|---|
| English | [build-buy-combine-ed1.0-en.pdf](pdf/build-buy-combine-ed1.0-en.pdf) | 62 | 3.1 MB | `08b0bc7512e90d9820c7e80737fbef46c36e5b304c6af166d28f4fa376219293` |
| Spanish | [build-buy-combine-ed1.0-es.pdf](pdf/build-buy-combine-ed1.0-es.pdf) | 62 | 3.1 MB | `067517cbf0f74603087bef06a719e424f27c159ca3f417340b8c1f1c2ecbfe17` |

<p align="center"><a href="pdf/build-buy-combine-ed1.0-en.pdf"><img src="assets/manual-cover-en.jpg" alt="Cover of the manual Build, buy or combine" width="260"></a>&nbsp;&nbsp;<a href="pdf/build-buy-combine-ed1.0-es.pdf"><img src="assets/manual-cover-es.jpg" alt="Cover of the manual Construir, comprar o combinar" width="260"></a></p>
<p align="center"><sub>Manual covers, English and Spanish editions. AI-generated images.</sub></p>

These are the same files, byte for byte, that [the manual page on szemat.pro](https://szemat.pro/en/resources/build-buy-combine/) serves. To check a copy:

```bash
sha256sum -c SHA256SUMS
```

## The short version

### Three paths, decided piece by piece

In practice the decision takes three forms: buy and right-size the contract, combine with an in-house layer, or build everything. Combining means buying the system of record and building on top of it only what sets the company apart. The in-house layer reads what it needs and writes little. Building everything can be the right call when the use is narrow or the process is genuinely different, as long as it is treated as a product with an owner and not as a project that gets closed.

| Criterion | Build | Buy | Combine |
|---|---|---|---|
| Fits when | The process sets the company apart, or the use is narrow | The capability is the same across the industry | The core is standard and you run your own logic on your own data |
| Warning sign | Changes reach production that nobody can explain | Paying for features nobody uses | Integrations or agents writing to the system with no owner |
| Key question | Who else understands it, besides whoever built it? | Can we export the complete data today and load it into another system? | What is ours and what is the vendor's, in writing? |

*The manual's framework, in compact form; the criterion of buying what is the same across the industry and adapting the process to the software is adapted from Martin Fowler [1].*

### Three ways to build with AI

If a piece is built, the manual distinguishes three modes of building it with AI. Each one puts cost and risk in a different place.

| Criterion | Vibe coding | AI-accelerated development | Agentic software factory |
|---|---|---|---|
| Who writes | The model | People and agents; a person answers for every change | Agents, against a specification written by people |
| Who reviews | Nobody | A person reviews and tests every change | Automated evaluations; a person decides the risky changes |
| Where the cost sits | Later, in code nobody understands | Up front, in review, tests and an accountable person | In specifying, evaluating, auditing and paying for tokens |
| Control question | Is it kept apart from critical processes? | Did someone review it, test it, and can they explain it? | Can the specification, acceptance and evaluation of the change be reconstructed? |

*The manual's framework, based on Simon Willison (2025 and 2026) [2] [3], Dan Shapiro (2026) [4], the Thoughtworks Technology Radar (2026) [5] [6] and the sources cited in the next section [7] [8] [9].*

The difference between the first two modes is whether anyone can explain the code before it reaches production. Andrej Karpathy coined "vibe coding" in February 2025, as Simon Willison records [2]. Willison narrowed it down to building software with an LLM without reviewing the code it writes [2]. He also offered a test: if a model wrote the code and someone reviewed it, tested it thoroughly and can explain to someone else how it works, that is software development [2].

Used the other way around, the test works as an alarm. If nobody can explain a change before production, it is vibe coding, even when an engineering team does it.

### What the evidence says so far

The evidence is still partial. The most consistent finding is that speed arrives early and quality depends on the discipline that already existed.

- **DORA 2025.** According to Google's announcement of the report, "AI doesn't fix a team; it amplifies what's already there" [10]. With nearly 5,000 professionals surveyed (4,867 responses), 90% of respondents already use AI at work; adoption is associated with higher delivery throughput and is still associated with lower stability [10] [11]. It is a survey, so it shows associations.
- **He et al. (MSR 2026).** Across 806 open source projects that adopted Cursor, velocity rose only during the first two months [12]. Static analysis warnings (+30%) and code complexity (+42% according to the study's main table), by contrast, rose persistently [12].
- **Becker et al. (METR, 2025).** In a randomized trial with 16 experienced open source developers and 246 tasks, allowing AI made tasks take 19% longer, although the developers afterwards estimated they had been 20% faster [13]. In February 2026, METR reported that its follow-up gave no reliable signal, because of selection bias [13].

### The chain test

An agentic software factory is a way of building in which AI agents write the code against specifications written by people, with automated evaluations and a person who decides the risky changes. It moves human oversight from each line of code to the system that produces the code, as Simon Willison describes it [7]. The industry is starting to call it that, the name used in a BCG Platinion article [8] and in an article by Gergely Orosz [9].

An agentic software factory holds up if, for every change, anyone on the team can reconstruct three links. This is the chain test.

1. Which specification asked for the change.
2. Who decided to accept it: a person or, for low-risk changes, the rule a person approved.
3. Which evaluation validated it.

Perhaps no one has read every line, but the chain still has to be complete. If it breaks at any of its three points, the result behaves like vibe coding at higher volume. The test is necessary, not sufficient: it shows who answered for the change, not that the specification was right or the evaluation demanding. It is the manual's own formulation, adapted from Willison's test [2] and his question about how to prove that software works [7].

### What protects you either way

Three things protect you whether you buy or build: current documentation, an exit tested at least once, and your own test cases, run before every model change.

## Thirteen questions before approving

Thirteen questions to ask before approving a build, a renewal or a replacement.

1. Does this capability set us apart, or is it the same across the industry?
2. Who is the named owner, on the product side and on the engineering side, and who else understands the system?
3. What does each path cost over three years, including people's hours, tokens, the exit cost, taxes and a range for the exchange rate?
4. Can we export the complete data today and load it into another system? Have we ever tested it?
5. Which integrations or AI agents read from or write to the system, with what permissions, what external content do they read, who approves anything irreversible and who can stop them?
6. Which vendors and agents process our customers' data, in which countries, under what contract, and can any of them use it to train their models?
7. If we build with agents, can we reconstruct for each change which specification asked for it, who accepted it and which evaluation validated it?
8. If we use AI to build, do we have the contractual text of the vendor's coverage against copyright claims, and a record of which parts a person wrote or reviewed?
9. What happens to this piece if the provider retires the AI model it uses, raises the price or changes owners, and until what date can we give notice of non-renewal?
10. Do we have an AI stance the team knows, and an inventory that includes what is used without approval?
11. How much time and training does the team adopting the change need?
12. Which date and which events force us to revisit this decision, with which metrics measured before and after, and who watches them?
13. What success criterion, with what threshold, did we agree in writing before deciding, and what result would make us reverse the decision?

AI made the first version cheaper. It made none of these decisions cheaper. Hold an internal app to the same standard as a subscription: a named owner, a visible cost in the same inventory, and a date on which someone checks whether it is still worth it.

## What the full manual covers

This page is a short version of the article. The manual develops each section for executive committees, with the accounting and tax treatment, the clauses to request when buying, agent operations and a glossary.

1. Decision map
2. The decision question
3. Three modes of building with AI
4. AI governance and security
5. Owner, know-how and talent
6. Costs over time
7. Data, contracts and intellectual property
8. Migrations, the model provider and continuity
9. How to tell whether the decision worked
10. Committee checklist

It opens with an executive summary and a reading guide by role, and closes with frequently asked questions, a glossary and the complete list of sources.

## Read more

- [Build, buy or combine software with AI?](https://szemat.pro/en/writing/build-buy-combine/): the full article, with its 33 sources.
- [The manual page](https://szemat.pro/en/resources/build-buy-combine/): download, license and corrections.
- [The AI Discovery Sprint](https://szemat.pro/en/discovery/): for organizations that need to make this decision against a written criterion before building or buying.
- [The method page](https://szemat.pro/en/method/): the author's working method, Production Gate.

## License

© 2026 Waldemar Szemat. All rights reserved. This is not an open source repository: the manual, this summary and the images are published here by their author and remain under the license printed on pages 2 and 3 of the manual and reproduced in [LICENSE.md](LICENSE.md) (Spanish original in [LICENCIA.md](LICENCIA.md), which prevails).

In short: you may read the manual, store it, print it, use and share it inside your organization, quote brief excerpts with attribution, and share the link to the manual page. Republishing the file or handing it to people outside your organization requires the author's written permission. The license text governs; this paragraph is only a summary.

GitHub's Terms of Service allow its users to view and fork public repositories on GitHub. That permission comes from GitHub's terms and is limited to GitHub; it does not extend the license.

## Corrections

If you find an error, report it through the contact form on [the manual page](https://szemat.pro/en/resources/build-buy-combine/). Corrections are published on that page. Issues are disabled in this repository so that errata have a single place.

## How to cite

Waldemar Szemat, *Build, buy or combine: a decision map*, edition 1.0, December 2026, <https://szemat.pro/en/resources/build-buy-combine/>.

GitHub's "Cite this repository" button reads [CITATION.cff](CITATION.cff).

## Sources

All sources were accessed on December 4, 2026. The numbering follows the order of first appearance on this page. The article and the manual carry their own complete lists.

1. Martin Fowler, "UtilityVsStrategicDichotomy", martinfowler.com, July 29, 2010 (updated April 7, 2016), paragraphs 7 and 9, <https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html>.
2. Simon Willison, "Not all AI-assisted programming is vibe coding (but vibe coding rocks)", simonwillison.net, March 19, 2025, introduction (Andrej Karpathy's post of February 2025, reproduced as a quotation, and definition) and section "Using LLMs for code responsibly is not vibe coding", paragraph 5, <https://simonwillison.net/2025/Mar/19/vibe-coding/>. Karpathy's original post on X was not opened.
3. Simon Willison, "Writing about Agentic Engineering Patterns", simonwillison.net, February 23, 2026, paragraph 4, <https://simonwillison.net/2026/Feb/23/agentic-engineering-patterns/>.
4. Dan Shapiro, "The Five Levels: from Spicy Autocomplete to the Dark Factory", danshapiro.com, January 23, 2026, description of level 4 and level 5 (paragraph beginning "Why Dark?"), <https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/>.
5. Thoughtworks, "Codebase cognitive debt", Technology Radar, April 15, 2026, entry "Apr 2026 / Caution", paragraph 1, <https://www.thoughtworks.com/en-us/radar/techniques/codebase-cognitive-debt>.
6. Thoughtworks, "AI-accelerated shadow IT", Technology Radar, updated November 4, 2026, entries "Apr 2026 / Caution" (paragraph 2) and "Nov 2026 / Caution", and the entry history (from "Apr 2025 / Hold"), <https://www.thoughtworks.com/en-us/radar/techniques/ai-accelerated-shadow-it>.
7. Simon Willison, "How StrongDM's AI team build serious software without even looking at the code", simonwillison.net, February 7, 2026, paragraph 1, paragraphs preceding "A glimpse of the future?" and section "Wait, $1,000/day per engineer?", paragraph 2, <https://simonwillison.net/2026/Feb/7/software-factory/>.
8. J. Engesser, A. Griewel, S. Ley et al. (BCG Platinion), "The Agentic Software Factory", March 26, 2026, section "Engineering Trust: How the Factory Addresses Its Own Risks", bullet "Accountability by design", <https://www.bcgplatinion.com/insights/the-agentic-software-factory>. Commercial content.
9. Gergely Orosz, "Inside OpenAI's agentic software factory", The Pragmatic Engineer, September 15, 2026, section "3. OpenAI's agentic software factory", steps 5 and 6 (free-access part), <https://newsletter.pragmaticengineer.com/p/openai-software-factory>.
10. Nathen Harvey and Derek DeBellis, "Announcing the 2025 DORA Report: State of AI-Assisted Software Development", Google Cloud Blog, September 23, 2025, paragraphs 1 and 2 and section "AI, the great amplifier", <https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report>.
11. DORA (Google Cloud), "State of AI-assisted Software Development 2025", report, v. 2025.2, September 2025, p. 3 (executive summary), p. 4 (key findings), p. 50 (AI capabilities model) and p. 103 (sample demographics), <https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf>.
12. Hao He, Courtney Miller, Shyam Agarwal, Christian Kästner and Bogdan Vasilescu, "Speed at the Cost of Quality: How Cursor AI Increases Short-Term Velocity and Long-Term Complexity in Open-Source Projects", MSR 2026, arXiv:2511.04427v3, January 26, 2026, p. 2 (Section 1), p. 7 (Table 2) and p. 8 (Sections 4.1.1 and 4.1.2), <https://arxiv.org/abs/2511.04427>.
13. Joel Becker, Nate Rush, Elizabeth Barnes and David Rein (METR), "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity", preprint, arXiv:2507.09089v2, July 25, 2025, abstract (16 developers, 246 tasks, 19% longer completion time with AI and developers' after-the-fact estimate of 20% shorter), <https://arxiv.org/abs/2507.09089>. Update: Joel Becker, Nate Rush, Tom Cunningham, David Rein and Khalid Mahamud, "We are Changing our Developer Productivity Experiment Design", METR, February 24, 2026, opening summary, <https://metr.org/blog/2026-02-24-uplift-update/>; there METR describes the data from its new experiment as "an unreliable signal" because of selection effects.

*This page contains general information and personal opinions, provided for informational purposes only; it is not legal, accounting, tax, financial or security advice for any specific situation. Information current as of December 4, 2026.*
