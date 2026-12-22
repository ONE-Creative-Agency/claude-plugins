# Command reference (Claude Code Bash: Git Bash on Windows, zsh/bash on a Mac)

All commands below are bash and work on both. Paths: on Windows, Git Bash accepts `C:/GitHub_Local` or `/c/GitHub_Local`. Quote paths with spaces.

Work out the OS once: `uname -s` (`MINGW…`/`MSYS…` = Windows, `Darwin` = Mac).

`<base>` is the user's preview folder, saved in git config. Read it with:
`git config --global --get one.previewFolder`

`<repo>` is the folder `<base>/<name>-preview` (or `<base>/docs-studio`, `<base>/<name>-studio` for studio pages). Run repo commands as `cd "<repo>" && …` in one call, because the working folder may reset between calls.

**Studio pages:** the commands below are written for `-preview` repos. For a studio repo, use its real name wherever they say `<name>-preview`, and see **Studio pages** at the end for what else changes.

## Checks

| What | Command |
|---|---|
| Git | `git --version` |
| GitHub CLI | `gh --version` |
| GitHub login | `gh auth status` |
| Who is logged in | `gh api user --jq .login` |
| Org membership | `gh api user/memberships/orgs/ONE-Creative-Agency --jq .state` (`active` = good, `pending` = invite not accepted, 404 = not invited) |
| Accept a pending invite | `gh api -X PATCH user/memberships/orgs/ONE-Creative-Agency -f state=active` |
| Studio team | `gh api orgs/ONE-Creative-Agency/teams/studio/memberships/$(gh api user --jq .login) --jq .state` (`active` = in the team) |
| Node (optional, for local checks) | `node --version` |
| Git name / email | `git config --global user.name` · `git config --global user.email` |

## Installing (only with the user's OK)

| Tool | Windows | Mac |
|---|---|---|
| Git | Comes with Claude Code | `xcode-select --install`, then tell the user to click **Install** in the macOS box "install the command line developer tools" (about 5 minutes), and wait |
| GitHub CLI | `winget install --id GitHub.cli -e --source winget --accept-package-agreements --accept-source-agreements` | `brew install gh` (no Homebrew: send them to https://cli.github.com) |
| Node (optional) | `winget install --id OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements` | `brew install node` |

On Windows a newly installed tool isn't on the PATH until Claude Code restarts. Try `"/c/Program Files/GitHub CLI/gh.exe" --version`. If that works, use that full path for the rest of the session. Otherwise ask the user to close and reopen the Claude Code session in the same folder.

## GitHub login

Run in the background (Bash tool with `run_in_background: true`):
`gh auth login --hostname github.com --git-protocol https --web`

Read its output with BashOutput. It prints a **one-time code** (`XXXX-XXXX`) and the address `https://github.com/login/device`. Show both to the user in bold, and tell them to open the address, paste the code and click **Authorize**. Check BashOutput until it says "Logged in as …". Then run:
`gh auth setup-git`
so `git push` uses the same login.

## Client link

Clients get `https://<domain>/<slug>/` (with the trailing slash). ONE's router serves each client's Firebase site under its own path, and the address bar keeps that domain.

- `<domain>`: `"domain"` in `preview.json`. `solo.smallcircle.dev` for Small Circle work; left out (or `preview.oneagency.one`) for ONE work. solo.smallcircle.dev only shows previews marked for it, so a Small Circle preview needs `"domain": "solo.smallcircle.dev"` **and** a publish before its solo.smallcircle.dev link works. preview.oneagency.one shows every preview.
- **Moving an existing preview to solo.smallcircle.dev:** add `"domain": "solo.smallcircle.dev"` to `preview.json`, send it to staging, then publish to the client link (Job B). From then on give the solo.smallcircle.dev link; the old preview.oneagency.one link keeps working.

- `<slug>`: if the siteId is `one-<x>-preview`, the slug is `<x>` (`one-dalton-2710-preview` → `dalton-2710`). Otherwise the slug is the whole siteId (`cch-dashboard-expanded`).
- Check it answers: `curl -s -o /dev/null -w '%{http_code}' https://<domain>/<slug>/` (`200` = good). A brand-new site can take a minute to appear. If it still fails, give the `https://<siteId>.web.app` link and tell the user to let Nicky know.
- Staging links stay on `web.app` and are studio-only.
- **Paths inside the site must be relative** (`assets/logo.png`, `about.html`), not starting with `/`. The router catches most `/…` paths, but relative is what to write. Check before pushing: `cd "<repo>" && grep -rnoE '(src|href|action)="/[^/"][^"]*"' site --include=*.html | head -20`. If anything is listed, change it to a relative path, or tell the user and carry on.
- Files over 25 MB (3D models, video) load straight from `web.app`. That's expected and invisible to the client.

### Subdomain links

Every preview can also be given as its own address, one subdomain per preview. ONE's Cloudflare Worker `preview-subdomains` serves `https://one-<slug>-preview.web.app` at these addresses; nothing to set up per preview except where it says so.

| Address | Shows | Per-preview setup |
|---|---|---|
| `https://<slug>.studioreview.page/` | every preview | none |
| `https://<slug>.smallcirclegroup.com/` | only previews with `"domain": "solo.smallcircle.dev"` (Small Circle work) | `<slug>.smallcirclegroup.com` added as a custom hostname in Cloudflare (zone `studioreview.page` → SSL/TLS → Custom Hostnames, or the Cloudflare connector). Nicky's job: ask him. Small Circle's DNS already has a wildcard CNAME `*` → `sites.studioreview.page`, so nothing is needed on their side |

- **More than one job per client:** name each job's repo `<client>-<job>-preview` (siteId `one-<client>-<job>-preview`, e.g. `one-acme-logodev-preview`). It then also answers at `https://<client>.studioreview.page/<job>/` and, for Small Circle, `https://<client>.smallcirclegroup.com/<job>/`, so a client keeps one address with a folder per job. The bare `https://<client>.<domain>/` shows `one-<client>-preview` if there is one. For Small Circle, the custom hostname is per client (`<client>.smallcirclegroup.com`), not per job.
- A preview shows on a subdomain only once it has been published with the current `tools/build.js` (it writes `_one-preview.json`). An older preview that gives `404` needs one publish to the client link first.
- Only siteIds of the form `one-<slug>-preview` get a subdomain. Other siteIds (`cch-dashboard-expanded`) use the `<domain>/<slug>/` link.
- The passcode page, staging rules and Adobe Fonts work the same. For Adobe Fonts, add `*.studioreview.page` and `*.smallcirclegroup.com` to the kit's domains once.
- Offer the subdomain link when the user asks for one, or for Small Circle work where they want the smallcirclegroup.com address. The `<domain>/<slug>/` link keeps working either way.
- Check it answers: `curl -s -o /dev/null -w '%{http_code}' https://<slug>.studioreview.page/` (`200` = good, `404` = not a ONE preview or not marked for that domain).
- A subdomain already used by a client site's check link (e.g. `dalton.studioreview.page` for `dalton-site`) shows that site instead. Pick a different repo name if they clash.

## Adobe Fonts reminder (after every publish to the client link)

Every time something is published to the client link, find the Adobe Fonts kits the site uses:

`cd "<repo>" && grep -rhoE 'use\.typekit\.net/[a-z0-9]+\.css' site | sort -u`

- **No output:** the site uses no Adobe Fonts. Say nothing.
- **Kits listed:** always end the publish message with this reminder, even if the Adobe Fonts check passed, naming each kit:
  > **Adobe Fonts:** make sure `<domain>` is in the domains of the web project for kit <kit> (fonts.adobe.com → Web Projects → the project → Domains → add `<domain>` and `*.web.app` → Save). Without it, the client sees a fallback font instead of the brand font. It takes a few minutes to apply.

  If the Adobe Fonts check showed `<domain> … 200` for every kit, add "It looks set up already, so this is just a check." If the kit belongs to someone else's Adobe account, they ask that person or Nicky.

## Repos

| What | Command |
|---|---|
| List the org's previews | `gh repo list ONE-Creative-Agency --limit 200 --json name --jq '.[].name' \| grep -- '-preview$'` |
| Create a new preview | `cd "<base>" && gh repo create ONE-Creative-Agency/<name>-preview --template ONE-Creative-Agency/preview-template --private --clone` |
| Give the Studio team Write (needs admin, which the creator has) | `gh api -X PUT orgs/ONE-Creative-Agency/teams/studio/repos/ONE-Creative-Agency/<name>-preview -f permission=push` |
| Clone an existing preview | `cd "<base>" && gh repo clone ONE-Creative-Agency/<name>-preview` |
| My permission | `gh api repos/ONE-Creative-Agency/<name>-preview --jq .permissions` (`push` to update, `admin` to set the passcode) |

If a fresh template clone has no `site/` yet, GitHub was still copying the template. Wait 5 seconds, then `cd "<repo>" && git pull`.

## Branch work (prefix each with `cd "<repo>" && `)

| What | Command |
|---|---|
| Get up to date | `git fetch origin` |
| Which branch am I on | `git branch --show-current` |
| Unpublished work on staging? | `git log --oneline origin/main..origin/staging` (empty = staging matches main; error = no staging yet) |
| Start staging fresh from main | `git checkout -B staging origin/main` (only with no uncommitted changes) |
| Switch to existing staging, keeping local edits | `git checkout staging` (if it doesn't exist locally: `git checkout -b staging --track origin/staging`) |
| What changed | `git status --short` · counts: `git diff --stat` |
| Commit everything | `git add -A && git commit -m "<message>"` |
| Push staging | `git push -u origin staging` (if GitHub has no `staging` branch yet, this creates it) |
| Publish staging to the client | `git checkout main && git pull --ff-only origin main && git merge --ff-only staging && git push origin main && git checkout staging` |

**Edits made while on `main`.** If the user has been building on `main` (a new repo starts there), move the work to staging without losing it: `git checkout -b staging` (or, if staging exists, `git stash && git checkout staging && git stash pop`), then commit there.

If `merge --ff-only` fails, main has moved since staging started. Run `git checkout staging && git merge origin/main`, push staging, re-check the staging link, then publish.

## Bringing in files that already exist (only when the site was made elsewhere)

Find where `index.html` sits; that folder is the **site root**. Copy its contents into `site/`, not the folder around it. Skip `__MACOSX`, `.DS_Store`, `Thumbs.db`.

| What | Command |
|---|---|
| Unzip (Windows) | `powershell -NoProfile -Command "Expand-Archive -LiteralPath '<zip>' -DestinationPath \"$env:TEMP\\one-preview-in\" -Force"`, then the files are in `$TEMP/one-preview-in` (Git Bash: `"$TEMP/one-preview-in"`) |
| Unzip (Mac) | `rm -rf /tmp/one-preview-in && unzip -q "<zip>" -d /tmp/one-preview-in` |
| Find index.html | `find "<folder>" -name index.html -not -path '*/__MACOSX/*'` |
| **Whole site**: replace site/ exactly | `cd "<repo>" && find site -mindepth 1 -delete && cp -R "<site root>/." site/` |
| **Changed files only**: copy over the top | `cd "<repo>" && cp -R "<site root>/." site/` |
| Tidy up | `cd "<repo>" && find site \( -name .DS_Store -o -name Thumbs.db -o -name __MACOSX \) -prune -exec rm -rf {} +` |

## Bringing in a claude.ai artifact (a link like `claude.ai/artifact/…` or `claude.ai/code/artifact/…`)

1. Read it with the **Artifact tool** (`action: "read"`, `url`). Never use WebFetch or curl: artifacts are private and need the user's own sign-in. If there's no Artifact tool, or the read is refused (someone else's artifact not shared with the user), ask the user to share it with themselves or download the files, then use "Bringing in files that already exist".
2. Work out what it is from the read result:
   - **An HTML page or site** (raw HTML comes back): list its files (`action: "list"`, `scope: "files"`) and read each one (`paths`). Save each file under `site/` at its own path; the page itself becomes `site/index.html`.
   - **A Claude Design canvas** (an artifact of the "Design" type, made of artboards): it's a design, not a working page. Say so in one line, then **build** the pages in `site/` to match it, reading its artboards and its design system. This is a build: check every page against the design before staging.
   - **Another type** (Slides, Docs, Dashboard…): it runs on Claude's own page and won't work on its own. Say so, and offer to rebuild it as a standalone page in `site/` (e.g. a dashboard with its data built in), or ask what they want online.
3. **Images and files stored in the artifact** (references to `/_blob/<id>`, or an asset listing with `scope: "assets"`): read each by its id (`path: "<id>"`), save into `site/assets/images/` with a readable name, and rewrite every reference to the new relative path. Nothing in `site/` may point at claude.ai.
4. **Claude-only features:** search the files for `window.claude`. Saving data, shared state, comments and "ask Claude" buttons don't work outside claude.ai. List what will stop working and ask before carrying on.
5. Links to `cdnjs`, `jsdelivr`, `unpkg` and Google Fonts are fine and can stay.
6. Carry on as for any other files: the whole-site check, the local check, then staging.

## Copy to the job folder on the NAS (after every publish to the client link)

The job folder is the client job's folder on the studio NAS, mapped as a drive letter on Windows (Git Bash: `Z:/…` or `/z/…`) or mounted under `/Volumes/<share>/…` on a Mac. It's saved per project on this computer:

| What | Command |
|---|---|
| Read the saved job folder | `cd "<repo>" && git config --get one.jobFolder` |
| Save it | `cd "<repo>" && git config one.jobFolder "<job folder>"` (on Windows use the `Z:/Clients/...` form) |
| Check it's reachable | `ls "<job folder>/03_Work Files"` |
| Copy the published site | `mkdir -p "<dest>" && cp -R "<repo>/site/." "<dest>/"` |
| Check the copy | `find "<dest>" -type f \| wc -l` (should match `find "<repo>/site" -type f \| wc -l`) |

`<dest>` = `<job folder>/03_Work Files/Website preview/<YYYY-MM-DD> <label>` (date from `date +%F`). If that folder already exists, add the time: `<YYYY-MM-DD HHMM> <label>`.

Also write `<dest>/PUBLISHED.txt` with: client, client link, label, date and time, published by (`git config user.name`), and the commit (`git rev-parse --short HEAD`). Never the passcode.

**Never delete, move or overwrite anything in the job folder.** Only add the new dated folder.

## Keep the publishing tools current (before every push to staging or main)

ONE fixes the build script in the template from time to time; each preview has its own copy. Refresh it:

`cd "<repo>" && gh api repos/ONE-Creative-Agency/preview-template/contents/tools/build.js -H "Accept: application/vnd.github.raw" > tools/build.js.new && mv tools/build.js.new tools/build.js && git status --short tools/build.js`

If it changed, ask in a question box first: "ONE's publishing script for this preview is out of date. Update it as part of this publish?" with "Yes, update it (Recommended)" / "Not now". Older previews have a `CLAUDE.md` that says not to edit `tools/`, so the user's yes is what authorises the refresh. If yes, it goes in the same commit as the user's work, and it still counts as something to publish when the site itself hasn't changed. If the download fails, delete `tools/build.js.new` and carry on with the existing script.

Older previews only start a deploy for changes in `site/` or `preview.json`. If the push contains only the script refresh, start the run yourself: `gh workflow run deploy.yml --repo ONE-Creative-Agency/<name>-preview --ref <branch>`.

Only `tools/build.js` is refreshed this way. If the template's `.github/workflows/deploy.yml` differs from the preview's (`gh api repos/ONE-Creative-Agency/preview-template/contents/.github/workflows/deploy.yml -H "Accept: application/vnd.github.raw" | diff -q - .github/workflows/deploy.yml`), don't change it. Studio logins can't push workflow files. Tell the user to ask Nicky to update the workflow for this preview.

## Large files (before every push)

GitHub refuses any single file over 100 MB, and warns over 50 MB. 3D models, video and big image sets hit this first. Check:

`cd "<repo>" && find site -type f -size +50M -exec ls -lh {} \;`

- **Nothing listed:** carry on.
- **Over 50 MB:** say which files, and suggest making them smaller. 3D models: compress with `npx @gltf-transform/cli optimize in.glb out.glb --compress draco --texture-compress webp`. Videos: a web export around 1080p. Carry on if the user wants.
- **Over 100 MB:** stop before committing. The push would fail. Make the file smaller first, or ask Nicky.

## Adobe Fonts check (before every push to staging or main)

Adobe Fonts only serves a kit's font files to the web addresses listed in that kit, so a preview can quietly fall back to another font. Check every kit the site uses, pretending to be the preview's address:

```
cd "<repo>" && for host in <siteId>.web.app <domain>; do for k in $(grep -rhoE 'use\.typekit\.net/[a-z0-9]+\.css' site | sort -u); do
  font=$(curl -s --max-time 10 "https://$k" | grep -oE 'https://use\.typekit\.net/af/[^)"]+' | head -1)
  if [ -z "$font" ]; then echo "$k unknown"; continue; fi
  code=$(curl -s --max-time 10 -o /dev/null -w '%{http_code}' -H "Referer: https://$host/" -H "Origin: https://$host" "$font")
  echo "$host $k $code"
done; done
```

| Result | Means | Do |
|---|---|---|
| no output | The site uses no Adobe Fonts | Nothing |
| `200` | Allowed | Nothing to say |
| `403` | Blocked on the preview: it will show a fallback font | See below |
| `unknown`, `000` or anything else | Couldn't check (offline, Adobe not answering) | One line: "I couldn't check the Adobe Fonts kit, so look at the fonts on the staging link." Carry on |

**Blocked, before staging:** ask in a question box: "The <kit> Adobe Fonts kit is blocked on the preview, so pages and the passcode page will show a fallback font." Options: "Carry on to staging (Recommended)" / "Stop so I can fix it first".
**Blocked, before publishing to the client:** ask: "The client would see a fallback font instead of the brand font." Options: "Stop, fix the fonts first (Recommended)" / "Publish anyway".

Either way, give the fix: **fonts.adobe.com → Web Projects → the project using kit <kit> → Domains → add `*.web.app` and `<domain>` → Save.** This covers every client, preview and staging link at once and takes a few minutes to apply. The kit belongs to whoever's Adobe account made it. If that isn't the user, they ask that person or Nicky. Never block on this check, and if what the user sees in the browser disagrees with the result, trust the browser.

## Local check before pushing (only if Node is installed)

`cd "<repo>" && PREVIEW_PASSCODE=local-check-123 node tools/build.js; rm -rf public firebase.json .firebaserc`

"points to a missing file" warnings mean a broken image or link. Show them grouped by page and ask whether to continue.

## Passcode secret (needs admin)

`gh secret set PREVIEW_PASSCODE --repo ONE-Creative-Agency/<name>-preview --body "<passcode>"`

To re-publish after a passcode change: `gh workflow run deploy.yml --repo ONE-Creative-Agency/<name>-preview --ref main` (and `--ref staging` if staging exists).

## Watching the publish and getting the link

1. About 10 seconds after the push: `gh run list --repo ONE-Creative-Agency/<name>-preview --branch <branch> --limit 1 --json databaseId,status,conclusion,createdAt`
2. If no run started within about 30 seconds: `gh workflow run deploy.yml --repo ONE-Creative-Agency/<name>-preview --ref <branch>`, then list again.
3. Wait for it: `gh run watch <id> --repo ONE-Creative-Agency/<name>-preview --exit-status` (about 1 minute).
4. The link: `gh run view <id> --repo ONE-Creative-Agency/<name>-preview --log | grep 'PREVIEW_URL=https'`
5. On failure: `gh run view <id> --repo ONE-Creative-Agency/<name>-preview --log-failed | tail -30`

| Error contains | Means | Who fixes |
|---|---|---|
| `PREVIEW_PASSCODE is not set` | Passcode on, no secret | Repo admin sets it, or Nicky |
| `site/index.html is missing` | No home page | Fix the files |
| `"siteId" must be` | Bad name in preview.json | Fix preview.json |
| `403` / `Permission denied` | Google-side permission | Nicky |
| `already exists` / `not available` (site create) | Firebase site name taken | Pick another siteId |
| "template placeholder" (run skipped) | preview.json not filled in | Fill it in |

## Studio pages (studio.oneagency.one)

What changes for `docs-studio` and `<name>-studio` repos (house-rules → Studio pages):

| What | Command or rule |
|---|---|
| List studio repos | `gh repo list ONE-Creative-Agency --limit 200 --json name --jq '.[].name' \| grep -- '-studio$'` |
| Get the shared docs repo | not in `<base>` yet: `cd "<base>" && gh repo clone ONE-Creative-Agency/docs-studio`; already there: `cd "<base>/docs-studio" && git fetch origin` |
| Docs already in it | `cd "<base>/docs-studio" && git ls-tree -d --name-only origin/main:site` |
| Create a studio page with its own repo | `cd "<base>" && gh repo create ONE-Creative-Agency/<name>-studio --template ONE-Creative-Agency/studio-template --private --clone` |
| Give the Studio team Write | `gh api -X PUT orgs/ONE-Creative-Agency/teams/studio/repos/ONE-Creative-Agency/<name>-studio -f permission=push` |
| Refresh the publishing script | as in Keep the publishing tools current, but from **`studio-template`**: `gh api repos/ONE-Creative-Agency/studio-template/contents/tools/build.js -H "Accept: application/vnd.github.raw" > tools/build.js.new && mv tools/build.js.new tools/build.js` |

**Names and links**
- `<name>-studio`: `siteId` is `one-<slug>-studio`, live link `https://studio.oneagency.one/<slug>/` (e.g. repo `oceana-onboarding-studio`, site `one-oceana-onboarding-studio`, link `studio.oneagency.one/oceana-onboarding/`). The repo name must end in `-studio`; the site ID 6–30 characters.
- `docs-studio`: site `one-docs-studio`. The list of docs is `https://studio.oneagency.one/docs/`; a doc is `https://studio.oneagency.one/docs/<doc-name>/`. `<doc-name>`: lowercase letters, numbers and hyphens, short and plain (`onboarding`, `traffic-process`, `rate-card-guide`).
- Check a link: `curl -s -o /dev/null -w '%{http_code}' https://studio.oneagency.one/<slug>/` (`200` = good).
- Adobe Fonts check and reminder: use `studio.oneagency.one` as `<domain>`.

**A new doc in `docs-studio`**
1. Its files go in `site/<doc-name>/`, with `index.html` as the doc's first page and its images, styles and scripts inside that folder (e.g. `site/<doc-name>/assets/`). Links inside the doc stay relative. Bringing in files: copy the site root's contents into `site/<doc-name>/`, never over `site/` itself.
2. Add the doc to `site/index.html`, newest first, between the `DOCS:START` and `DOCS:END` comments, with the same markup as the other lines: `<li><a href="<doc-name>/"><span class="t"><Title></span><span class="d"><YYYY-MM-DD></span></a></li>`.
3. Commit as `Docs: <Title>` (new) or `Docs: <Title> – <change>` (update).

**Shared staging.** `docs-studio` has one `staging` branch for everyone. Before publishing, show `git log --oneline origin/main..origin/staging`: if it holds other people's docs, say so, because publishing puts those live too, and ask before going ahead.

**No passcode, no job folder** for `docs-studio`. For a `<name>-studio` repo the passcode works as for previews, and the job folder copy goes to `03_Work Files/Studio page/<date> <label>`.

**Previews board:** studio pages go on the same board. `kind`: `Studio doc`, `Tool` or `App`. A `<name>-studio` repo is one row (`doc_id` = repo name). Each doc in `docs-studio` is its own row: `doc_id` = `docs-studio-<doc-name>`, `repo` = `docs-studio`, `client` = `ONE Agency`, `passcode` = `false`, `clientLink` = the doc's live link.

## Previews board (after every run)

ONE's **Sites and previews** board on the studio docs shows every preview, its stage, its links and what it waits on. Update the preview's row at the end of every preview-new and preview-update run that changed something (a new preview, a push to staging, a publish, a passcode change), before the wrap-up message.

- **Where:** one JSON file per row in the private repo `ONE-Creative-Agency/docs-studio`, at `src/data/boards/previews/<doc_id>.json`, where `<doc_id>` is the repo name unless said otherwise. They show on the studio docs at `https://studio.oneagency.one/docs/work/` about a minute after each write, and Ask ONE and search read them too. Board files are status, not docs: write them straight to `main`, no staging and no yes needed.
- **Read first:** `gh api repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/previews/<doc_id>.json --jq .sha` and `gh api repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/previews/<doc_id>.json -H "Accept: application/vnd.github.raw"` (the sha and the current JSON). A 404 means no row yet.
- **Write:** change only the fields that changed (every field for a new row), save the whole JSON as `<scratchpad>/board.json`, then `gh api -X PUT repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/previews/<doc_id>.json -f message="Board: <doc_id>, <stage>" -f content="$(base64 < "<scratchpad>/board.json" | tr -d '\n')" -f sha=<the sha you read>` (leave out `-f sha=` for a new row). A 409 or 422 means someone wrote it in between: read again and redo once.
- **Can't update** (403 or 404 on the repo itself: this person can't write to docs-studio): say so in one line in the wrap-up ("The previews board wasn't updated: ask Nicky for write access to docs-studio") and carry on. Never a reason to stop.
- **Never** put the passcode, keys, tokens or client messages on the board. Everyone at ONE with access can read it.

| Field | What |
|---|---|
| `client` | the client's name as people say it ("Dalton Foundry") |
| `repo` | the repo name |
| `kind` | what it is: `Website`, `Brand guide`, `Dashboard`, `3D walkthrough`, `Packaging`, `Logo directions`, or a short name of your own |
| `stage` | `building` (repo made, nothing on a link yet) · `staging` (the check link has work the client link doesn't) · `published` (the client link is up to date) · `archived` (only when the user says it's finished or replaced) |
| `designer` | first name of who is working on it |
| `round` | the latest commit label without the client name, e.g. `R18 new about page` |
| `credit` | `ONE Agency`, `Small Circle` or `""` |
| `passcode` | `true` or `false` (whether there's a passcode page, never the code) |
| `clientLink` | `https://<domain>/<slug>/` once published to the client, else `""` |
| `checkLink` | the latest staging link, else `""` |
| `checkLinkExpires` | 30 days after the last staging push, as `YYYY-MM-DD` |
| `waiting` | what's open, at most five: `[{"who": "Nicky" \| "Client" \| "Designer", "what": "<short line>"}]`; remove items that are done |
| `next` | `{"label": "<the next step, one line>", "prompt": "<the exact text to paste into Claude Code to do it>"}` |
| `note` | one optional line of context, or `""` |
| `updated` | now, as an ISO date-time |

Write in plain words for the studio, no em dashes. The `prompt` starts with the skill to run, e.g. `/preview-update Publish the dalton-2711 preview to the client.`
