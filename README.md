# vite-plugin-funnel

Expose your Vite dev server to the internet with [Tailscale Funnel](https://tailscale.com/kb/1223/funnel).

Requires the `tailscale` CLI, a logged-in node, and Funnel enabled in your tailnet policy.

```ts
import funnel from 'vite-plugin-funnel'
export default { plugins: [funnel()] }
```

Options: `bin`, `httpsPort` (443 | 8443 | 10000), `cleanup`, `onReady(url)`.
The plugin adds your node's DNS name to `server.allowedHosts` and turns the funnel off on exit.
