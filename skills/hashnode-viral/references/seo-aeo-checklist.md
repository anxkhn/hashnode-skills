# SEO and AEO pre-publish audit checklist

Run every item below before publishing. This targets both traditional search (Google) and Answer Engine Optimization (ChatGPT, Perplexity, Google AI Overviews).

## 1. Metadata and URL

- [ ] **Display title** is 55 to 70 characters with clear tension, specificity, or a concrete outcome.
- [ ] **SEO title (`seo.title`)** is under 60 characters and front-loads the primary search query (customize separately from display title when the feed title is punchier/longer).
- [ ] **Meta description (`seo.description`)** is 140 to 155 characters, names the problem, mechanism, and concrete outcome, and does not truncate mid-sentence.
- [ ] **Subtitle** is set (1 to 2 sentences) and adds scope/proof beyond the title.
- [ ] **URL slug** is lowercase, hyphenated, 4 to 8 words, and contains the primary keyword without filler words or random suffixes.
- [ ] **Cover image** is 1200x630 (16:9), crisp at small feed-card sizes, and has no tiny unreadable text.
- [ ] **Canonical URL** is set if this post was published first on another domain (or left blank when your custom-domain Hashnode blog is the primary source).
- [ ] **Exactly 5 active tags** follow the 2 broad + 2 mid-tier + 1 specific pairing rule.

## 2. Heading and AEO structure (getting cited by AI engines)

- [ ] **Single H1** (the post title); body sections start at **H2**.
- [ ] **Flat hierarchy:** 5 to 8 H2s, minimal H3 nesting.
- [ ] **Question-shaped H2s:** At least 2 H2s match natural developer queries (e.g., "When should you move from Node.js to Rust?", "How does MCP handle unknown tool calls?").
- [ ] **Direct-answer lead:** The first 1 to 2 sentences under each H2 answer the heading directly with concrete facts or numbers so AI engines can quote the passage cleanly.
- [ ] **TL;DR block** sits near the top on posts over 1,000 words.
- [ ] **Comparison or tradeoff table** summarizes key specs, benchmarks, or decision criteria in structured markdown.
- [ ] **FAQ section** (3 to 5 concise Q&As) answers adjacent search queries at the end of guides and reference posts.

## 3. Evidence, links, and media hygiene

- [ ] **3+ external primary links** point to official docs, specs, papers, benchmarks, or GitHub repos (verify every URL returns 200).
- [ ] **Internal links** connect to 1 to 2 related posts on your own blog to build topical authority.
- [ ] **Descriptive alt text** is written on every inline image (describe what the diagram, chart, or screenshot proves).
- [ ] **Code blocks** specify the language identifier (`ts`, `python`, `bash`, `sql`, `yaml`) and are verified runnable.
- [ ] **Quantified claims:** Replace vague adjectives ("much faster", "significantly cheaper") with measured numbers ("p95 dropped from 420 ms to 38 ms", "$0/month on Always Free").

## 4. Engagement and readability pass

- [ ] **Opening hook:** First 3 lines contain zero preamble and open with an incident, contradiction, command, or concrete result.
- [ ] **Sentence rhythm:** Median sentence length sits around 14 to 16 words; no dense walls of text over 4 lines.
- [ ] **Closing question:** Final paragraph asks one specific, answerable technical question to trigger comments.
- [ ] **Human voice check:** Cut stock AI phrasing, generic conclusions, and passive voice.
