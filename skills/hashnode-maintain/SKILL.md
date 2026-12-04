---
name: hashnode-maintain
description: Grow and maintain published Hashnode posts after launch. Use when inspecting live Hashnode analytics and views, reading or replying to comments safely on hashnode.com/posts/..., executing the first-24h engagement loop, cross-posting with canonical URLs, or running day-30/day-90 freshness updates.
---

# Hashnode post-publish growth and maintenance

Handle everything that happens after clicking Publish: analytics checks, safe comment replies and moderation, first-24h feed momentum, canonical syndication, and 30/90-day freshness updates.

## Reference file

- [`references/post-publish-playbook.md`](references/post-publish-playbook.md): Full timeline for hours 0 to 24, days 2 to 7 syndication, and day 30/90 freshness maintenance.

## 1. Checking live views and analytics

- Avoid navigating directly to `https://hashnode.com/dashboard` (it redirects or times out to home).
- From `https://hashnode.com/` (signed in), click `Manage <Publication>` to reach `https://hashnode.com/dashboards/<pub_id>/general`, then open `https://hashnode.com/dashboards/<pub_id>/analytics` to inspect all-time and per-article views.

## 2. Reading, replying to, and deleting comments safely

Because author replies increment `responseCount` (Hashnode's strongest feed ranking signal), replying quickly and accurately in the first 24 hours directly boosts reach.

- **Always use `hashnode.com/posts/<slug>/<post_id>`, never the custom domain.** Comments on custom domains sit outside `<main>` and are read-only unless signed in on `hashnode.com`. Follow the `"Join the discussion"` link to land on the signed-in thread page.
- **Never walk up the DOM (`parentElement`) to locate a comment's `Reply` or `More options` button.** Walking ancestors matches the whole comments list container and posts replies under the wrong person.
- **Use exact snapshot refs:** Capture a fresh accessibility snapshot around `"More options"` or `"Reply"` and target the exact element reference directly beneath the intended commenter's name and text.
- **Radix dropdown menus (`More options` -> `Delete`):** Always dispatch a real trusted click on the menu trigger (never synthetic `el.click()` inside JS eval), otherwise `role=menuitem[name="Delete"]` does not mount.
- **Multiple replies in one session:** Hashnode leaves `textarea[placeholder="Write a reply..."]` open after submitting with `Cmd/Ctrl+Enter`. Either reload between replies or target the newly mounted last textarea (`nth = count - 1`).
- **Always verify after reload:** Reload the discussion page after posting or deleting replies and confirm every reply sits directly under its intended parent comment.

## 3. Running the launch and freshness playbook

Open [`references/post-publish-playbook.md`](references/post-publish-playbook.md) and execute the matching phase:

- **Hours 0 to 24:** Share `hashnode.com/posts/...` in Hashnode-active developer circles for authenticated upvotes/comments; share your custom-domain URL on X, LinkedIn, HN, and Reddit with a native summary and chart; reply to every comment within 1 to 3 hours.
- **Days 2 to 7:** Cross-post to Dev.to and Medium after Google indexes your primary URL, always setting `canonicalUrl` back to your primary domain.
- **Day 30 and Day 90:** Fold recurring reader questions into the post's FAQ section, refresh outdated benchmarks/commands with a dated `> *Update (Month Year): ...*` callout, fix dead links, and tighten `seo.title` / `seo.description` for high-impression search queries.
