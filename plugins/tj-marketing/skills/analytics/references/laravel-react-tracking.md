# Tracking in Laravel and React apps

Two things go wrong in apps: page views are missed or doubled, and important events are sent from the browser when the server is the one that knows.

## Page views on route change

A client-side route change doesn't reload the page. Pick **one** way to count it:

- **GA4 enhanced measurement**, with "Page changes based on browser history events" on. Simplest. The page title can be stale when it fires, so check it.
- **Manual.** Turn that setting off, set `send_page_view: false`, and send `page_view` yourself.

Both on means doubled page views. Check this first.

| Stack | Where to hook |
|---|---|
| Blade, full page loads | Nothing. The normal tag works |
| Livewire with `wire:navigate` | The `livewire:navigated` event. It also runs on the first page load, so don't count that one twice |
| Inertia | `router.on('navigate', ...)`. Check in DebugView whether the installed version also fires on first load |
| React Router | An effect that watches `useLocation()` |
| Next.js App Router | An effect that watches `usePathname()` and `useSearchParams()`, in a client component inside `Suspense` |
| WordPress with Interactivity API navigation | Verify on the site |

```jsx
function usePageViews() {
  const { pathname, search } = useLocation();
  const last = useRef(null);

  useEffect(() => {
    const path = pathname + search;
    if (last.current === path) return; // StrictMode runs effects twice in development
    last.current = path;
    window.gtag?.('event', 'page_view', {
      page_location: window.location.href,
      page_title: document.title,
    });
  }, [pathname, search]);
}
```

Strip tokens, emails and IDs from `page_location` before sending. Password-reset and invite links are the usual leak.

## Events: browser or server

| Event | Send from |
|---|---|
| Clicks, views, UI steps | Browser |
| Signup, subscription, payment, refund, cancellation | Server |

Server rules for Laravel:
- Fire from the place the fact becomes true: the payment webhook, not the success page.
- Queue it. Tracking must never slow or break a request.
- Dispatch after the database commit, or a rollback reports a sale that didn't happen.
- Webhooks get delivered more than once. Store the provider's event ID and skip repeats.
- Keep secrets in config, read through `config()`. `env()` outside config files returns null once config is cached.
- Pass the GA4 client ID from the browser if the event needs a traffic source.

## React event hygiene

- Send events from handlers, not effects. An effect re-runs when dependencies change and the count drifts.
- Track form success after the response, not on submit.
- Wrap it once: one `track(name, props)` function that checks consent and no-ops without a provider. Nobody calls `gtag` directly.
- Keep event names in one typed file. A typo creates a new event and nobody notices.

## Identity

Use an internal ID, never an email. Set `user_id` after login and clear it at logout, or shared computers merge two people.
