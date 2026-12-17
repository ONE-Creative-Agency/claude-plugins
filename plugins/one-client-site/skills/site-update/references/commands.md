# Command reference (Claude Code Bash: Git Bash on Windows, zsh/bash on a Mac)

All commands are bash. Quote paths with spaces. Work out the OS once: `uname -s` (`MINGW…`/`MSYS…` = Windows, `Darwin` = Mac).

`<base>` is the user's project folder: `git config --global --get one.siteFolder`, or else `git config --global --get one.previewFolder` (the same folder previews use). `<repo>` is `<base>/<client>-site`. Run repo commands as `cd "<repo>" && …` in one call, because the working folder may reset between calls.

## Checks

| What | Command |
|---|---|
| GitHub CLI and login | `gh auth status` |
| Who is logged in | `gh api user --jq .login` |
| Org membership | `gh api user/memberships/orgs/ONE-Creative-Agency --jq .state` (`active` = good) |
| Studio team | `gh api orgs/ONE-Creative-Agency/teams/studio/memberships/$(gh api user --jq .login) --jq .state` |
| Node (required: builds and local checks) | `node --version` (22 or newer) |

Anything missing here, or the Sanity connector or Sanity login (see Sanity below): run the **site-setup** skill, which checks everything and installs or connects what's missing, asking first. Its install commands: GitHub CLI `winget install --id GitHub.cli -e --source winget --accept-package-agreements --accept-source-agreements` (Mac: `brew install gh`) and log in with `gh auth login --hostname github.com --git-protocol https --web` in the background, showing the one-time code. Missing Node: `winget install --id OpenJS.NodeJS.LTS -e --source winget --accept-package-agreements --accept-source-agreements` (Mac: `brew install node`), with the user's OK. On Windows a new install needs Claude Code restarted to be on the PATH.

## Repos

| What | Command |
|---|---|
| List client sites | `gh repo list ONE-Creative-Agency --limit 200 --json name --jq '.[].name' \| grep -- '-site$'` |
| Create a new site | `cd "<base>" && gh repo create ONE-Creative-Agency/<client>-site --template ONE-Creative-Agency/site-template --private --clone` |
| Studio team Write | `gh api -X PUT orgs/ONE-Creative-Agency/teams/studio/repos/ONE-Creative-Agency/<client>-site -f permission=push` |
| Clone an existing site | `cd "<base>" && gh repo clone ONE-Creative-Agency/<client>-site` |
| Install packages | `cd "<repo>" && npm ci` (first time after cloning, and after `package-lock.json` changes) |

A fresh template clone can be empty for a few seconds while GitHub copies the template: wait 5 seconds, then `git pull`.

## Local checks

| What | Command |
|---|---|
| Build (reads published Sanity content) | `cd "<repo>" && npm run build` |
| Preview the site and the Studio | `cd "<repo>" && npm run dev` in the background, then open `http://localhost:4321` (Studio: `/admin`) in the browser pane |
| Contact form endpoint | after a build: `cd "<repo>" && npx wrangler dev --env staging --port 8799` in the background; the form answers on `http://localhost:8799` |

Stop background servers when done.

## Shared files (before every push)

`cd "<repo>" && node .one/refresh.mjs`

- "Shared files are up to date": carry on.
- "Refreshed from …" with a list: ONE's fixes came in. Build locally (`npm run build`) to check nothing broke, then commit them on their own: `git add -A && git commit -m "Refresh ONE's shared files (template <short sha>)"`. Mention it in one line ("ONE's latest fixes to the shared files came in: <files>"). If the build breaks, stop and tell Nicky with the error line; don't push.
- "Couldn't refresh": usually not logged in to GitHub or no access to `site-template` (Studio team). Say so and carry on with the push; mention it in the wrap-up.
- A site made before shared files existed has no `.one/` folder: tell Nicky it needs bringing in line with the template once (Nicky's call, not part of a normal publish).

## Publishing

| What | Command |
|---|---|
| Send to staging (first time) | `cd "<repo>" && git checkout -b staging && git add -A && git commit -m "<message>" && git push -u origin staging` |
| Send to staging (after) | `cd "<repo>" && git checkout staging && git add -A && git commit -m "<message>" && git push origin staging` |
| Watch the run | `cd "<repo>" && sleep 5 && gh run watch $(gh run list --branch <branch> --limit 1 --json databaseId --jq '.[0].databaseId') --exit-status` |
| The address it deployed to | `cd "<repo>" && gh run view $(gh run list --branch <branch> --limit 1 --json databaseId --jq '.[0].databaseId') --log \| grep -oE 'SITE_URL=https://[^ ]+' \| head -1` |
| Why a run failed | `gh run view <id> --log-failed \| tail -30` |
| Publish staging to the live site (after a yes) | `cd "<repo>" && git checkout main && git pull --ff-only && git merge --ff-only staging && git push origin main && git checkout staging` |
| Rebuild without a code change | `cd "<repo>" && gh workflow run deploy.yml --ref <branch>` |

If `merge --ff-only` refuses, main has changes staging doesn't: `git checkout staging && git merge main`, push staging, check it, then try again.

A run that fails with "CLOUDFLARE_API_TOKEN / CLOUDFLARE_ACCOUNT_ID are missing" means the repo's Cloudflare secrets aren't set yet; an authentication error at Deploy means the token was rolled or expired and this repo still has the old value. See Cloudflare deploy secrets below.

## GitHub settings (environments)

The `staging` and `production` environments appear after the first run on each branch.

Non-secret variables Claude may set **after the user's yes** (one command per variable):
`cd "<repo>" && gh variable set <NAME> --env <staging|production> --body "<value>"`

| Variable | Environment | Value |
|---|---|---|
| `CONTACT_TO` | both | where enquiries go, e.g. `info@client.com` (several: comma-separated) |
| `CONTACT_FROM` | both | the sender, e.g. `website@client.com`, on a domain set up for Cloudflare Email Sending |
| `TURNSTILE_SITE_KEY` | both | the Turnstile widget's site key (public) |
| `SITE_URL` | production | the real address at launch, e.g. `https://client.com` |
| `CF_ANALYTICS_TOKEN` | production | only if Web Analytics isn't switched on automatically for the domain |

List them: `gh variable list --env <env>`. A change only takes effect on the next deploy (`gh workflow run deploy.yml --ref <branch>`).

**Secrets are Nicky's.** Per site: `TURNSTILE_SECRET` and `SANITY_WRITE_TOKEN` (environment secrets in the repo, both environments); check they exist without seeing them with `gh secret list --env <env>`. The Cloudflare deploy secrets and the client review passcode (`STAGING_PASSCODE`) have their own sections below.

## Cloudflare deploy secrets

`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` are **repo secrets on every `<client>-site` repo**, with the same values everywhere. ONE is on GitHub Free, where organisation secrets don't reach private repos, so they're copied to each repo from a **keys file** on the computer of each person who makes sites (Nicky, and any teammate set up by site-setup).

- **The token** is ONE's Cloudflare *account* API token named **`github-deploys`** (Workers permissions). One token serves every site. Cloudflare never shows its value again after creation.
- **The keys file:** `~/.one/cloudflare.env` (Windows: `C:\Users\<name>\.one\cloudflare.env`), outside every repo and every synced folder, made by **site-setup**. Two lines, filled in by the person themselves in Notepad / TextEdit, never in chat. Teammates get the values from Nicky through ONE's password manager or in person, never by chat, email or Slack:
  ```
  CLOUDFLARE_API_TOKEN=
  CLOUDFLARE_ACCOUNT_ID=
  ```
  **Claude never opens, prints, copies or commits this file.** Check it's filled in without showing values: `grep -cE '^CLOUDFLARE_(API_TOKEN|ACCOUNT_ID)=.+' ~/.one/cloudflare.env` must print `2`.

| What | Command |
|---|---|
| Is it set on a repo? (names only) | `gh secret list --repo ONE-Creative-Agency/<repo>` |
| Set both on one repo (after the user's yes) | `bash ~/.one/copy-cloudflare-keys.sh <repo>` (the copy script below) |
| Repos that have them (for a roll) | `for r in $(gh repo list ONE-Creative-Agency --limit 300 --json name --jq '.[].name \| select(endswith("-site"))'); do gh secret list --repo ONE-Creative-Agency/$r \| grep -q '^CLOUDFLARE_API_TOKEN' && echo $r; done` |

**The copy script** `~/.one/copy-cloudflare-keys.sh`, saved next to the keys file by site-setup (no secrets in it). It reads the keys file, refuses to send an empty value, sets both secrets together and lists their names:
```
#!/usr/bin/env bash
# Copies ONE's Cloudflare deploy keys from ~/.one/cloudflare.env into a site repo's secrets.
# Usage: bash ~/.one/copy-cloudflare-keys.sh <repo>   (never prints the values)
set -euo pipefail
repo="${1:?usage: copy-cloudflare-keys.sh <repo>}"
eval "$(tr -d '\r' < "$HOME/.one/cloudflare.env")"
if [ -z "${CLOUDFLARE_API_TOKEN:-}" ] || [ -z "${CLOUDFLARE_ACCOUNT_ID:-}" ]; then
  echo "Stopped: a value is empty in ~/.one/cloudflare.env. Nothing was sent." >&2; exit 1
fi
printf %s "$CLOUDFLARE_API_TOKEN" | gh secret set CLOUDFLARE_API_TOKEN --repo "ONE-Creative-Agency/$repo"
printf %s "$CLOUDFLARE_ACCOUNT_ID" | gh secret set CLOUDFLARE_ACCOUNT_ID --repo "ONE-Creative-Agency/$repo"
gh secret list --repo "ONE-Creative-Agency/$repo" | grep '^CLOUDFLARE_'
```

Run it (after the user's yes): `bash ~/.one/copy-cloudflare-keys.sh <repo>`. Both secrets must show a new time in its output. Always set the pair with the script, never piece by piece: pasted lines that run in another shell, or without the keys loaded, set **empty** secrets that GitHub accepts silently, and the deploy then fails with the missing-secrets message.

The values travel through stdin, never as command arguments, so they don't show in the output. Setting secrets needs admin rights on the repo: whoever creates a repo with site-new gets them, and Nicky has them on every repo. On someone else's repo a `403`/`HTTP 404` from `gh secret set` means no admin rights: hand it to Nicky. If Claude Code's auto mode blocks it, don't work around it: ask Nicky to run it themselves in the Claude app's Terminal panel (Windows PowerShell: `& "C:\Program Files\Git\bin\bash.exe" ~/.one/copy-cloudflare-keys.sh <repo>`; Mac: `bash ~/.one/copy-cloudflare-keys.sh <repo>`), then check with `gh secret list`.

- **No keys file on this computer:** run **site-setup** (step 8) first: it makes the file, and the person asks Nicky for the values. Never ask for the values in chat. If they can't get them now, carry on and put "set Cloudflare secrets for `<repo>`" on Nicky's handover; on Nicky's computer that's the copy script.
- **Rolling the token** (lost, leaked, or expired): Nicky clicks **Roll** on `github-deploys` in Cloudflare (the old value stops working at once), pastes the new value into the keys file, sends it to everyone else who has a keys file (password manager or in person), then says **update the Cloudflare token on all sites**. Claude lists the repos that have it (command above), shows the list, and after a yes runs the copy script for each. Each site picks it up on its next run; nothing else changes.
- **Paid GitHub plan later:** org secrets with repository access "Private repositories" would replace all of this. Repo secrets override org ones, so the repo copies would then need deleting.

## Client review (staging link behind a passcode, Sanity logins)

Before launch the staging link is also the client's review link. With the `STAGING_PASSCODE` secret in the repo's `staging` environment, the deploy switches on a passcode page (ONE's shared Worker) on every page of the staging link, `/admin` included. Visitors stay signed in for 30 days; a new passcode signs everyone out. The live site never has it.

**Staging address** in `wrangler.jsonc` (`env.staging`): `"routes": [{ "pattern": "<repo>.studioreview.page", "custom_domain": true }]`. The deploy then creates the address on ONE's `studioreview.page` domain in Cloudflare; nothing else to set. Sites made with `"routes": []` there get it added once, then a push to staging.

**Staging assets block** in `wrangler.jsonc` (`env.staging`, after `"routes"`), so every page passes through the Worker on staging. Sites made before ONE's template had it need it added once; without it the deploy stops with an error rather than publishing unlocked:
```
      "assets": {
        "directory": "./dist",
        "binding": "ASSETS",
        "html_handling": "auto-trailing-slash",
        "not_found_handling": "404-page",
        "run_worker_first": true
      },
```

| What | Command |
|---|---|
| Is a passcode set? (name only) | `gh secret list --env staging --repo ONE-Creative-Agency/<repo>` |
| Set or change it (after the user's yes; needs repo admin) | `gh secret set STAGING_PASSCODE --env staging --repo ONE-Creative-Agency/<repo> --body "<passcode>"` |
| Apply it | `cd "<repo>" && gh workflow run deploy.yml --ref staging`, watch; the log shows `Client review passcode: on` |
| Take it off (Nicky) | `gh secret delete STAGING_PASSCODE --env staging --repo ONE-Creative-Agency/<repo>`, then redeploy staging |
| Who has Sanity access | `cd "<repo>" && npx sanity users list --invitations` |
| Invite an editor (after the user's yes; needs Sanity project admin) | `cd "<repo>" && npx sanity users invite <email> --role <editor\|administrator\|viewer>` |

- The passcode is light gatekeeping, not real security. Never write it in a file, commit message, the board or a handover; it lives in the GitHub secret and with the job in ONE Flow.
- **Sanity roles depend on the project's plan.** Free: Administrator and Viewer only. Growth and up: also Editor (edit and publish, no project settings), Contributor (drafts only) and Developer. Editors and Administrators take a paid seat on Growth; Viewers are free. If `--role editor` is refused, the project is on Free: ask (site-update → Job G).
- An invite is an email from Sanity to someone outside ONE: always confirm the addresses and role first. Pending invites show in `users list --invitations`; a person who signs in with a different method than they were invited with arrives as a separate account with no access (Nicky removes it and re-invites).
- The client's editors use the Studio at `<check link>/admin` before launch and `https://<domain>/admin` after; the CORS addresses already cover both.

## Sanity (Sanity MCP tools)

Use the Sanity connector's tools (`create_project`, `list_datasets`, `create_dataset`, `add_cors_origin`, `create_documents`, `patch_documents`, `publish_documents`, `query_documents`, `dataset_assets_upload_from_url`, `assets_upload_status`). If they aren't available or ask for authorisation, tell the user to connect Sanity (Customize → Connectors, ONE's Sanity organisation), or hand the step to Nicky.

| What | How |
|---|---|
| New project | `create_project` in organisation `oubftl5le`, named "<Client> website". Never in a personal organisation. |
| Dataset | `production`, **public** read. Create it with `create_dataset` if `list_datasets` doesn't show it. |
| Allowed web addresses (CORS, with credentials) | `http://localhost:4321`, `https://<repo>.studioreview.page`, `https://<repo>-staging.one-agency.workers.dev`, `https://<repo>.one-agency.workers.dev`; at launch the real domain and `www.` |
| Starter content | create each document in the repo's `sanity/starter-content.ndjson` (one JSON per line) with `create_documents`, then `publish_documents` |
| Photos | `dataset_assets_upload_from_url` (e.g. from the preview's staging link), wait with `assets_upload_status`, then reference as `{"_type":"image","asset":{"_type":"reference","_ref":"<asset id>"},"alt":"…"}` |
| Translation link (multi-language) | a `translation.metadata` document, id `translation-metadata-page-<name>`: `{"schemaTypes":["page"],"translations":[{"_key":"en","_type":"internationalizedArrayReferenceValue","language":"en","value":{"_type":"reference","_ref":"page-<name>-en","_weak":true}}, …one per language]}` |

Document ids: `siteSettings-<lang>`, `navigation-<lang>`, `page-<name>-<lang>`. Every array item needs a unique `_key`. Publish after creating or patching (drafts don't reach the site).

**Rebuild on publish.** Every site's Sanity project has one webhook, "Rebuild site", that calls ONE's rebuild relay (`https://one-rebuild-relay.one-agency.workers.dev/sanity/<repo>`). The relay runs the repo's deploy on the branch in `site.config.js` → `rebuildBranch` (`'staging'` until launch, `'main'` after). The webhook holds no key.

| What | Command |
|---|---|
| Sanity login on this computer (once; opens the browser) | `cd "<repo>" && npx sanity login` |
| Create or fix the webhook | `cd "<repo>" && node .one/sanity-webhook.mjs` |
| Check it | `cd "<repo>" && node .one/sanity-webhook.mjs --check` (✓ = set up correctly) |

- "Not logged in to Sanity": run the login (the user picks the same account they use for Sanity, in the browser), then try again.
- "can't manage webhooks": the user isn't an Administrator of that Sanity project; Nicky adds them.
- The relay can only rebuild a branch that exists: before the first push to `staging`, a publish does nothing (harmless).
- An older site whose webhook still calls GitHub with a token: running the script points it at the relay and removes the token. Tell Nicky the old token can then be revoked.

## Large files

Cloudflare refuses any single file over 25 MB. Before pushing: `cd "<repo>" && find public -type f -size +24M`. Videos go in Sanity (file field) or are compressed; never commit them over 24 MB.

## Sites board (after every run)

ONE's **Sites and previews** board on the studio docs shows every client site, its stage and what it waits on. Update the site's row at the end of every site-new, site-build, site-launch and site-update run, before the wrap-up message.

- **Where:** one JSON file per row in the private repo `ONE-Creative-Agency/docs-studio`, at `src/data/boards/sites/<doc_id>.json`, where `<doc_id>` is the repo name unless said otherwise. They show on the studio docs at `https://studio.oneagency.one/docs/work/` about a minute after each write, and Ask ONE and search read them too. Board files are status, not docs: write them straight to `main`, no staging and no yes needed.
- **Read first:** `gh api repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/sites/<doc_id>.json --jq .sha` and `gh api repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/sites/<doc_id>.json -H "Accept: application/vnd.github.raw"` (the sha and the current JSON). A 404 means no row yet.
- **Write:** change only the fields that changed (every field for a new row), save the whole JSON as `<scratchpad>/board.json`, then `gh api -X PUT repos/ONE-Creative-Agency/docs-studio/contents/src/data/boards/sites/<doc_id>.json -f message="Board: <doc_id>, <stage>" -f content="$(base64 < "<scratchpad>/board.json" | tr -d '\n')" -f sha=<the sha you read>` (leave out `-f sha=` for a new row). A 409 or 422 means someone wrote it in between: read again and redo once.
- **Can't update** (403 or 404 on the repo itself: this person can't write to docs-studio): say so in one line in the wrap-up ("The sites board wasn't updated: ask Nicky for write access to docs-studio") and carry on. Never a reason to stop.
- **Never** put keys, tokens, passwords or client messages on the board. Everyone at ONE with access can read it.

| Field | What |
|---|---|
| `client` | the client's name as people say it ("UnBread") |
| `repo` | the repo name |
| `stage` | `not-started` · `building` (site-new done, site-build under way) · `staging` (built and on the check link for the client) · `live` (published on the client's domain) |
| `paused` | `true` when the client asked to wait, otherwise `false` |
| `designer` | first name of who builds it |
| `languages` | e.g. `["English", "Arabic"]`, main language first |
| `contact` | where the contact form goes, or `""` |
| `design` | where the approved design is, in a few words |
| `checkLink` | `https://<repo>.studioreview.page` once staging has deployed, else `""` |
| `liveUrl` | the live address once launched, else `""` |
| `waiting` | what's open, at most five: `[{"who": "Nicky" \| "Client" \| "Designer", "what": "<short line>"}]`; remove items that are done |
| `next` | `{"label": "<the next step, one line>", "prompt": "<the exact text to paste into Claude Code to do it>"}` |
| `note` | one optional line of context, or `""` |
| `updated` | now, as an ISO date-time |

Write in plain words for the studio, no em dashes. The `prompt` starts with the skill to run, e.g. `/site-build Build the UnBread site from the design in ONE-Creative-Agency/unbread-source.`

## SEO reports

ONE's monthly SEO reports live in the private repo `ONE-Creative-Agency/one-seo-reports`, from free sources only: Google Search Console, Bing Webmaster Tools, Cloudflare Web Analytics, PageSpeed Insights and ONE's own site audit. A GitHub Action runs on the 3rd of each month for every site in its `sites.json` and commits `reports/<repo>/<YYYY-MM>.json`. Keys are repo secrets that only Nicky sets; never ask for them or put them anywhere else.

- **Get the repo:** clone it into `<base>` if it isn't there (`gh repo clone ONE-Creative-Agency/one-seo-reports`), otherwise `git -C "<base>/one-seo-reports" pull --ff-only`. Node 22+, nothing to install.
- **Run a report now:** `gh workflow run collect.yml --repo ONE-Creative-Agency/one-seo-reports -f site=<repo>` (add `-f month=YYYY-MM` for a given month), watch it (`gh run watch`), then pull. The audit alone can also run locally: `node collect.mjs --site <repo> --only audit`; don't commit local runs, the Action does that.
- **Which sources ONE can read:** run the workflow with `-f check=true` and read the log. It lists the Search Console properties and Bing sites the keys can see.
- **Add or change a site:** edit `sites.json` (`repo`, `client`, `url` = live home page, `searchConsole` = `sc-domain:<domain>` or the URL-prefix property, `bing` = the site URL as Bing shows it, `cloudflareSiteTag`). Leave a source `null` until ONE has access. Commit `<Client>: SEO report settings` and push to `main` (this repo has no staging).
- **Put it on the board:** `node board-doc.mjs <repo> > "<scratchpad>/seo-<repo>.json"`, then add two things before writing it:
  - `fixes`: the three changes that would help most, in order, each `{"title": "<what to do, one sentence>", "why": "<the evidence from the report, with numbers>", "who": "<Designer | Nicky | Client | site-launch | in Sanity>"}`. Base them only on the report (audit issues, falling clicks or positions, slow pages, searches with many impressions but few clicks, pages that rank 5 to 20). Never invent search volumes or rankings the report doesn't have.
  - `note`: one line of context, or `""`.
  Then write it to the board the same way as a site row (Sites board, above), at `src/data/boards/seo/<repo>.json`: read the sha, replace the whole file, or create it. If the write is refused, say so in one line in the wrap-up.

**Search Console and Bing access, per site** (Nicky's part; Claude writes the handover):
- **ONE sets it up:** a Search Console Domain property `sc-domain:<domain>`, verified with a DNS TXT record (easiest when the domain is on ONE's Cloudflare). Add the service account (its email is in the one-seo-reports README) as a **Restricted** user. In Bing Webmaster Tools, **Import from Google Search Console**. Submit `https://<domain>/sitemap-index.xml` in both.
- **The client already has Search Console:** keep their property; it holds their history, and a new property would start empty. Ask the owner to add ONE's Google account as **Full** user and the service account as **Restricted** (Settings, Users and permissions, Add user). Or, if the domain's DNS is on ONE's Cloudflare, Nicky verifies ONE as a second owner of the same property with ONE's own TXT record: the client keeps theirs and both see the same data.
- **Moving DNS to Cloudflare:** copy every `google-site-verification=` and Bing (`msvalidate`/CNAME) verification record across with the others, or the client loses verification.
- **The client already has Bing:** ask them to add ONE's Bing account (Settings, User management, Read-only is enough), or ONE adds the site in its own account too; each verified user sees the same data.
- **Old site replaced by the new one:** keep the same properties. Never remove the old property or its sitemap before the redirects are live.
