# 02 — PWA installability on iPhone and Android, and when to use a native wrapper

Primary source: MDN's Progressive Web Apps guides, read from the MDN source repository ([mdn/content](https://github.com/mdn/content/tree/main/files/en-us/web/progressive_web_apps)) in December 2026. Pages used: [Making PWAs installable](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable), [Web app manifest](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest), [Offline and background operation](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation), [Caching](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Caching), [Best practices](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Best_practices).

## 1. Installability checklist (what the browser checks)

From MDN, *Making PWAs installable*:

1. **A web app manifest**, linked from **every page**: `<link rel="manifest" href="/manifest.webmanifest">`. Serve it as `application/manifest+json`; `.json` with `application/json` also works.
2. **Required manifest members (Chromium: Chrome, Edge, Samsung Internet):**
   - `name` or `short_name`
   - `icons`, including a **192px and a 512px** icon
   - `start_url`
   - `display` and/or `display_override`
   - `prefer_related_applications` absent or `false`
   - `id` is recommended ("Always include an `id`"). iOS 16.4+ also uses `id` to identify the installed app ([WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). **Never change `id` after launch**: a new `id` counts as a different app, with new permissions and a new push subscription.
3. **HTTPS** (or `localhost` / `127.0.0.1` in development). Netlify serves every site over HTTPS, so this is met.
4. **Service worker:** MDN notes that a service worker is *not* strictly required for installability, but it is what provides offline support. We ship one anyway (see §5).

### Recommended manifest for this project

```json
{
  "id": "/",
  "name": "The FANM Collective",
  "short_name": "FANM",
  "description": "Funding, learning and community for Black women entrepreneurs in South Florida.",
  "start_url": "/?source=pwa",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#5b2a86",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icons/maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ],
  "screenshots": [
    { "src": "/screenshots/home-mobile.png", "sizes": "1080x1920", "type": "image/png", "form_factor": "narrow" }
  ]
}
```

Colors and name are placeholders for the design agent. `description` and `screenshots` show in the install prompt **on Android only** (MDN).

Also add to the HTML `<head>` for iOS: `<link rel="apple-touch-icon" href="/icons/apple-touch-icon-180.png">` and `<meta name="theme-color" content="#5b2a86">`. iOS uses the apple-touch-icon for the Home Screen icon. This is long-standing Safari behavior, not taken from the MDN pages above.

## 2. Android

- **Real install (WebAPK):** only **Chrome on devices with Google Mobile Services** and **Samsung Internet on Samsung devices** install PWAs as WebAPKs. These get a real launcher entry, an app-switcher entry and a system settings entry (MDN).
- Firefox, Edge, Opera, and Chrome without GMS add a **browser-badged shortcut** instead.
- **Custom install button:** listen for `beforeinstallprompt`, stash the event, and call `event.prompt()` from your own "Install app" button. MDN now also documents the declarative `<install>` element and `navigator.install()`. Use those where supported and treat `beforeinstallprompt` as the fallback, with feature detection for all three.
- Android supports Web Push, Background Sync and Periodic Background Sync in Chromium (MDN background-operation guide). Do not rely on Periodic Sync timing: the browser decides how often it fires.

## 3. iPhone / iPad (iOS / iPadOS)

- **How users install:** there is **no automatic install prompt and no `beforeinstallprompt`** on iOS. Users tap **Share → Add to Home Screen**. From **iOS 16.4**, this works in Safari, Chrome, Edge, Firefox and Orion; on 16.3 and earlier, only in Safari (MDN). The app must therefore show its own short **"How to install on iPhone"** hint: detect iOS, check that it is not already standalone with `matchMedia('(display-mode: standalone)')`, and show the hint once, so it can be dismissed.
- **Push notifications:** from iOS/iPadOS 16.4, **only Home Screen web apps** can use Web Push, and permission can be requested **only in response to a user gesture**, such as tapping a "Turn on deadline reminders" button. Safari in a normal tab cannot ask for permission. ([WebKit – Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/))
- **Badging API:** available only to Home Screen web apps on iOS 16.4+ ([WebKit – Badging for Home Screen Web Apps](https://webkit.org/blog/14112/badging-for-home-screen-web-apps/)).
- **Use `display: "standalone"`.** Apple's WWDC23 guidance is to use standalone mode to get Web Push and badging ([WWDC23 session 10120](https://developer.apple.com/videos/play/wwdc2023/10120/)).
- **Not available on iOS:** Background Sync, Periodic Background Sync and Background Fetch. Design so that every core flow works with "sync when the app is opened".
- **Storage caution:** Safari may evict script-written storage (IndexedDB, Cache API) for sites the user has not visited recently; Home Screen apps are treated differently. This is from WebKit's storage policy, so check current WebKit docs before relying on it. Keep the server (Netlify Blobs or a database) as the source of truth, and treat on-device storage as a cache.

## 4. When you would need a native wrapper (Capacitor) instead

[Capacitor](https://capacitorjs.com/docs) is the Ionic team's open-source runtime. It wraps the same web code in an iOS and Android app shell and exposes native SDKs through plugins (Swift on iOS, Kotlin/Java on Android). It also has a Cordova compatibility layer. ([Capacitor PWA guide](https://capacitorjs.com/docs/v8/web/progressive-web-apps))

Stay with a plain PWA unless one of these becomes a hard requirement:

| Need | PWA? | Why a wrapper helps |
|---|---|---|
| Listing in the **Apple App Store** / Google Play for discovery or credibility | Play: yes, via a Trusted Web Activity / PWABuilder. App Store: needs a wrapper. | MDN points to [PWABuilder](https://docs.pwabuilder.com/) for store packaging; iOS needs a native shell. |
| Push on iOS **without** asking users to add the app to the Home Screen first | No | Native push (APNs) works right after install from the store. |
| Background location, Bluetooth, NFC, HealthKit, contacts, reliable background tasks on iOS | Limited or no | Native plugins. |
| In-app purchases of digital goods | No | Store billing APIs, which store rules require. |
| Deep OS integration: widgets, Siri/Shortcuts, share-sheet target on iOS | Partial | Native code. |

**Recommendation for v1:** ship the installable PWA on Netlify. Keep the code wrapper-friendly so Capacitor can be added later without a rewrite: no reliance on `beforeinstallprompt` for core flows, relative API URLs behind one `apiBase` constant, and no server-rendered-only pages. Revisit if members report missing push on iPhone, or if the board wants an App Store listing.

## 5. Service worker plan

Lifecycle: `navigator.serviceWorker.register('/sw.js')` → `install` (pre-cache the app shell) → `activate` (delete old caches) → `fetch` (serve requests). Strategies, per MDN's Caching guide:

| Request type | Strategy |
|---|---|
| App shell (HTML, JS, CSS, icons), versioned at build | **Cache first**, pre-cached on `install` |
| Content JSON (funding feed, events) | **Stale-while-revalidate** ("cache first with cache refresh") |
| `/api/*` that writes, auth, the agent console | **Network only**: never cache authenticated or agent responses |
| Navigation when offline | Network first, then a custom **offline page** (MDN best practice) |

Rules:
- Version the cache name (`fanm-shell-v{buildId}`) and delete old caches in `activate`.
- Never cache responses that carry `Set-Cookie`, or anything under `/api/agents`, `/api/proposals` or `/api/auth`.
- Serve `sw.js` with `Cache-Control: no-cache` (Netlify `_headers`), so updates are picked up.
- When a new worker is waiting, show a "New version available – Refresh" message instead of forcing `skipWaiting()` in the middle of a session.
- Background Sync (Chromium only) can queue form posts. Always also retry on app open, for iOS.

## 6. Hand-off checklist

- [ ] `manifest.webmanifest` with all required members, plus `id`, maskable icon and screenshots
- [ ] Every HTML page links the manifest
- [ ] apple-touch-icon and theme-color meta tags
- [ ] `sw.js` with the strategies above, served `no-cache`
- [ ] Offline page
- [ ] Install UX: Android button (feature-detected) and iOS "Add to Home Screen" hint
- [ ] Push opt-in only behind a user tap, and only offered on iOS when running standalone
- [ ] Lighthouse/Chrome DevTools "Application → Manifest" shows no installability errors (doc 05)
