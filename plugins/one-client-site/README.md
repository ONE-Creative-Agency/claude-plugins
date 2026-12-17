# ONE client site (Claude Code plugin)

Takes an approved client design to a live production website, and keeps it running: **Astro** pages, **Sanity** editor at `/admin`, **Cloudflare Workers** hosting on ONE's account, published by **GitHub Actions** (nobody logs in to Cloudflare).

## Skills
- **site-setup**: once per computer, for everyone who builds sites. Checks everything below and installs or connects what's missing (Git and Git Bash, GitHub, Node, the Sanity connector and login, the projects folder, the Cloudflare keys file and copy script), asking first. The other skills send you here when something's missing.
- **site-new**: new `<client>-site` repo from `ONE-Creative-Agency/site-template`, Studio team access, the client's Sanity project with starter pages and languages, Nicky's handover, first push to staging.
- **site-build**: brings the design in (a client preview, Astro source or HTML), turns repeated blocks into Sanity sections, moves the content into Sanity, adds other languages, compares with the design, sends to staging.
- **site-launch**: pre-launch checks, an SEO baseline and redirects for any old site, domain and DNS (moved to Cloudflare or kept at the client's host), contact form email, Turnstile, analytics, Search Console and Bing access, go-live after a clear yes.
- **site-update**: content changes in Sanity, design changes via staging, settings, failed publishes, form messages, the monthly SEO report, and **sharing the site with the client** before launch: the staging link behind a passcode page as their review link, and Sanity logins for their editors.

## Needs
- Claude Code with the GitHub CLI logged in to **ONE-Creative-Agency** (the one-client-preview plugin's preview-setup does this), and Node 22+.
- The Sanity connector, authorised for ONE's Sanity organisation (or Nicky does the Sanity steps), and a Sanity login on the computer (`npx sanity login`, once) for the rebuild webhook.
- ONE's rebuild relay (`ONE-Creative-Agency/one-rebuild-relay`), set up once by Nicky.
- ONE's SEO reports (`ONE-Creative-Agency/one-seo-reports`): free sources only, keys set once by Nicky (see its README).

## Addresses
- `staging` → `https://<repo>-staging.one-agency.workers.dev` (studio check link, never indexed; also the client's review link before launch, behind a passcode page)
- `main` → the live site: `https://<repo>.one-agency.workers.dev`, then the client's domain after launch

Every run updates ONE's **Sites and previews** board on the studio docs (https://studio.oneagency.one/docs/work/, data in `ONE-Creative-Agency/docs-studio` under `src/data/boards/`): stage, links, what each site waits on and the next prompt. Its SEO section shows each site's monthly report and the three things to fix next. Designers need write access to docs-studio.

Cloudflare deploy access (`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`) is kept in a keys file on each site builder's computer (`~/.one/cloudflare.env`, made by site-setup; the values come from Nicky, never by chat) and copied into each new site repo by site-new; ONE is on GitHub Free, so org secrets can't reach private repos. Admin steps (Sanity webhook and logins, DNS, Turnstile, email sending) are handed to Nicky as a checklist. Owner: Nicky.
