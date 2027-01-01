# scroll-craft

Builds landing pages where scrolling drives the story: it plays a video frame by frame, moves layers at different speeds, pins sections or flies through one continuous scene. It then opens the page in a hidden browser and checks it at every scroll position for dead scroll, stuck clips and unreadable text.

**Use it:** ask for "a scroll-driven landing page", "a site where scrolling plays a video" or "scrollytelling", or type `/scroll-craft`. Publish the result with `one-client-preview`.

**Needs:** Node 18+ and Chrome. For video, a full ffmpeg (Windows: `winget install Gyan.FFmpeg`, Mac: `brew install ffmpeg`). Claude checks these and asks before installing anything.

**Images and video:** bring your own, or make them in the studio's approved tools. This copy can't generate them.

## Source

Copied from [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft), MIT, by Nate Herk. See `LICENSE`.

- **Commit:** `75d81f7` (30 September 2026, version 0.3.1)
- **Path taken:** `plugins/nateherk-design/skills/scroll-craft/`

**ONE's edits, to put back after every update:**
1. Removed `scripts/kie.mjs`, which uploads files to KIE.ai and spends credits there, with every mention of it in `SKILL.md`, `scripts/doctor.mjs`, `references/assets.md`, `verify.md`, `worlds.md` and `approved-collection.md`.
2. Added the "ONE rules" section at the top of `SKILL.md`. It must always survive.
3. Removed `allowed-tools` from `SKILL.md`, so Claude still asks before running commands.
4. Narrowed the description, so it doesn't take over ordinary website work.
5. Left out `CHANGELOG.md` and the author's local folder path in `references/hero-depth.md`.
