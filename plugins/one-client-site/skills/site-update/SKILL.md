---
name: site-update
description: Change a ONE client website, before or after launch. Content changes (words, photos, pages, menu, contact details) are made in Sanity, by the editor or by Claude with a yes before publishing on a live site; design and code changes go to the staging check link first, then to the live site after a clear yes. Also opens an existing site's folder, checks why a publish failed, reads contact form messages, changes settings like the enquiry email, shares the site with the client for review before launch (the staging link behind a passcode, plus Sanity logins for the client's editors), and runs the monthly SEO report onto the Client sites board. Use when someone says "update the Dalton site", "change the text on the about page", "add a page", "send it to staging", "publish to the live site", "the site didn't update", "work on the UnBread site", "change where the form emails go", "share the site with the client", "send Dalton a review link", "give the client a Sanity login", "add an editor", "SEO report for UnBread", "how is the site doing in Google", or "what should we fix for SEO".
---

# Update a client site

Read `references/house-rules.md` and `references/commands.md` first.

**First time on this computer?** If `gh auth status` fails, Node 22+ is missing, or `~/.one/copy-cloudflare-keys.sh` doesn't exist, run **site-setup** first (it walks a new teammate through Git Bash, GitHub, folders and the Cloudflare keys), then carry on here.

## 0. Find the site

If this session isn't on a `-site` folder: list the client sites, ask which (question box), then clone it into `<base>` if it isn't there, or `git pull --ff-only` on `staging` if it is. `npm ci` if `node_modules` is missing. Read `site.config.js` for the worker name, languages and Sanity project.

Live or not? Live once `main` has deployed and `SITE_URL` is set in production (`gh variable list --env production`). Say which in one line.

## 1. Which kind of change

- **Content** (words, photos, a page made of existing sections, the menu, contact details, search descriptions): **Job A**.
- **Design or code** (a new kind of section, layout, styles, a new feature): **Job B**.
- **Settings** (form recipient, Turnstile, analytics, domain): **Job C**.
- **Something didn't update / a publish failed:** **Job D**.
- **Form messages:** **Job E**.
- **SEO report** (how it's doing in Google, what to fix for search): **Job F**. This one doesn't need the site's folder.
- **Share with the client** (a review link before launch, Sanity logins for the client's editors): **Job G**.

## Job A: content in Sanity

Tell the user they (or the client) can do this themselves at `<site>/admin`, and offer to do it. If Claude does it:
1. Find the document (`query_documents`), make the change as a patch, and show the before/after in a short list. Change every language that needs it; for translations, say they're Claude's draft.
2. Before launch: publish, and say the check link rebuilds in about two minutes.
3. **After launch, publishing changes the live site:** ask "This updates the live site `<address>`. Publish?" — "Yes, publish" / "Not yet". With "Not yet", leave it as a draft and say where to find it in the Studio.
4. Check the page once the rebuild finishes (`gh run list --limit 1`).

A new page made from existing sections is content too: create `page-<name>-<lang>` (and its translation link), add it to the Menu if it should be there.

## Job B: design or code

1. Work on the `staging` branch (`git checkout staging && git pull --ff-only`). If `main` has commits staging doesn't, merge main into staging first.
2. Make the change following site-build's rules (sections as component + schema + query; client copy in Sanity; logical CSS properties).
3. Refresh ONE's shared files (commands.md → Shared files).
4. Build locally and check the pages it touches, at desktop and phone widths.
5. Push to staging, watch, give the check link: "Check it and tell me when it's good to go live, or what to change." If the client already has the staging link (Job G), say the client will see this change too, and only push what has been checked locally.
6. **To the live site:** ask "This updates the live site `<address>`. Go ahead?" — "Yes, update the live site" / "Not yet". Then publish staging to main (commands.md), watch, and check the live pages.

New Sanity fields deploy with the code. Content in new fields must be filled and published after the code is live, or the section shows empty: plan that order with the user.

**Only ONE's fixes to bring in** (Nicky says a template fix should reach the sites): refresh, build, push to staging, check, then live after a yes, as above. No other change needed.

## Job C: settings

Non-secret settings (commands.md → GitHub settings): show the current value, ask for the new one, set it after a yes, then rebuild the branch it affects. Secrets, domains, Turnstile widgets, email sending, the Sanity webhook and logins: write Nicky's handover line.

## Job D: something didn't update

1. `gh run list --limit 5` on the branch. A failed run: read `gh run view <id> --log-failed`, quote the one line that matters, and say who fixes it.
   - Build error after a Sanity publish: usually content the code doesn't expect (an empty required field, a new section type the code doesn't know yet). Find the document and fix the content, or fix the code via Job B.
   - Missing Cloudflare secrets: set them from the keys file if it's on this computer, otherwise Nicky (commands.md → Cloudflare deploy secrets). An authentication error: the token was rolled or expired; on Nicky's computer, run the roll steps for all sites.
2. No run at all after a Sanity publish: check the webhook with `node .one/sanity-webhook.mjs --check` and fix it by running it without `--check` (commands.md → Rebuild on publish). Check `rebuildBranch` in `site.config.js` matches (`main` once live). If the webhook is right, the relay is the problem: Nicky looks at its logs (Cloudflare → Workers → one-rebuild-relay) and the webhook's attempts log in sanity.io/manage. Meanwhile rebuild by hand: `gh workflow run deploy.yml --ref <branch>`.
3. Run succeeded but the page looks old: hard refresh; check the right address (staging vs live).

## Job E: form messages

If `SANITY_WRITE_TOKEN` is set, messages are in the Studio under "Form messages" (query `*[_type == "formSubmission"] | order(receivedAt desc)[0...20]`). Summarise them, flagging any not emailed (`emailed: false`), which means email sending needs attention (Job C). Never forward or reply to them on the user's behalf without a clear yes.

## Job F: SEO report

1. Get `one-seo-reports` and check the site is in its `sites.json` (commands.md → SEO reports). Not there: add it with the live address and the sources ONE has access to.
2. If the latest report is older than this month's run, or the user asks for fresh numbers, run the workflow for this site and pull.
3. Put it on the board's SEO tab with your three fixes (commands.md → SEO reports).
4. Tell the user in five lines or fewer: the headline numbers against last month, the three fixes, and any source still not connected (and who connects it). Offer to make a fix that's content (Job A) or design (Job B); never start one without a yes.

## Job G: share the site with the client (review link and Sanity logins)

Before launch the staging link doubles as the **client review link**, behind a passcode page (like the previews): it is already hidden from search engines, and the client's own Sanity edits rebuild it in about two minutes, so they see their changes. Run this on Nicky's computer: setting the passcode and inviting people need admin rights on the repo and the Sanity project. Do the parts that are missing (check each first).

1. **Ready?** Staging has deployed, and the studio has checked every page on desktop and phone (ask). Say: "Once the client has this link, everything sent to staging is what they see."
2. **Passcode support.** Refresh ONE's shared files (commands.md → Shared files); `worker/index.js` must then contain `REVIEW_GATE`. Check `wrangler.jsonc` has the staging assets block with `"run_worker_first": true` (commands.md → Client review); a site made before it was added needs the block once: add it, build, commit "Client review passcode on staging".
3. **Passcode.** If `gh secret list --env staging` already shows `STAGING_PASSCODE`, skip to 4. Otherwise ask in a question box with two suggestions (two simple words and a number, e.g. `harbour-light-42`, at least 8 characters; the user may type their own). Set it after a yes (commands.md → Client review). Say: "Keep the passcode with the job in ONE Flow. It isn't stored in the project files, and I won't repeat it." No admin rights: hand "set the client review passcode for `<repo>`" to Nicky.
4. **Deploy and check.** Push staging (or `gh workflow run deploy.yml --ref staging` if nothing changed) and watch. The run log must show `Client review passcode: on`. Open the link in the browser pane: the passcode page shows in the client's name; the user enters the passcode; check two pages and `/admin` load.
5. **Sanity logins for the client's editors.** Ask for the email address of each person who will edit (one box; they type the addresses). Use the address they sign in to Google or Microsoft with if they use one: a Sanity account belongs to its sign-in method, and an invite accepted with a different method doesn't connect.
   - **Role:** **Editor** (edits and publishes, can't change project settings) where the project's plan has it: Editor exists on Sanity's Growth plan and up. On the Free plan the only roles are **Administrator** and **Viewer**, so ask Nicky in a question box: "Administrator (edits; can also change settings)" / "Viewer (looks only)" / "Upgrade to Growth first, then Editor". Note the answer for this site on the board (`note`). Never Administrator without that answer.
   - **Confirm, then invite:** "This emails a Sanity invite to <addresses> as <role> for the <Client> website. Send?" — "Yes, send the invites" / "Not yet". Then invite each (commands.md → Client review) and list pending invites to check.
6. **The message for the client** (Claude drafts it; the user sends it, and sends the passcode separately): the review link; that the passcode follows in a separate message; that a Sanity invite arrives from Sanity, to accept with the same sign-in they were invited with; the editor address `<link>/admin` and that a published change shows on the review link in about two minutes; that this is the review version, the real address comes at launch, and the studio may be updating it while they look. If they're Administrators: "please don't change anything under sanity.io/manage; ask us instead."
7. **Board:** add `{"who": "Client", "what": "Reviewing the site on the review link"}` to `waiting`, and set `next` to site-launch once they approve.

Adding a person later is step 5 alone. Taking the passcode off: delete the `STAGING_PASSCODE` environment secret (Nicky) and redeploy staging. Changing it: set a new one and redeploy; everyone has to enter the new one.

## Wrap up

First update the sites board (commands.md → Sites board): `updated`, and any change to the stage, links, `waiting` or `next`. A site with no row yet gets one.

What changed, where it is (staging or live), the address to check, and anything waiting on Nicky or the client.
