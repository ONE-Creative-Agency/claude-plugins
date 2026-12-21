---
name: preview-new
description: Start a new ONE client preview or studio page in Claude Code — a website, interactive brand guide, dashboard, 3D walkthrough or any other HTML build, online as a private link; or an instructional or data-driven document, tool or app on studio.oneagency.one (internal studio docs in the shared docs-studio repo, or its own repo for client-facing docs, tools and apps). Creates the client's private GitHub repo from ONE's template and its linked folder on the user's computer, gives the Studio team access, and sets up the passcode page. Then either builds it in that folder or brings in finished files that already exist, and publishes to staging and the client link. Use when someone says "new client preview", "start a preview for Dalton", "set up a preview", "put this new site online", "put this brand guide online", "share this dashboard with the client", "host this 3D walkthrough", or has finished HTML for a client that has no preview yet. Also when someone says "put this doc on studio", "new studio page", "publish this guide for the studio", "add this to the studio docs", "make this how-to a page", "host this tool on studio.oneagency.one", or "a doc for the client".
---

# New client preview or studio page

Read `references/house-rules.md` and `references/commands.md` first (house-rules → Studio pages for studio pages).

## 1. Setup check (silent unless something's missing)

`gh auth status` works, org membership is `active`, and `git config --global --get one.previewFolder` returns a folder. If anything fails, run **preview-setup** first, then come back.

## 2. The details

Ask one question per box, waiting for each answer (house-rules → Asking the user). Skip anything the user already said.

0. **What is it?** Options: "Client preview (creative work for the client to review)" / "Studio page (a document, guide, data page, tool or app)". The question text explains: "Client previews are for reviewing creative work, on preview.oneagency.one. Studio pages are instructional or data-driven pages, on studio.oneagency.one." Skip it when the request already says which (a website design or brand guide for review is a client preview; a how-to, process, report, rate guide or tool is a studio page). **Studio page:** go to **Studio pages** below.
1. **Client.** If it isn't clear from the message, offer the likely names (from their words or the folder) and let them type it.
2. **Where does it come from?**
   - **Build it here:** Claude builds the pages in the new folder, from an approved design or a brief.
   - **A claude.ai artifact link:** an HTML artifact, or a Claude Design canvas. Ask for the link next.
   - **Files on this computer:** a folder or zip, e.g. from an earlier chat. Next, offer the folders you find with an `index.html` (Downloads, Desktop, Documents, the NAS job folder if they mention one), and let them paste a path. It must be the **whole site** (`index.html` plus all images, styles and scripts). If it's only changed files, stop: a new preview needs the complete site.
3. **Passcode page?** Options: "Yes, passcode page (Recommended)" / "No, open link". The question text explains: "With a passcode, people see a page in the client's branding and must enter a code first. It's light gatekeeping, not real security."
4. **Credit line** on the passcode page: "Prepared by ONE Agency" / "Prepared by Small Circle" / "No credit". The credit also picks the client link's domain: **Small Circle → `solo.smallcircle.dev`**, otherwise `preview.oneagency.one`. Say which in one line. If the user wants the preview on its own address instead (`<slug>.studioreview.page`, or `<slug>.review.smallcirclegroup.com` for Small Circle), note it for the wrap-up (commands.md → Client link → Subdomain links).

Then propose the names in one question box (options: your suggestion, and one alternative), and confirm:
- **Repo:** `<short-client>-preview`, lowercase with hyphens. It **must end in `-preview`**. If the user suggests a name that doesn't, explain and propose one that does (e.g. `dalton-preview-27-10` → `dalton-2710-preview`).
- **Link:** `one-<repo>` gives `https://one-<repo>.web.app`, e.g. `one-dalton-2710-preview`. 6–30 characters.
- Check the repo name isn't taken (list previews). If it is, ask whether they meant to update that one (switch to **preview-update**) or want a different name.

## 3. Create the project

Say: "I'm creating a private project for <client> on GitHub, from ONE's preview template, and its linked folder on your computer."

1. Create it (commands.md → Repos → Create). Check `site/` arrived; if not, wait and pull.
2. Give the Studio team Write. If that fails with 404, note it for the wrap-up and carry on.
3. Fill in `preview.json`: `client`, `siteId`, `passcode`, `credit`, and `"domain": "solo.smallcircle.dev"` for Small Circle work (leave `domain` out for ONE work). Leave `gate` for step 5.

## 4. The build

**Artifact link:** follow commands.md → Bringing in a claude.ai artifact.

**Finished files:** copy them in as a whole site (commands.md → Bringing in files → Whole site), then tidy up. Confirm `site/index.html` exists and summarise in one line (pages, images).

**Build it here:** remove the template's placeholder `site/index.html` only when the first real page replaces it. Tell the user:

> Your project folder is `<repo>`. For the best results, start a new Claude Code session on that folder (it picks up ONE's rules automatically) and build the site there: share the approved design or describe the pages. Whenever you want to see it online, say **send it to staging**.

Stop here when building. Publishing is handled by **preview-update** in that session; it brands the passcode page and sets the passcode on the first push if that hasn't happened yet.

## 5. Passcode page branding (passcode on, files present)

Fill `gate` in `preview.json` from the client's own site:
- **Logo:** an SVG or PNG in `site/` that works on a dark background (names with "white", "light", "reversed", "negative"). Path relative to `site/`. None: leave it empty and the client name shows instead.
- **Colours:** the brand's dark colour from the main CSS (variables like `--navy`, `--brand`, `--primary`, or the header/footer background) for `background` and `buttonText`; `#ffffff` for `text` and `button`. Swap them if the brand is light.
- **Fonts:** copy `use.typekit.net` / `fonts.googleapis.com` stylesheet links from `site/index.html` into `fontCss`, and the matching stacks into `fontFamily` / `headingFamily`.
- **Message:** "This preview of <the client's new website / brand guide / dashboard, as fits> was prepared by <ONE Agency | Small Circle>. Enter the passcode you were sent to view it." With no credit: "This preview for <Client> is private. Enter the passcode you were sent to view it."

If the fonts are Adobe Fonts (`use.typekit.net`), the Adobe Fonts check in step 7 tells whether they'll load on the preview.

Show a four-line summary (logo, colours, fonts, message), then ask in a question box: "Looks right" / "Change something".

## 6. Set the passcode (passcode on)

Ask in a question box with two suggested passcodes (two simple words and a number, e.g. `harbour-light-42`, at least 8 characters). The user can pick one or type their own. Set it (commands.md → Passcode secret). Say: "Keep the passcode with the job in ONE Flow. It isn't stored in the project files, and I won't repeat it."

## 7. Check, then staging or main

1. Run the large-file check and the Adobe Fonts check (commands.md). If Node is installed, run the local check and report broken-link warnings, grouped.
2. Ask in a question box, with the explanation in the question:
   > **Staging (recommended):** a private check link just for the studio. You look it over, then publish it to the client.
   > **Main:** straight to the client link. Only for tiny fixes you're sure of.
   For a brand-new preview, recommend staging.

## 8. Publish

**Staging:** `git checkout -b staging`, commit everything ("<Client>: first version"), push staging, watch the run, get the link. Say: "Check every page on this studio-only link, on desktop and phone, and enter the passcode if asked. Don't send this link to the client. Tell me when it's good to publish, or what to change."

Changes requested: make them in `site/`, commit, push staging again, and send the new check link.

**To the client link:** confirm "This puts the site on the client link https://<domain>/<slug>/. Go ahead?", then publish staging to main (commands.md), watch, and give the client link with the Adobe Fonts reminder (commands.md → Adobe Fonts reminder). Then copy the published site to the job folder, following **preview-update** Job E. The first time, Claude asks for the job's folder on the NAS.

## 9. Wrap up

First update the previews board (commands.md → Previews board): create the row with every field. `stage` is `building` if you stopped to build in a new session, `staging` after the staging push, `published` after the client publish. Set `next` to what comes after (build it and send it to staging, check and publish, or the next round).

- **Client link:** https://<domain>/<slug>/ (commands.md → Client link). Send it to the client, and send the passcode separately.
- **Subdomain link** (if asked for): `https://<slug>.studioreview.page/`, or `https://<slug>.review.smallcirclegroup.com/` for Small Circle work once Nicky has added it (commands.md → Subdomain links).
- **Staging link:** studio only, expires 30 days after the last staging push.
- **Job folder copy:** where the published site was saved under `03_Work Files`.
- **Project folder:** `<repo>`. "Next time, open Claude Code on this folder, make the changes, and say *send it to staging*."
- Any notes: the Studio team couldn't be added (tell Nicky), or an Adobe Fonts kit still blocked.
- A custom address like `client.oneagency.one` is Nicky's job.

## Studio pages

Same flow and checks as above, with the studio names, template and links (house-rules → Studio pages, commands.md → Studio pages).

### S1. Which repo?

Ask in a question box: "Where does it go?" Options:
- "Studio docs (internal, no passcode) (Recommended)": the shared `docs-studio` repo, for studio how-tos, processes and reference. Link: `studio.oneagency.one/docs/<doc-name>/`.
- "Its own repo (client-facing doc, tool or app)": a new `<name>-studio` repo, usually with a passcode. Link: `studio.oneagency.one/<name>/`.

Recommend "Its own repo" instead when it's for a client, it's a tool or app with its own data, or it holds anything confidential (rates, salaries, client figures): `docs-studio` has no passcode.

### S2. Studio docs (`docs-studio`)

1. Get the repo (commands.md → Studio pages → Get the shared docs repo), and list the docs already in it.
2. **Title and doc name.** Propose the folder name from the title in one question box (your suggestion, one alternative), e.g. "Traffic process" → `traffic-process`. If it's taken, ask whether they meant to update that doc (switch to **preview-update**) or want another name.
3. **Where does it come from?** As in step 2.2 (build it here, a claude.ai artifact link, or files on this computer). The files go in `site/<doc-name>/`, never over `site/` (commands.md → Studio pages → A new doc).
   - **Build it here:** build it in `site/<doc-name>/` in this session. If it's a long build, suggest a Claude Code session on the `docs-studio` folder and stop, as in step 4.
4. Add it to the list of docs in `site/index.html`.
5. No passcode, no branding, no credit question.
6. Checks (step 7.1), then **staging**: get onto staging (preview-update Job A step 2), commit `Docs: <Title>`, push, watch, and give the check link.
7. **Publish** when they say it's good: show what's on staging that main doesn't have (commands.md → Studio pages → Shared staging), confirm "This puts it live at https://studio.oneagency.one/docs/<doc-name>/. Go ahead?", publish staging to main, watch, and check the link answers.
8. Wrap up: update the previews board (one row per doc), then give the doc's link, the docs list link `https://studio.oneagency.one/docs/`, and "Next time, say *update the <title> studio doc*." No job folder copy.

### S3. Its own repo (`<name>-studio`)

Follow steps 2–9 above with these changes:
- **Step 2:** ask **Client** (or "ONE Agency" for an internal tool), **Where does it come from?**, **Passcode page?** (recommend yes if a client gets it, no for an internal tool) and **Credit line** ("Prepared by ONE Agency" / "No credit"; no Small Circle domain). Names: repo `<short-name>-studio`, which **must end in `-studio`**; site `one-<short-name>-studio`; link `https://studio.oneagency.one/<short-name>/`.
- **Step 3:** create from `studio-template` and give the Studio team Write (commands.md → Studio pages). In `preview.json` fill `client`, `siteId`, `passcode`, `credit`; never add `domain`.
- **Steps 5–8:** as for a preview, with `studio.oneagency.one` as the domain. The passcode page message talks about "this page" or "this guide", not "this preview".
- **Job folder copy:** under `03_Work Files/Studio page/`.
- **Wrap up:** the board row's `kind` is `Studio doc`, `Tool` or `App`; give the `studio.oneagency.one` link.
