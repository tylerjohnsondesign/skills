---
name: agentation
description: "Adds the Agentation visual feedback toolbar to a React 18+ app so you can click an element, comment and send it to Claude. Use when asked to set up Agentation in Next.js, Vite or Laravel with Inertia React. Not for classic WordPress themes or Blade-only pages."
argument-hint: "[copy-paste | live]"
metadata:
  maintainer: Tyler Johnson
  version: "1.0.0"
  based-on: "agentation by Benji Taylor (PolyForm Shield 1.0.0), modified by Tyler Johnson"
---

# Agentation setup

Add the toolbar. Connect it to Claude if asked. A visible toolbar does not prove that feedback arrives, so test that before you call it done.

## 1. Can this project use it?

| Project | Answer |
|---|---|
| Next.js, Vite React, Laravel with Inertia React | Yes |
| React older than 18 | No. Say so, and do not upgrade React for this |
| Laravel with Blade, Livewire or Inertia Vue | No. There is no React root to mount in |
| Classic or block WordPress theme | No |
| WordPress with its own React app, such as a custom admin screen | Only if that app bundles React 18+ or WordPress supplies it. Check first, and keep it out of the production build |

If the answer is no, stop. Say why in one line, and suggest browser screenshots with notes instead. Do not add React to a site just for this.

## 2. Look before installing

- Read the project's instructions. Find its package manager from the lockfile.
- Search for `agentation` and an existing `<Agentation`. If it is already mounted, check its `endpoint` and fix that. Never add a second one.

## 3. Pick the mode

| Mode | Setup | Result |
|---|---|---|
| **Copy and paste** | No `endpoint` | Notes stay in the browser and you paste them |
| **Live** | `endpoint` plus the MCP server | Claude reads the notes directly |

If the request does not say, ask once. Do not turn on a server connection silently.

The live default is `http://localhost:4747`. Keep any custom port or proxy already in use. If the project runs in a container, a codespace or over SSH, the browser and Claude may be on different machines. Confirm that both can reach the same URL.

## 4. Install and mount

Install `agentation` with the project's package manager, as a dev dependency where the build allows it.

**Next.js App Router** – in the root layout, after `{children}`. It brings its own client boundary, so leave the layout as a server component.

```tsx
import { Agentation } from "agentation";

{process.env.NODE_ENV === "development" && (
  <Agentation endpoint="http://localhost:4747" />
)}
```

**Next.js Pages Router** – the same block in `pages/_app`, after `<Component />`.

**Vite** – in the root component, with Vite's own flag:

```tsx
{import.meta.env.DEV && <Agentation endpoint="http://localhost:4747" />}
```

**Laravel with Inertia React** – in `resources/js/app.tsx`, beside the app:

```tsx
root.render(
  <>
    <App {...props} />
    {import.meta.env.DEV && <Agentation endpoint="http://localhost:4747" />}
  </>
);
```

If the app uses server rendering, leave `ssr.tsx` alone and confirm there is no hydration warning. If there is one, mount it after the first client render.

Drop the `endpoint` prop in copy-and-paste mode. Keep any props and callbacks already there.

## 5. Connect Claude (live mode only)

```bash
claude mcp add agentation -- npx -y agentation-mcp server
```

- The `server` part is required.
- Use the same port here and in `endpoint`.
- If a working server already owns the port, use it. Do not start another.
- Restart the session if the tools do not appear.

## 6. Prove it

1. Run `npx agentation-mcp doctor`. For a custom URL, add `--http-url <url>` if the installed version supports it.
2. Open the app and leave one test note with a unique phrase.
3. Read it back with `agentation_get_all_pending`. Match the phrase and the page. A healthy server or a count above zero is not proof.
4. Leave everyone else's notes alone.
5. Run a production build and confirm the toolbar is not in it.

No notes arriving? Check the `endpoint`, then the browser's network tab for CORS or connection errors, then whether both sides use the same server.

If you cannot open a browser or reach the tools, say which step is not verified and hand it over. Do not claim live mode works.
