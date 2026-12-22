# vite-plugin-funnel

Expose your Vite dev server to the internet with [Tailscale Funnel](https://tailscale.com/kb/1223/funnel). Useful for development of Oauth applications and webhooks, if you're already using Tailscale.

**Alpha:** This plugin is early alpha software. Expect breaking changes and rough edges; use with care.

Funnel exposes your dev server to the public internet. Only share content you're comfortable making publicly accessible.

Requires Vite 5 or later, the `tailscale` CLI (version 1.52+), a logged-in Tailscale node, and [Funnel enabled in your tailnet policy](https://tailscale.com/docs/features/tailscale-funnel).

Install the plugin:

```sh
npm install -D vite-plugin-funnel
```

Add a tunnel-specific script to `package.json`:

```json
{ 
  "scripts": {
    "dev:funnel": "vite --mode funnel"
  }
}
```

Adjust your vite config to react to the 'mode' parameter:

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import funnel from 'vite-plugin-funnel'

export default defineConfig(({mode}) => ({
  plugins: [
    mode === 'funnel' && funnel()
  ],
}))
```

Options:

* `bin`: path to the tailscale cli
* `onReady(url)`: a callback function called when the external url is known.

The plugin automagically adds your node's DNS name to `server.allowedHosts` and turns the funnel off on exit.

Run `npm run dev:funnel` to start Vite and print the public URL.

The static documentation site lives in `docs/`. To deploy it with the included
workflow, set the repository's Pages source to **GitHub Actions** in Settings
→ Pages. The workflow deploys changes to `docs/` on the `main` branch.

## TODOs

* [ ] handle initial login loop from stdout.
