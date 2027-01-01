# ONE Creative Agency · Claude Code plugins

**Getting the plugin:** in the Code tab, type `/`. If the preview skills are there, it came with your ONE account (organisation plugins). If not, add it yourself: `/plugin` → Marketplaces → Add marketplace → `ONE-Creative-Agency/claude-plugins` → install **one-client-preview** for **User**, then start a new session. Don't do both, or you'll get two copies of every skill.

**Releasing an update:** first run `claude plugin validate plugins/<plugin>` and fix any errors (a skill whose frontmatter fails to parse loads with no name or description, so Claude never uses it). Then push to `main`. Then click **Re-sync** on the marketplace page in Organisation settings (or let the GitHub webhook do it). People with a personal install update with `claude plugin marketplace update one-agency` and `claude plugin update one-client-preview@one-agency`.

| Plugin | What it does |
|---|---|
| `one-client-preview` | Client previews (websites, brand guides, dashboards, 3D walkthroughs): first-time setup, new preview, send to staging, publish to the client link, passcode page. |
| `one-client-site` | Client production websites (Astro + Sanity + Cloudflare): new site from `ONE-Creative-Agency/site-template`, build from the design, launch, updates. |
| `threejs` | Current three.js knowledge for 3D work (r186, React Three Fiber, glTF optimisation). Copied from cloudai-x/threejs-skills, MIT. |
| `scroll-craft` | Scroll-driven landing pages (video scrubbing, layered heroes, pinned sections), checked at every scroll position. Copied from nateherkai/scroll-craft, MIT, without its paid image generator. |
| `modern-web-guidance` | Google Chrome's modern web platform guidance for coding agents (current CSS, HTML and browser APIs instead of legacy patterns). Referenced from GoogleChrome/modern-web-guidance, not copied, so it follows Google's updates. Runs through `npx`, so it needs Node. |

Owner: Nicky.
