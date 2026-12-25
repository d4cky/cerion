# Cerion

AI rendering for architects. Bring a sketch, a massing model, a render or just a brief. Revise it in plain words. Every version is kept.

![Cerion](docs/screenshot.png)

## Why

Generating one nice image is easy. The slow part of an architect's week is the revision loop: the client wants warmer light, a different facade, the same building. Most image models redraw the whole thing and the walls move. Cerion keeps the geometry and changes only what you asked for.

## What it does

| | |
|---|---|
| **Four workflows** | Refine a render, render a sketch, render a massing model, or start from a brief. Each one routes to different models and is scored differently. |
| **Geometry stays put** | Line and depth conditioning hold the drawing in place. |
| **Edit one area** | Paint a mask, change that window, leave every other pixel alone. |
| **Compare models** | One instruction goes to several models. A vision model scores the results. |
| **Version tree** | Branch from any version, compare two with a slider, upscale the keeper to 4K. |
| **Work together** | Roles, pinned comments, live cursors, share links. |
| **From CAD** | A token-authenticated endpoint and a SketchUp plugin send the viewport straight in. |

## How it works

![Architecture](docs/architecture.png)

Three rules the code never breaks:

1. **Keys and providers stay on the server.** The browser only knows neutral model names. A test fails if any browser code imports the provider layer.
2. **Every render is checked before it costs money.** Auth, verified email, rate limit, known model, approval, resolution cap, then an atomic spend reservation in Postgres.
3. **The database is the security boundary.** Row level security on every table, and ownership checked again in every route that writes.

The browser runs the loop, so every server call is short. The gateway hands back a sealed job token (AES-256-GCM, tied to the user), the browser polls with it, and the finished image is copied to our own storage before it is shown.

## Stack

Next.js 15, React 19, TypeScript, Tailwind, TanStack Query, Three.js. Supabase (Postgres, Auth, Realtime). Cloudflare R2. Gemini for scoring and prompt work. Image models through a swappable gateway. Vitest and Playwright, 900+ unit tests.

## How it was built

One person, several AI agents, one rule: nothing merges until CI is green.

1. I pick the problem and write the spec, including what counts as done.
2. One task, one branch, one pull request.
3. AI tools speed up the rest.
4. CI runs types, lint, unit tests and a build on every pull request.
5. I review, merge, and a smoke test checks the live site.

## Run it

```bash
npm install
cp .env.example .env   # Supabase, R2, Gemini and image provider keys
npm run dev
```

Run the files in `supabase/migrations` in order first.

```bash
npm test
npm run typecheck
npm run build
```

## Status

Not running as a service right now. This repo is a public copy of a private one: internal documents are left out, the commit history is kept.
