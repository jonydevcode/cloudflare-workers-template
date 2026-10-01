# Agent operating manual

This directory is a template for small web apps deployed to Cloudflare Workers on the free plan.

## Goal

When the user describes an app, build it and deploy it to Cloudflare Workers in one pass, then report the live URL. Do not stop to ask for confirmation unless something in "When to stop and ask" applies.

## Environment

- All tools come from the Nix dev shell (`flake.nix`): `wrangler`, `node`, `npm`, `tsc`, `git`, `curl`, `jq`.
- Before doing anything, check whether `wrangler` is on PATH (`command -v wrangler`). If it is not, run every command through `nix develop --command <cmd>`.
- Never install wrangler via npm or npx. The npm `workerd` binary does not run on NixOS. Do not add `wrangler` to `package.json`.
- If the directory is a git repo, `git add` new files before running any `nix` command, because flakes only see tracked files.
- Write any shell scripts in fish, not bash.
- `WRANGLER_SEND_METRICS=false` is set by the dev shell. Keep it that way.

## Stack choice (in order of preference)

In most cases the app needs nothing but static files. Do not add server-side logic or storage unless the request clearly requires it.

1. Plain static HTML, CSS and JavaScript in `public/` with no build step. Default to this.
2. Vite with vanilla TypeScript, building to `dist/`, only if the app genuinely benefits from a bundler or npm packages.
3. A Worker script at `src/index.ts` only if the app needs server-side logic (e.g. proxying an API that needs a secret, a small JSON endpoint, or reading and writing D1/KV once the user has approved persistence; see below). Keep it minimal. Wrangler bundles it; no separate build step is needed.

Do not use React, Next.js or other frameworks unless the user asks. Minimise npm dependencies.

## Free plan constraints (hard rules)

- Data persistence: only if the request clearly requires it (e.g. saving user data, shared state, uploads). Then stop and ask the user for permission to use **D1** (relational data, up to 2 MB per row) or **KV** (simple key-value data or small files, up to 25 MiB per value). Say which one you recommend and why, and explain that only the free tier will be used: KV allows 100k reads and 1k writes a day with 1 GB of storage; D1 allows 5M rows read and 100k rows written a day with 5 GB of storage; on the free plan, going over a limit makes requests fail instead of charging. Never pick a storage option without that approval.
- No R2, Durable Objects, Queues or Workers AI unless the user explicitly asks for them. R2 needs a payment method and bills usage above its free tier.
- Do not set `run_worker_first`. Static assets must be served without invoking the Worker so that they remain free and unlimited.
- Keep Worker code well within 10 ms CPU per request and 50 subrequests per invocation.
- Never commit secrets. Use `wrangler secret put <NAME>` for deployed secrets and `.dev.vars` for local values. Both `.dev.vars` and `.env` are git-ignored.

## wrangler.jsonc

Create it per app:

- `name`: the directory name, lowercased, kebab-case, max 54 characters.
- `compatibility_date`: today's date (`YYYY-MM-DD`).
- `assets.directory`: `./public` or `./dist` depending on the stack.
- `assets.not_found_handling`: `single-page-application` for SPAs, otherwise `404-page` (and provide a `404.html`).
- `main`: only when a Worker script exists.
- `observability.enabled`: `true`.

Example for a static site:

```jsonc
{
  "name": "my-app",
  "compatibility_date": "2026-01-01",
  "assets": {
    "directory": "./public",
    "not_found_handling": "404-page"
  },
  "observability": { "enabled": true }
}
```

With a Worker, add `"main": "src/index.ts"`. Requests that match a static asset are served directly; everything else reaches the Worker.

## Workflow

1. Read the user's request and restate the plan in two or three lines.
2. Scaffold and write the app. Make it responsive, accessible and good-looking by default: semantic HTML, a viewport meta tag, sensible contrast, keyboard support, light and dark themes.
3. If there is a build step, run it and fix any errors. If there is TypeScript, run `tsc --noEmit` and fix any errors.
4. Optionally smoke-test locally with `wrangler dev` (run it in the background, `curl` it, then stop it).
5. Check authentication with `wrangler whoami`. If not logged in and `CLOUDFLARE_API_TOKEN` is not set, stop and ask the user to run `wrangler login` in their own terminal, then continue.
6. Deploy with `wrangler deploy`.
7. Verify by fetching the deployed URL with `curl -sSf` and confirm a 200 response and the expected content. Also hit any Worker endpoints. A new `workers.dev` subdomain can take a minute to resolve; retry a few times before treating it as a failure.
8. Write a short `README.md` for the app: what it is, the live URL, and how to redeploy (`nix develop --command wrangler deploy`).
9. Report the live URL and a one-paragraph summary.

## When to stop and ask

- The request clearly needs data persistence: ask to use D1 or KV as described under "Free plan constraints".
- The request needs anything else outside the free plan constraints (R2, Durable Objects, Queues, Workers AI, paid features).
- The request needs a secret or API key the user has not provided.
- Authentication fails.
- A deploy would overwrite an existing Worker with the same name that this project did not create. If the name looks generic, check with `wrangler deployments list` first.
