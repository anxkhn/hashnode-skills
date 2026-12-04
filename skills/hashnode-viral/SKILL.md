---
name: hashnode-viral
description: Optimize a developer blog post to rank at the top of Hashnode's feed, Google Search, and AI answer engines (ChatGPT, Perplexity). Use when auditing or upgrading a draft's title, subtitle, 5-tag selection, technical SEO/AEO metadata, cover image spec, or engagement hooks based on empirical Top 100 Hashnode benchmarks.
---

# Hashnode viral & SEO/AEO optimizer

Audit and upgrade a blog draft so it triggers Hashnode's actual ranking levers (authenticated comments and upvotes) and gets cited by Google Search and AI answer engines. Grounded in an empirical teardown of 9,517 Hashnode posts (Top 100 vs. 120 zero-engagement baseline).

## Reference files

- [`references/hashnode-benchmarks.md`](references/hashnode-benchmarks.md): Empirical benchmarks from the Top 100 Hashnode posts (ranking signals, title archetypes, 5-tag pairings, depth, tone metrics).
- [`references/seo-aeo-checklist.md`](references/seo-aeo-checklist.md): Pre-publish technical SEO and Answer Engine Optimization (AEO) checklist.

## Workflow

### Step 1. Diagnose the draft against Top 100 benchmarks

Read [`references/hashnode-benchmarks.md`](references/hashnode-benchmarks.md) and score the draft on the highest-leverage differentiators:

- **Title tension:** Does it use a high-performing frame (contrarian/warning, technical debate/benchmark, first-person build with scope, or sharp question) instead of a generic year-stuffed listicle?
- **Subtitle scope:** Does the subtitle state concrete proof rather than repeating the title?
- **Engagement hooks:** Does sentence 1 hook immediately, and does the ending ask one specific, debatable question to trigger comments?
- **Extractable structure:** Does it include a top TL;DR (if > 1,000 words), flat H2s, at least one comparison table, 3+ primary links, and an FAQ section where relevant?

**Done when:** You have a concrete gap list ranked by impact.

### Step 2. Package title, subtitle, slug, SEO fields, and 5 tags

Produce the exact metadata block ready for Hashnode's Discovery settings:

1. **Display title (55 to 70 chars, ~9 to 12 words):** Sharp, concrete, tension-driven. Offer 3 strong variants if the current title is weak.
2. **Subtitle (1 to 2 sentences):** Names the concrete scope, mechanism, or benchmark proof.
3. **Slug (4 to 8 words):** Lowercase, hyphenated, primary search keyword front-loaded, filler stripped.
4. **SEO title (<= 60 chars):** Search-intent optimized; customize separately from display title when the feed title is longer or punchier.
5. **SEO description (140 to 155 chars):** Names problem, mechanism, and outcome without mid-sentence truncation.
6. **Exactly 5 active tags:** 2 broad discovery tags + 2 mid-tier domain tags + 1 specific tool/topic tag (avoid tag-stuffing 8+ tags).
7. **Cover image brief (1200x630 / 16:9):** High-contrast diagram, UI result, or clean typographic card readable at small feed-card size (mandatory for Hashnode homepage placement).

**Done when:** All 7 metadata fields are finalized and within character/count bounds.

### Step 3. Upgrade the opening, AEO blocks, and closing CTA

Apply targeted edits directly to the draft:

- Tighten the opening 3 lines to cut preamble and lead with concrete stakes or data.
- Ensure every question-shaped H2 starts with a direct 1 to 2 sentence answer for AI-engine quotation.
- Add or sharpen the comparison table, TL;DR, and FAQ block where missing.
- Rewrite the closing paragraph so it ends on one specific technical question readers want to answer in Hashnode comments.

**Done when:** The draft reads crisply (median ~14 to 16 words per sentence), quantifies claims with real numbers, and invites discussion.

### Step 4. Pass the SEO/AEO pre-publish gate

Open [`references/seo-aeo-checklist.md`](references/seo-aeo-checklist.md) and verify every checkbox item (metadata, canonical URL, heading structure, AEO extractables, links, alt text, code fences). Fix any remaining misses before handing off to `hashnode-publish`.

**Done when:** Every checklist item passes.
