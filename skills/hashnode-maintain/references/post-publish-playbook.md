# Post-publish launch and maintenance playbook

Publishing is half the work. Hashnode's feed rewards early authenticated discussion in the first 24 hours, while search and AI engines reward ongoing accuracy and freshness.

## Phase 1: First 60 minutes (ignite the Hashnode ranking loop)

1. **Verify the live render** on both your custom domain (`blog.yourdomain.com/...`) and the Hashnode discussion page (`hashnode.com/posts/...`). Confirm cover image, code highlighting, tables, and meta tags (`og:image`, `og:title`, `og:description`) render cleanly.
2. **Share the right URL to the right channel:**
   - **To developer peers/communities who use Hashnode:** Share the **`hashnode.com/posts/...`** discussion URL so signed-in Hashnode users can upvote and comment in one click.
   - **To general X, LinkedIn, Hacker News, Reddit, or Lobste.rs audiences:** Share your **custom-domain URL** to build direct backlinks and domain authority.
3. **Write native distribution posts** (never just drop a bare link):
   - **X / LinkedIn:** Lead with the single sharpest finding, chart, or architecture diagram from the post, state 2 to 3 concrete numbers, and put the link cleanly at the end or in the reply.
   - **Reddit / HN / niche Discords:** Post a 3 to 5 sentence summary of what you built or measured, include the exact benchmark/tradeoff, and ask for critique.

## Phase 2: Hours 1 to 24 (protect the top slot)

1. **Reply to every Hashnode comment within 1 to 3 hours.** Author replies increment `responseCount` directly and pull commenters back for follow-up replies.
2. **Ask a follow-up question in your replies** when appropriate ("Have you hit the same timeout on Postgres 16, or only under PgBouncer?").
3. **Incorporate sharp reader corrections immediately.** If a commenter catches an edge case or better approach, update the article body and reply telling them you updated the post and credited the point.

## Phase 3: Days 2 to 7 (syndication without SEO cannibalization)

1. **Cross-post to Dev.to and Medium** 24 to 48 hours after original publication (once Google has indexed your primary URL).
2. **Always set `canonicalUrl`** on every syndicated copy pointing back to your primary custom-domain URL.
3. **Add a 1-line attribution header or footer** linking back to the original post and your newsletter/RSS feed.

## Phase 4: Day 30 and Day 90 (freshness and compounding traffic)

41% of Top 100 Hashnode posts are updated after publishing. Run a 15-minute maintenance pass on top posts at day 30 and day 90:

- [ ] **Check analytics and search queries:** Identify which queries bring impressions with low CTR; tighten `seo.title` and `seo.description` to match those queries.
- [ ] **Harvest reader comments into the post:** Turn recurring questions from Hashnode, Reddit, or HN comments into new Q&As in the **FAQ** section.
- [ ] **Add a dated update note** near the top (`> Update (Month Year): ...`) when you refresh benchmarks, SDK versions, or commands. Freshness timestamps improve both reader trust and AI-engine citation rates.
- [ ] **Audit links and code:** Fix any broken external URLs or deprecated API calls.
- [ ] **Interlink new posts:** Add contextual links from your newer posts back to your evergreen pillar posts (and vice versa).
