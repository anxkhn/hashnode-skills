---
name: hashnode-publish
description: Create, edit, upload CDN images, configure Discovery metadata (slug, 5 tags, SEO title/description), publish, schedule, and verify live Hashnode blog posts via browser automation. Use whenever publishing a new Hashnode draft, updating an existing post, batch-uploading diagrams or cover banners to Hashnode CDN, or scheduling a post on a Free plan.
---

# Hashnode browser publishing workflow

Publish and update Hashnode posts reliably through the user's connected browser (no automated credential login). Serialize browser calls on a single tab at a time to avoid detached targets or stale element references.

## 1. Navigation and session safety

- **Create a new draft:** Avoid navigating directly to `https://hashnode.com/draft` (it returns `User not found` when signed in). Navigate to `https://hashnode.com/`, confirm the user is signed in, and click `button "Write"` to land on `https://hashnode.com/draft/<draft_id>`.
- **Sign-in blocker:** If redirected to `/login`, hand off the tab to the user and wait for them to sign in.
- **Edit an existing post:** Open `https://hashnode.com/edit/<post_id>`, or go to `https://hashnode.com/` -> `Manage <Publication>` -> `Drafts and published` -> `Published`.
- **Draft lock on reload:** Reloading a draft tab can briefly show `"Draft is being edited in another session"`. Wait ~8 seconds and reload once; if it persists, stop and ask the user so you do not overwrite another open session.

## 2. Preparing and filling Markdown

1. Switch the editor from `Rich` to `tab "Markdown"` (`textarea[placeholder="Start writing markdown..."]`). Do not blindly click `Close AI chat` (it remains hidden in the DOM when collapsed and times out).
2. **Strip YAML frontmatter** (`--- ... ---`) and any top cover image line (`![](cover.png)`); Hashnode displays the uploaded Cover banner automatically above the post.
3. **Separate consecutive italic or byline lines with `\n\n`** so Hashnode does not merge them into one line. Format update notices as separate blockquotes (`\n\n> *Update (...): ...*`).
4. **Replace all local relative image paths** with their uploaded `https://cdn.hashnode.com/...` URLs before filling the textarea.
5. **Fill directly instead of clipboard paste:** Write the full Markdown string via direct field fill on `textarea[placeholder="Start writing markdown..."]` rather than `pbcopy` + `Cmd+V` in a background tab.
6. **Patching an existing post:** Pass `[oldStr, newStr]` replacement pairs as structured JS arguments rather than interpolating multi-line Markdown strings into an eval script, then fill the updated string back into the editor.

## 3. Uploading inline images and cover banner to Hashnode CDN

- Stage all PNG/JPG/GIF assets in a browser-accessible temp folder first.
- Every uploaded asset gets a permanent, immutable `https://cdn.hashnode.com/uploads/covers/<user_id>/<uuid>.<ext>` URL (supports PNG, JPG, WebP, and animated GIF).
- **Uploader selector difference:**
  - On `/draft/<id>`: click `Cover` / `Change cover`, wait for `[role="dialog"] >> input[type="file"]` (`attached`), and upload there.
  - On `/edit/<id>`: `input[type="file"] >> nth=0` is already mounted on the page without opening a dialog.
- **Sequential batch upload trick:** Upload inline diagrams/GIFs one by one. After each upload, poll `Array.from(document.querySelectorAll('img')).find(i => i.src.includes('cdn.hashnode.com/uploads'))?.src` until it changes from the previous URL, record that CDN URL for your Markdown, and **upload the actual cover banner (`cover.png`) LAST** so it stays as the active cover and OG image.

## 4. Discovery metadata, publishing, and scheduling

1. Fill `Article title...`, click `Subheading`, and fill `Add a subheading`.
2. Click `Publish` (or `Update` on a published post) to open the `Draft settings` dialog.
3. Open the **Discovery** tab:
   - Click `Edit` on `Article slug`, set the clean slug, and click `Save`.
   - Add up to 5 tags in `textbox "Tags"`: type each tag, wait ~1s for autocomplete options, and click the exact `#<tag>` match.
   - Fill `SEO title` (<= 60 chars) and `SEO description` (<= 150 chars). Leave OG image blank to inherit the uploaded cover banner.
   - Set `Original article URL` (`canonicalUrl`) only if cross-posting from another primary domain.
4. **Scheduling on Free plans:** Hashnode's built-in scheduler requires Hashnode Pro. On Free plans, save the draft with all metadata complete and schedule a one-off automation at the target publish time (optimal window: Sunday, Monday, Wednesday, or Saturday, 03:00 to 11:00 UTC) to open the draft, click `Publish` -> `Publish`, and verify the live URL.

## 5. Post-publish verification

After clicking `Publish` or `Update`:
1. Confirm `curl -sI <live_url>` returns HTTP `200`.
2. Confirm `curl -s <live_url>` contains the expected title, new `cdn.hashnode.com` image URLs, and updated text.
3. Close the temporary browser tab when finished.
