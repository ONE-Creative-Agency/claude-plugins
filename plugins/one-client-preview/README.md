# ONE client preview (Claude Code plugin)

Lets ONE studio staff build client work (websites, brand guides, dashboards, 3D walkthroughs) in a linked project folder and put them online as private previews, and publish studio pages (instructional or data-driven docs, tools and apps) on `studio.oneagency.one`.

## Skills
- **preview-setup**: once per computer. Installs the GitHub CLI, logs in to GitHub, checks ONE-Creative-Agency and the Studio team, and sets the preview folder.
- **preview-new**: a new client preview. Creates the repo from `ONE-Creative-Agency/preview-template` with its linked folder, gives the Studio team access, and sets up the passcode page. Then the site is built in the folder, brought in from finished files, or taken from a claude.ai artifact link (HTML artifact or Claude Design canvas).
- **preview-update**: "send it to staging", "publish to the client", bringing in files made elsewhere, passcode changes. Works for studio pages too.

## Studio pages
- **`docs-studio`** (one shared repo, no passcode): internal studio documentation. Each doc is a folder in `site/`, live at `https://studio.oneagency.one/docs/<doc-name>/`; the list of docs is `https://studio.oneagency.one/docs/`.
- **`<name>-studio`** (one repo each, from `ONE-Creative-Agency/studio-template`): docs that go to a client, or published tools and apps. Live at `https://studio.oneagency.one/<name>/`, usually behind a passcode.
- Publishing is keyless to the Firebase project `one-studio-pages` (only `-studio` repos can deploy there). The preview router serves `studio.oneagency.one` from that project only.

## Needs
- Claude Code (desktop app Code tab or terminal). On Windows it brings Git with it.
- A GitHub account in **ONE-Creative-Agency**, ideally in the **Studio** team.

## Links
- `staging` → studio-only check link `https://<siteId>--staging-<code>.web.app` (expires 30 days after the last push)
- `main` → client link `https://preview.oneagency.one/<slug>/`, or `https://solo.smallcircle.dev/<slug>/` for previews with `"domain": "solo.smallcircle.dev"`; also on its own subdomain, `https://<slug>.studioreview.page/` (every preview) or `https://<slug>.review.smallcirclegroup.com/` (Small Circle previews) in `preview.json` (served by the `one-preview-router` site; also at `https://<siteId>.web.app`); each publish also saves a dated copy to the job folder on the NAS (`03_Work Files/Website preview/`)

Publishing runs on GitHub Actions with a keyless login to the Firebase project `one-client-pages`. Studio how-to: https://claude.ai/artifact/HvFBWRbBwt2SjyZcAC7wvK

Every run updates ONE's **Sites and previews** board on the studio docs (https://studio.oneagency.one/docs/work/, data in `ONE-Creative-Agency/docs-studio` under `src/data/boards/`): stage, links, what each preview waits on and the next prompt. Designers need write access to docs-studio.

Owner: Nicky.
