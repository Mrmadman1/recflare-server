# Handoff for Claude: RecFlare work

Written 2026-11-29. Read this first, then check the current state yourself, because things may
have moved since.

## Who and what

- I'm GitHub user **Mrmadman1**. I work on **RecFlare**, a community Rec Room server
  (Cloudflare Workers monorepo: pnpm, Turborepo, Hono, vitest).
- Main repo: <https://github.com/recflare/server> (maintainer: `djdevin`, also "devin").
- My fork: <https://github.com/Mrmadman1/recflare-server>
- Project rules live in the repo's `CLAUDE.md`. Follow them, especially the client contract notes.

## Setup on a new computer

```bash
git clone https://github.com/Mrmadman1/recflare-server.git recflare
cd recflare
git remote add upstream https://github.com/recflare/server.git
git fetch upstream
pnpm install
```

Pushing needs a GitHub sign-in on that computer. I'll type any token in myself. Never ask me to
paste one into chat. If it's not my computer, I should delete the token or saved login afterward.

## How I like to work

- New features go on their own branch, made from `upstream/main`.
- Ask me before committing, pushing, or touching anything live.
- Don't force-push `main` without asking.
- Keep explanations plain and short. Tell me exactly where to click or what to run.
- Say clearly what was tested and what wasn't.

## Deploys

Merging a PR did **not** deploy anything when I checked (the repo's only workflow was `Test`),
even though `CLAUDE.md` says merges deploy automatically. devin deploys. After a merge, check the
live endpoint, and ask devin if it's missing.

## Open items

### 1. Web messaging (newest)
- PR <https://github.com/recflare/server/pull/174>, branch `feature/web-messages`, open.
- Adds `/messages` on the website using the `chat` worker's existing endpoints.
- `chat` also gains CORS and refuses messages and thread renames from banned accounts. That
  affects in-game chat too.
- Chat tests (127) and www tests (109), types and lint passed. Layout checked with mock data.
  Sending has never been tried against a live chat service.
- Needs review and merge, then **both** `chat` and `www` deployed. Not live on 2026-11-29.

### 2. Studio avatar items render untextured (white) in game
- The cloud build produced flat grey textures in the material bundle, although the Unity
  material and PNGs were correct.
- A fix was merged in the separate cloud-building repo (private; needs my access) around
  Nov 1. It needed devin to redeploy the builder, running under a virtual display.
- **Unverified.** Test: make a new build of an avatar item, then check the textures in the new
  material bundle. Old saves keep their old bundles.

### 3. Saving Studio-made things as an invention in game fails
- Reported as "AI moderation" blocking it. I found no AI moderation in the server code.
- The invention routes I compared against were all implemented.
- Next step: reproduce, then get the failing request (game log, or `wrangler tail` on `api`
  from someone with Cloudflare access).

### 4. Studio publish / unlist of avatar items returns 400
- Cause unknown. Several different 400s exist in `apps/api/src/routes/avatar-studio.ts`.
- Next step: get the exact error text from the failing response.

### 5. Asset bundle to FBX converter (offline tool, only on my home PC)
- Exports binary FBX that imports into Blender 4.2.
- Studio's "vertices out of bounds" validation error was never explained.
- I asked for automatic LOD generation. Still to decide: input type, triangle ratios (suggested
  50% and 25%), and pure Python versus a Blender script.

### 6. Older Studio bug reports, not resolved
- Test Subroom returning 404 / dorm kick, "invalid audio", Package Manager popup on other
  people's machines.

## Done or dropped

- Website avatar bundle uploader (`/studio/avatar-upload`): merged (PR 149) and deployed.
  Needs Studio access plus the avatar access bit.
- Christmas countdown on the website: in upstream.
- November patch notes for Discord: written.
- Website audio-sample uploader: dropped.
- A room build failure ("argument object that has been destroyed") traced to a video clip I had
  deleted that a Studio Function still referenced.

## Only on my home PC

These won't exist on another computer: the Windows-to-Android converter and upload script, the
bundle-to-FBX tool, my Unity project, a local `backup-before-upstream-reset` branch, and one git
stash. My local `main` there has diverged from my fork's `main`, so don't assume they match.
