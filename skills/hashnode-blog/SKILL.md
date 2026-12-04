---
name: hashnode-blog
description: Plan, outline, and draft a technical developer blog post formatted cleanly for Hashnode. Use when starting a new Hashnode article from scratch, turning engineering notes or code into a structured blog post, or rewriting a rough draft into a sharp practitioner voice with Hashnode-safe Markdown.
---

# Hashnode blog writer

Turn engineering work, debugging sessions, benchmarks, or architecture decisions into a complete, Hashnode-ready Markdown draft.

## Workflow

### Step 1. Lock the angle and proof

Pick an angle that survives developer skepticism: a real production incident, a concrete benchmark, a build log with working code, or a clear technical tradeoff.

- Write a one-sentence thesis naming the specific claim or tension.
- List at least 3 concrete proof points you will include: commands, wire or log output, benchmark numbers, latency or cost deltas, or a public GitHub repo.
- Skip generic overview topics ("What is X", "Top 10 Tools in 2026"). Those underperform 3.75x in Hashnode's feed compared to first-hand engineering posts.

**Done when:** Thesis, target reader, and 3+ concrete proof artifacts are defined.

### Step 2. Build a flat, scannable outline

- **Target depth:** 1,200 to 2,200 words (6 to 12 minute read) for standard technical posts; go longer only when every section adds new code, data, or architecture detail.
- **Heading structure:** Start body sections at **H2** (reserve H1 for the article title). Aim for 5 to 8 clear H2s with minimal H3 nesting. Phrase 2 to 3 H2s as direct developer questions.
- **Top TL;DR:** Add a 3 to 5 bullet TL;DR near the top on posts over 1,000 words.
- **Structured elements:** Plan at least one comparison or tradeoff table, and a 3 to 5 item FAQ section at the end for reference or guide posts.

**Done when:** Every H2 maps to a distinct proof point, table, or code snippet with zero filler sections.

### Step 3. Draft in a practitioner voice

Write like an engineer explaining what actually happened to another engineer:

- **Sentence 1 hook:** Open immediately with the incident, contradiction, command, or measured surprise. Skip throat-clearing preambles.
- **Voice and rhythm:** Use first-person practitioner voice ("I tested", "we hit") paired with direct second-person ("when you run"). Keep average sentence length around 14 to 16 words.
- **Direct-answer leads:** Under every question-shaped H2, state the direct answer in the first 1 to 2 sentences before explaining caveats.
- **Quantified claims:** Replace vague adjectives with measured numbers (latencies, memory, error codes, costs, timelines) and cite 3+ primary external sources (docs, specs, papers, repos).
- **Comment-triggering ending:** Close with one specific technical question tied to the post's core tradeoff.

**Done when:** Every section has verifiable technical detail and the closing paragraph ends on a specific reader question.

### Step 4. Format Markdown for Hashnode's editor

Apply these Hashnode-specific Markdown rules before handing the draft off to `hashnode-viral` or `hashnode-publish`:

- **Omit YAML frontmatter** (`--- ... ---`) and any top cover-image line (`![](cover.png)`); Hashnode renders the uploaded cover banner above the article automatically.
- **Separate consecutive italic or byline lines with a blank line (`\n\n`).** A single newline merges them into one garbled line in Hashnode's renderer. Format update callouts as blockquotes (`\n\n> *Update (Month Year): ...*`).
- **Keep tables to 3 to 4 columns max.** Wide tables (5+ columns) overflow Hashnode's article column; render wide matrices as a crisp 1600px-wide PNG and follow with a compact 3-column link table.
- **Language-tag every code fence** (`ts`, `python`, `bash`, `sql`, `yaml`) and keep inline snippets focused (link to a GitHub repo for full files).
- **Write descriptive alt text** for every inline image or diagram.

**Done when:** The Markdown file renders cleanly with no frontmatter, no wide overflowing tables, language-tagged code blocks, and descriptive alt text.
