# PWA Setup for a Next.js Receipt-Scanning Expense App

*Research date: 2026-02-14*

---

## 1. General PWA Setup with Next.js

### What You Need

A PWA requires three things:

- **Web App Manifest** (`manifest.json`) -- app name, icons, theme color, `display: "standalone"`, start URL.
- **Service Worker** -- intercepts network requests, enables offline caching, handles push notifications.
- **HTTPS** -- required for service workers and `getUserMedia`. Localhost is exempt during development.

### Next.js PWA Plugins

| Plugin | Status | Notes |
|--------|--------|-------|
| [`next-pwa`](https://github.com/shadowwalker/next-pwa) (shadowwalker) | **Unmaintained** since late 2022. Do not use for new projects. | Was the original go-to. Uses Workbox under the hood. |
| [`@ducanh2912/next-pwa`](https://github.com/DuCanhGH/next-pwa) | **Active fork**, well-maintained. | Supports Next.js App Router, Workbox 7+, and `next.config.mjs`. Recommended drop-in replacement. |
| [`serwist`](https://github.com/serwist/serwist) | **Active**, modern alternative. | Successor/spiritual fork of `@ducanh2912/next-pwa` by the same author. Built around Workbox but with a cleaner API. Has a dedicated `@serwist/next` integration. |
| Manual setup (Workbox + custom SW) | Always an option. | More control, more boilerplate. Good if you need fine-grained caching logic. |

**Recommendation:** Use **`@serwist/next`** (Serwist). It is the most actively developed option, has first-class Next.js App Router support, and the author (DuCanhGH) consolidated efforts here. Alternatively, `@ducanh2912/next-pwa` still works if you want the simpler config.

### Effort Estimate

- **Basic PWA** (manifest + SW + installable): ~1-2 hours with `@serwist/next`.
- **With offline caching strategy**: add ~2-4 hours to configure routes and cache policies.
- **With camera + IndexedDB**: adds complexity but is orthogonal to the PWA shell setup.

### Minimal Setup (`@serwist/next`)

```bash
npm install @serwist/next serwist
```

```js
// next.config.mjs
import withSerwist from "@serwist/next";

export default withSerwist({
  swSrc: "app/sw.ts",
  swDest: "public/sw.js",
})({
  // your normal next config
});
```

```ts
// app/sw.ts
import { defaultCache } from "@serwist/next/worker";
import { Serwist } from "serwist";

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  runtimeCaching: defaultCache,
  skipWaiting: true,
  clientsClaim: true,
});

serwist.addEventListeners();
```

Add a `manifest.json` in `/public` and a `<link rel="manifest">` in your layout. Done.

---

## 2. Camera Access in PWAs

### How It Works

PWAs access the camera via the **MediaDevices API**:

```js
const stream = await navigator.mediaDevices.getUserMedia({
  video: { facingMode: "environment" } // rear camera
});
```

Alternatively, for a simpler "take a photo" flow, use an `<input>` element:

```html
<input type="file" accept="image/*" capture="environment" />
```

### Browser Support

| Platform | `getUserMedia` | `<input capture>` | Notes |
|----------|---------------|-------------------|-------|
| **Android Chrome** | Full support | Full support | Works great in standalone PWA mode. |
| **iOS Safari 16.4+** | Supported | Supported | Works in standalone (home screen) PWAs since iOS 16.4 (March 2023). Prior versions blocked `getUserMedia` in standalone mode. |
| **iOS Safari (in-browser)** | Supported | Supported | Works fine when running as a normal tab. |
| **Desktop browsers** | Supported | Supported | Useful for testing. |

### Gotchas for Receipt Photo Capture

1. **iOS standalone mode quirk**: Before iOS 16.4, `getUserMedia` was blocked in home-screen PWAs. Since iOS 16.4+, this works. Users on older iOS versions would need to use the `<input capture>` fallback or stay in-browser.

2. **Use `<input type="file" capture="environment">` as the primary UX.** This is more reliable across all platforms, opens the native camera app, and returns a photo. It requires zero permissions prompts. For a receipt scanner, this is usually the better UX anyway -- users take one photo at a time, not a live video stream.

3. **`getUserMedia` for live preview**: If you want a live camera viewfinder (e.g., for framing guidance or real-time OCR), use `getUserMedia`. But this requires an explicit permission prompt and is more complex.

4. **HTTPS required**: `getUserMedia` only works on HTTPS (or localhost). Not an issue for production but remember for testing.

5. **Image quality**: Mobile cameras produce large files (3-10 MB). Compress/resize client-side before upload. Use `<canvas>` to resize or a library like `browser-image-compression`.

6. **HEIC on iOS**: iPhones may capture in HEIC format. The `<input>` element typically converts to JPEG, but if using `getUserMedia` with `MediaRecorder` or `ImageCapture`, be aware of format issues.

**Recommendation for SmartSplit**: Use `<input type="file" accept="image/*" capture="environment">` as the default. It is the simplest, most reliable, and best UX for "snap a receipt." Only add `getUserMedia` if you need a live viewfinder.

---

## 3. Offline Support

### Service Worker Caching Strategies

| Strategy | Use Case | For SmartSplit |
|----------|----------|---------------|
| **Precache** (Cache on install) | App shell, static assets, icons | Yes -- cache the app shell so it loads offline. |
| **Stale-While-Revalidate** | Pages that change occasionally | Good for the main UI pages. |
| **Network-First** | API calls, dynamic data | Use for expense data fetches -- show fresh data when online, cached when offline. |
| **Cache-First** | Fonts, images, rarely-changing assets | Good for uploaded receipt images. |
| **Network-Only** | Auth endpoints, sensitive operations | Use for login/payment flows. |

### IndexedDB for Local Data

For an expense app, IndexedDB is essential for offline:

- **Store pending receipts**: Save captured photos + metadata locally when offline.
- **Queue API calls**: Store expense submissions in IndexedDB, sync when back online (background sync).
- **Cache expense history**: Keep recent expenses locally for instant loading.

Libraries:
- [`idb`](https://github.com/jakearchibald/idb) -- thin promise wrapper around IndexedDB. Recommended.
- [`Dexie.js`](https://dexie.org/) -- richer API, good for complex queries. Has a sync addon.

### Background Sync

The **Background Sync API** lets you defer actions until the user has connectivity:

```js
// In your service worker
self.addEventListener("sync", (event) => {
  if (event.tag === "sync-expenses") {
    event.waitUntil(syncPendingExpenses());
  }
});
```

- Supported on **Android Chrome** (good support).
- **Not supported on iOS Safari** as of early 2026. On iOS, you need a fallback: retry on app focus or poll connectivity with `navigator.onLine`.

### What's Practical for SmartSplit

1. **Precache the app shell** so the app opens instantly, even offline.
2. **Store pending receipts in IndexedDB** -- photo blob + metadata (amount, description, split info).
3. **Sync queue**: When online, flush pending items to the server. On Android use Background Sync; on iOS, sync on app resume.
4. **Cache recent expenses** for offline viewing.
5. **Don't over-engineer**: Users will mostly use this app while online. Offline is a nice-to-have for subway/travel scenarios, not the primary mode.

---

## 4. PWA Install Experience

### Android (Chrome)

- **Install prompt**: Chrome shows an "Add to Home Screen" mini-infobar automatically when PWA criteria are met (manifest + service worker + HTTPS). You can also trigger it programmatically via `beforeinstallprompt`.
- **Result**: App icon on home screen, opens in standalone mode (no browser chrome), appears in app switcher, shows in Settings > Apps.
- **Richer Install UI (2024+)**: Chrome supports `screenshots` and `description` fields in the manifest, showing a richer install dialog similar to a Play Store listing.
- **Works well.** Android PWA install is mature and reliable.

### iOS (Safari)

- **No install prompt**: iOS **does not** fire `beforeinstallprompt`. Users must manually tap Share > "Add to Home Screen." This is a significant discovery problem.
- **iOS 16.4+ improvements** (March 2023): Push notifications, badge API, and `getUserMedia` now work in standalone PWAs. Major step forward.
- **iOS 17.4 EU changes** (March 2024): Initially threatened to remove PWA support in the EU, then reversed course after backlash.
- **iOS 18+ (2024-2025)**: Incremental improvements to Web Push reliability and service worker lifecycle. No `beforeinstallprompt` added.
- **Mitigation**: Show an in-app banner with instructions: "Tap the Share button, then 'Add to Home Screen'." Use the `display-mode: standalone` media query to detect if already installed and hide the banner.

### Install Detection

```js
// Detect if running as installed PWA
const isStandalone = window.matchMedia("(display-mode: standalone)").matches
  || window.navigator.standalone === true; // iOS Safari
```

### Practical Advice

- **Always support browser mode too.** Don't gate features behind installation. Many users will never install.
- **Show a dismissable install prompt** after the user has engaged with the app (e.g., after first expense entry).
- **Provide platform-specific instructions** for iOS users.

---

## 5. Key Trade-offs vs Native

### What You Lose Going PWA

| Capability | PWA | Native | Impact on SmartSplit |
|-----------|-----|--------|---------------------|
| **App Store presence** | No (unless using PWABuilder/Bubblewrap for a wrapper) | Yes | Lower discoverability. Mitigated if users come via link sharing. |
| **Push notifications (iOS)** | Supported since iOS 16.4, but requires user to install PWA first | Full support | Workable but requires installation step on iOS. |
| **Background processing** | Limited. No Background Sync on iOS. No background fetch. | Full background execution | Affects offline sync on iOS. Workaround: sync on app focus. |
| **Camera (advanced)** | Basic capture works great. No access to camera settings, RAW, etc. | Full camera API | Fine for receipt photos. `<input capture>` is sufficient. |
| **OCR / ML on-device** | Can use TensorFlow.js or ONNX Runtime Web, but slower than native | CoreML / ML Kit, faster | Matters if doing client-side OCR. Server-side OCR avoids this. |
| **File system access** | Limited to downloads and `<input>` file picker | Full access | Not an issue for receipt capture. |
| **Haptics / sensors** | Limited Vibration API | Full access | Irrelevant for expense app. |
| **Install friction** | Seamless on Android, manual on iOS | App Store flow (also friction) | Roughly comparable, different kind of friction. |
| **Updates** | Instant via service worker update | App Store review cycle | PWA advantage -- ship fixes immediately. |
| **Development cost** | Single codebase (React/Next.js) | 2-3 codebases (iOS + Android + web) or React Native | Major PWA advantage for small teams. |

### Bottom Line for SmartSplit

A **PWA is a strong fit** for a receipt-scanning expense-splitting app:

- **Camera access works** on all modern platforms for simple photo capture.
- **Offline support is achievable** with reasonable effort (IndexedDB + sync queue).
- **Single codebase** (Next.js) dramatically reduces development time vs native.
- **Instant updates** are valuable for a fast-iterating product.
- **Main pain point**: iOS install UX requires manual steps, and Background Sync is unavailable on iOS. These are manageable trade-offs.

If the app later needs advanced native features (e.g., real-time on-device OCR with ML Kit, NFC for receipts, deep OS integrations), consider wrapping the PWA with **Capacitor** or building a thin native shell. But start with a PWA.

---

## References

- [MDN: Progressive Web Apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
- [MDN: MediaDevices.getUserMedia()](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
- [MDN: Background Sync API](https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API)
- [Serwist (Next.js PWA library)](https://github.com/serwist/serwist)
- [@ducanh2912/next-pwa](https://github.com/DuCanhGH/next-pwa)
- [web.dev: Learn PWA](https://web.dev/learn/pwa/)
- [WebKit: Web Push on iOS 16.4](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- [idb (IndexedDB wrapper)](https://github.com/jakearchibald/idb)
- [Workbox](https://developer.chrome.com/docs/workbox/)
- [Can I Use: getUserMedia](https://caniuse.com/stream)
- [Can I Use: Background Sync](https://caniuse.com/background-sync)
