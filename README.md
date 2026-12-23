# Anki Review Load Calculator & Plain-Text TSV Deck Builder

Live browser tool: **[https://timmy-xyz.github.io/](https://timmy-xyz.github.io/)**

A single-file, zero-dependency browser utility (`index.html`, 41 KB, MIT licensed) built to solve two practical flashcard problems before exam season:

1. **SM-2 Daily Review Pile-Up Simulator:** Estimates how many daily card reviews accumulate over 14 to 180 days when adding 5 to 60 new cards a day, accounting for forgotten lapses (`5%` to `35%`) and an optional 10-day pre-exam new-card taper.
2. **Plain-Text & Markdown to Anki `.tsv` Converter:** Parses `Front :: Back`, `Q: / A:`, `Term - Definition`, and `{{c1::cloze}}` lines directly in the browser and exports a tab-separated file with Anki import headers (`#separator:tab`, `#html:false`, `#tags column:3`).

## Why daily reviews pile up

Under a standard SuperMemo SM-2 interval ladder (`1d`, `3d`, `7d`, `17d`, `42d`, `105d`), adding `N` new cards every day means day `t` includes:

- `N` new cards introduced on day `t`
- Surviving cards returning from `t - 1`, `t - 3`, `t - 7`, `t - 17`, and `t - 42`
- Lapsed cards from the previous evening resetting to a 1-day relearning interval

At `30` new cards per day and a `15%` lapse rate, daily workload crosses `200` total reviews per evening within six weeks. Stopping new cards 10 days before the exam drops exam-week card volume by roughly `35%` to `45%`, freeing evening hours for timed past papers.

## Supported plain-text input formats

Paste any mix of the following line formats into the converter:

```text
Osmosis :: Net movement of water molecules across a partially permeable membrane from higher to lower water potential.

Q: State Faraday's law of electromagnetic induction.
A: Induced electromotive force is directly proportional to the rate of change of magnetic flux linkage.

In dynamic equilibrium, {{c1::forward and reverse reaction rates are equal}} in a {{c2::closed system}}.

Price elasticity of demand - Percentage change in quantity demanded divided by percentage change in price.
```

To import into desktop Anki, open `File > Import`, select the downloaded `.tsv` file, and confirm the target deck and note type (`Basic` or `Cloze`).

## Run locally

No build step, bundler, or package install is required. Clone the repository and open `index.html` in any browser:

```bash
git clone https://github.com/TIMMY-xyz/timmy-xyz.github.io.git
```

## Related study tools

- **[StudySort](https://studysort.org/)**: Free browser study guides and note tools with no account required.
- **[Raw Note Organiser](https://studysort.org/notes)**: Paste unstructured class notes or lecture text to generate key terms, flashcards, and practice questions.
- **[194 GCSE and A-Level Study Guides](https://studysort.org/study-guides)**: Definitions, interactive science and maths diagrams, flashcards, and mark-scheme questions across 12 subjects.
- **[Interactive Forgetting Curve](https://studysort.org/tools/forgetting-curve)** and **[Spaced Repetition Topic Planner](https://studysort.org/tools/spaced-repetition-planner)**.
- **[Free Browser Flashcard Tool Comparison](https://studysort.org/compare/quizlet-alternative)**.

## License

Released under the [MIT License](./LICENSE).
