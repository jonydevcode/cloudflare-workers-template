# Cloudflare Workers template

A starting point for small web apps that run on the Cloudflare Workers free plan. You describe an idea to a coding agent, which follows [AGENTS.md](AGENTS.md) to build the app, deploy it and give you the live URL.

You need [Nix](https://nixos.org/download/) with flakes enabled and a Cloudflare account. Wrangler, Node and the other tools come from the Nix dev shell.

## Start a new app

1. Copy the template and give it a fresh git history. The directory name becomes the Worker name, so use lowercase words separated by hyphens.

   ```fish
   git clone https://github.com/jonydevcode/cloudflare-workers-template.git my-app
   cd my-app
   rm -rf .git
   git init
   git add .
   git commit -m "Start from Cloudflare Workers template"
   ```

2. Optionally update the tools, then enter the dev shell. If you use direnv, `direnv allow` replaces `nix develop`.

   ```fish
   nix flake update
   nix develop
   ```

3. Check that you are logged in to Cloudflare, and log in if you are not.

   ```fish
   wrangler whoami
   wrangler login
   ```

4. Start your coding agent in this directory and describe the app you want.

The agent will ask before adding a database or anything else that could go beyond a simple static site. Free limits are shared by all the apps on your account.

Once the app is built, the agent replaces this README with one for the app.

## Licence

The template is available under the [MIT licence](LICENSE).
