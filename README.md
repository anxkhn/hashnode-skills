# hashnode-skills

[![skills.sh](https://img.shields.io/badge/skills.sh-anxkhn%2Fhashnode--skills-000000?style=flat)](https://skills.sh/anxkhn/hashnode-skills)

Agent skills for writing, optimizing, publishing, and maintaining high-ranking developer blogs on Hashnode. Built from an empirical teardown of **9,517 Hashnode posts** (Top 100 vs. 120 zero-engagement baseline, Dec 2025 to Dec 2026) and battle-tested browser publishing workflows.

## Install

Install all four skills in one command (works with Claude Code, OpenCode, Cursor, Codex, Windsurf, Cline, and other Agent Skills clients):

```bash
npx skills add anxkhn/hashnode-skills
```

Or install individual skills:

```bash
npx skills add anxkhn/hashnode-skills --skill hashnode-blog
npx skills add anxkhn/hashnode-skills --skill hashnode-viral
npx skills add anxkhn/hashnode-skills --skill hashnode-publish
npx skills add anxkhn/hashnode-skills --skill hashnode-maintain
```

## Included skills

| Skill | What it does |
| --- | --- |
| `hashnode-blog` | Plan, outline, and draft technical developer blog posts in a sharp practitioner voice with Hashnode-safe Markdown (no frontmatter bleed, flat H2s, table-width guardrails, code fences). |
| `hashnode-viral` | Optimize titles, subtitles, exact 5-tag pairings, technical SEO, and AEO (ChatGPT, Perplexity, Google AI Overviews) using empirical benchmarks from 9,517 Hashnode posts. Includes `references/hashnode-benchmarks.md` and `references/seo-aeo-checklist.md`. |
| `hashnode-publish` | Create, edit, batch-upload inline diagrams and cover banners to Hashnode CDN, configure Discovery metadata (slug, tags, SEO), schedule on Free plans, and verify live custom-domain renders without hitting Hashnode editor pitfalls. |
| `hashnode-maintain` | Inspect live Hashnode analytics, safely read/reply/delete comments on `hashnode.com/posts/...`, run the first-24h engagement loop, syndicate with canonical URLs, and execute day-30/90 freshness updates. Includes `references/post-publish-playbook.md`. |

## Empirical research behind `hashnode-viral`

See [`REPORT.md`](REPORT.md) for the full dataset analysis comparing the Top 100 Hashnode posts against a 120-post zero-engagement baseline:

- **Authenticated comments and upvotes drive Hashnode ranking far more than views.** Baseline posts had higher median views (127.5 vs. 37.5) yet 0 interactions and never surfaced. Author replies increment `responseCount`.
- **Follower count is not a gate.** 87% of Top 100 authors have fewer than 10 Hashnode followers.
- **Biggest differentiators (Top 100 vs. baseline):**
  - Question titles: **5.3x** higher (9.0% vs. 1.7%)
  - Top-of-post TL;DR: **5.2x** higher (13.0% vs. 2.5%)
  - Canonical URL cross-posting: **3.4x** higher (20.0% vs. 5.8%)
  - Contrarian/stance & "How I / How to" titles: **2.2x** higher
  - Closing question to trigger comments: **2.0x** higher (31.0% vs. 15.8%)
  - FAQ section for AEO/search: **10.0%** vs. **0.0%**
  - Exactly 5 focused tags: **50.0%** vs. **23.3%**
  - Year-stuffed listicle titles ("2026"): **3.75x lower** (2.0% vs. 7.5%)

## License

MIT
