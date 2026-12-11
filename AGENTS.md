# BTG Long Form Landing

An Angular frontend and Nest.js backend. See `README.md`.

The user calls this repo **blfl** for short. Other repos in the same parent folder have aliases too: see `../AGENTS.md` if it exists.

## Deploy

The site is the Cloudflare Pages project `btg-spanish-long-form-landing`, serving btgspanish.com. Nothing deploys on merge: deploy by hand, and only when the user asks.

1. Check out `main` and pull it. Wrangler takes the git branch as the environment: `main` publishes to Production, any other branch to a preview URL.
2. From `angularFrontend/`, run:

   ```sh
   npx wrangler whoami   # if logged out, ask the user to run `! npx wrangler login`
   npx ng build --configuration=production
   cp dist/frontend/browser/index.csr.html dist/frontend/browser/index.html
   npx wrangler pages deploy dist/frontend/browser --project-name=btg-spanish-long-form-landing
   ```

   The `cp` serves the client-rendered shell in place of the prerendered `index.html`; keep it.
3. Done when `npx wrangler pages deployment list --project-name=btg-spanish-long-form-landing` shows a new Production row for the current `main` commit, and btgspanish.com serves the new `main-*.js`. Give the user the deployment id and the previous Production id, which they can roll back to from the Cloudflare dashboard.
