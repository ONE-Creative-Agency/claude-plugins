---
name: site-setup
description: First-time setup for ONE client production websites in Claude Code, once per computer. Run it for anyone at ONE building their first client site. Checks everything the site skills need and installs or connects what's missing, asking first - Git and Git Bash, the GitHub CLI and login, ONE-Creative-Agency and the Studio team, Node 22+, the Sanity connector for ONE's Sanity organisation, the Sanity login for publish rebuilds, the projects folder, and the Cloudflare keys file and copy script for site deploys (adding the keys to their site repo). Use when someone says "set me up for client websites", "site setup", "one site init", "get my computer ready for site-new", "I've never built a production site", or when site-new, site-build, site-launch or site-update finds something missing.
---

# Site setup (once per computer)

Get this computer ready for **site-new**, **site-build**, **site-launch** and **site-update**. Read `references/house-rules.md` and `references/commands.md` first. Safe to run again at any time: it only fixes what's missing.

## 1. Say what's about to happen

Roughly: "I'll check your computer has what client websites need: Git and Git Bash, GitHub, Node, access to ONE's Sanity, a folder for your sites, and ONE's Cloudflare deploy keys (you'll need those from Nicky). I'll install or connect what's missing and ask before installing anything. About fifteen minutes the first time."

## 2. Check everything (no changes yet)

Run each check (commands.md → Checks and Sanity), then show one line per item, ✅ ready / ❌ missing / ⚠️ needs Nicky:

| Item | Check |
|---|---|
| Git | `git --version` (on a Mac this may open a box offering the developer tools: tell the user to click **Install**) |
| Git Bash (Windows only) | `test -x "/c/Program Files/Git/bin/bash.exe" && echo ok`, or `where.exe bash` lists `Git\bin\bash.exe` |
| GitHub CLI and login | `gh auth status` |
| Git name and email | `git config --global user.name` and `user.email` |
| ONE-Creative-Agency | org membership `active` |
| Studio team | team membership `active` |
| Node 22 or newer | `node --version` |
| Projects folder | `git config --global --get one.siteFolder`, else `one.previewFolder` |
| Sanity connector | the Sanity MCP tools are available and `list_organizations` returns without asking for authorisation |
| ONE's Sanity organisation | `list_organizations` includes `oubftl5le` |
| Cloudflare keys file | `grep -cE '^CLOUDFLARE_(API_TOKEN\|ACCOUNT_ID)=.+' ~/.one/cloudflare.env` prints `2` (never show the file) |
| Copy script | `test -f ~/.one/copy-cloudflare-keys.sh && echo ok` |
| Sanity login (for rebuild on publish) | `cd "<base>" && npx -y sanity@latest projects list` prints a table (not "You must login first") |

If everything is ✅, say so in one line, then go to step 9.

## 3. GitHub (Git, GitHub CLI, login, name, organisation, Studio team)

If the **preview-setup** skill (one-client-preview plugin) is available, run it for these items: it's the same setup previews use. Otherwise:
- Ask once (question box, naming what's missing): "Yes, install them" / "Not now". Install with the commands in commands.md → Checks. Git on Windows comes with **Git Bash**, the terminal the site skills use: `winget install --id Git.Git -e --source winget --accept-package-agreements --accept-source-agreements` (Mac: the developer tools box above, or `xcode-select --install`). Explain in one line: "Git Bash is a small terminal that comes with Git; the site skills and the Cloudflare keys script run in it." If Windows asks "Do you want to allow this app to make changes?", tell the user to click **Yes**. A new install needs Claude Code restarted on Windows (commands.md).
- Log in: `gh auth login --hostname github.com --git-protocol https --web` in the background. Show the **one-time code** and **https://github.com/login/device** in bold, wait for "Logged in as …", then `gh auth setup-git`.
- Name and email missing: offer the ones from `gh api user --jq '.name,.email'` in a question box, then `git config --global user.name "…"` and `user.email "…"`.
- Organisation 404: "Send Nicky your GitHub username **<login>** and ask to be invited to ONE-Creative-Agency and the Studio team." `pending`: accept it with `gh api -X PATCH user/memberships/orgs/ONE-Creative-Agency -f state=active`, after telling the user.

## 4. Node

Missing or older than 22: ask, then install (commands.md → Checks). Node builds the site on this computer so pages can be checked before they go online.

## 5. Sanity connector

Sanity is where each client's pages and photos live; Claude uses its connector to create the project and fill in the content.
- **Tools not available, or asking for authorisation:** tell the user: "In Claude, open **Customize → Connectors**, find **Sanity**, click **Connect** and log in with your work Sanity account. When it asks which organisation, pick **ONE Creative Agency**. Then start a new Claude Code session in the same folder and say **site setup** again." Claude can't connect it for them.
- **Connected but `oubftl5le` isn't listed:** ⚠️ "Ask Nicky to invite **<your Sanity email>** to ONE's Sanity organisation, with permission to create projects. Accept the email, then run site setup again." Never create client projects in a personal organisation.

## 6. Sanity login on this computer

Needed once, so the site's "Rebuild site" webhook can be set up (publishing in Sanity then updates the site).
`cd "<base>" && npx -y sanity@latest login` in the background. It opens the browser: the user picks the **same login** as the connector (Google, GitHub or email). Wait until it says "Login successful", then repeat the check.

## 7. Projects folder

If no folder is saved: explain "each client site gets its own folder, linked to GitHub, inside one parent folder". Ask in a question box: `C:\GitHub_Local` (Recommended) on Windows, `~/GitHub_Local` on a Mac, or another path. **Never** the NAS or a Google Drive, Dropbox, OneDrive or iCloud folder (syncing fights with Git). Create it and save it: `git config --global one.siteFolder "<path>"` (Windows: the `C:/GitHub_Local` form).

## 8. Cloudflare keys (everyone who builds sites)

Every client site deploys to Cloudflare with two keys, `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. ONE is on GitHub Free, so each site repo needs its own copy. Each site builder keeps them once in a private file on their computer and the copy script puts them into each new site (commands.md → Cloudflare deploy secrets). Skip anything the checks showed as ready.

1. **Explain:** "Each site you make needs ONE's Cloudflare deploy keys. I'll make a private file on your computer for them and a small script that copies them into a site. You paste the values in yourself; I never see them."
2. **Folder and empty file**, never overwriting a filled-in one: `mkdir -p ~/.one && [ -s ~/.one/cloudflare.env ] || printf 'CLOUDFLARE_API_TOKEN=\nCLOUDFLARE_ACCOUNT_ID=\n' > ~/.one/cloudflare.env`, then `chmod 600 ~/.one/cloudflare.env`. On Windows that's `C:\Users\<name>\.one\`: outside every site folder and every synced folder.
3. **The copy script:** save it (commands.md → Cloudflare deploy secrets → The copy script) as `~/.one/copy-cloudflare-keys.sh`, overwriting any older copy. It holds no secrets.
4. **Get the values:**
   - **Nicky:** the `github-deploys` token (Cloudflare → Manage Account → Account API Tokens; if its value is lost, **Roll** it first, then offer the roll steps for all sites and all teammates) and the account ID (Workers & Pages, right-hand side).
   - **Anyone else:** ⚠️ "Ask Nicky for ONE's Cloudflare deploy token and account ID. Nicky shares them through ONE's password manager or in person, **never by chat, email or Slack**, and never here." If they don't have them yet, finish the rest of setup, mark this ⚠️ in step 9 and tell them to say **site setup** again once they do.
5. **Paste them in:** open the file, Windows `notepad "$(cygpath -w ~/.one/cloudflare.env)"`, Mac `open -e ~/.one/cloudflare.env`. Tell them: paste the token after `CLOUDFLARE_API_TOKEN=` and the account ID after `CLOUDFLARE_ACCOUNT_ID=`, no spaces or quotes, save, close Notepad / TextEdit, then say **done**. If someone pastes a value in chat, stop: tell them it must be rolled (Nicky) and don't use it.
6. **Check** without showing values: the keys-file check must print `2`.
7. **Their site repos:** list the `-site` repos they work on that lack the secrets (`gh secret list --repo ONE-Creative-Agency/<repo>` shows no `CLOUDFLARE_` names). For each, after a yes, run `bash ~/.one/copy-cloudflare-keys.sh <repo>` and check both names show a new time. If Claude Code's auto mode blocks it, give them the line to run themselves in **Git Bash** (Windows: Start menu → Git Bash; Mac: Terminal) and wait for **done**. A permission error means they aren't admin of that repo: hand it to Nicky. New sites get the keys automatically in **site-new**.

## 9. Done

Three or four lines: what's ready, anything still waiting on Nicky (and the exact message to send), anything skipped with "Not now". Then:
- "To start a client's production site, say **new client website**."
- "To work on an existing one, open Claude Code on its folder in <base> and say what to change."
