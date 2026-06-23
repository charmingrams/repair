# Deploying to Netlify

This project is configured for Cloudflare Workers by default
(`@lovable.dev/vite-tanstack-config` in `vite.config.ts`).
To deploy on Netlify you have two options.

## Option A — Quick: static export only
The included `netlify.toml` builds the project and serves the static
client bundle from `dist/client` with SPA fallback. Server functions
and SSR will NOT run.

1. Push the repo to GitHub.
2. On https://app.netlify.com → "Add new site" → "Import from Git".
3. Pick the repo. Netlify auto-detects `netlify.toml`.
4. Deploy.

## Option B — Full SSR on Netlify
Replace the Lovable Cloudflare preset with the Netlify adapter:

```bash
bun remove @lovable.dev/vite-tanstack-config
bun add -D @tanstack/react-start @netlify/vite-plugin-tanstack-start
```

Then update `vite.config.ts`:

```ts
import { defineConfig } from "vite";
import { tanstackStart } from "@tanstack/react-start/plugin/vite";
import netlify from "@netlify/vite-plugin-tanstack-start";
import { imagetools } from "vite-imagetools";

export default defineConfig({
  plugins: [tanstackStart(), netlify(), imagetools()],
});
```

And delete `src/server.ts` (Cloudflare-specific entry).

Note: switching presets means the project will no longer build inside
Lovable's preview. Easiest path remains publishing via Lovable's
**Publish** button.
