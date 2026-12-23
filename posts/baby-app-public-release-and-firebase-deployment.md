---
title: "Baby App is now public — and how one Flutter + Firestore repo deploys two environments"
date: "2026-12-23"
excerpt: "Baby App is now open for anyone to use, with its own marketing site and a no-account local mode. Here is what shipped and how GitHub Actions deploys a private staging project, a public PWA, a static marketing site, and two Firestore rulesets from one codebase."
tags: ["Flutter", "Firebase", "CI/CD", "PWA", "Architecture"]
---

A few months ago I wrote about [why I chose Flutter for a baby tracking app](/nextjs-blog/posts/why-i-chose-flutter-for-a-baby-tracking-app/). At the time it was an invite-only family tool locked behind a private allowlist.

It is now open for public use, with its own [marketing page](https://a-baby-app.web.app) and live [web app](https://a-babyapp.web.app).

## What is live today

[Baby App](https://a-baby-app.web.app) is an installable Progressive Web App for tracking feeds, diapers, sleep, pumping, medicine, growth, and appointments. There is no app store download — open the URL on iPhone, iPad, Android, Mac, Windows, or Chromebook and install it straight to the Home Screen or Dock.

A few things I wanted ready before sharing it publicly:

- **No account required to start.** You can use the app entirely on your own device in local-only mode with zero cloud storage, and turn on optional Google sign-in and real-time multi-caregiver sync later whenever you want.
- **Built for half-asleep hands.** Two-tap quick logging, live nursing and pumping timers, medicine wait-hour countdowns, an oldest-first fridge bottle shelf with drink-by dates, and a tablet-friendly nursery mode readable from across the room.
- **Ready for pediatrician visits.** Custom-painted WHO 3rd–97th percentile growth charts, week-over-week insights, and one-tap CSV or PDF exports.
- **Offline after first launch, with zero ads or analytics.** No tracking SDKs on the app or the marketing page.

Opening an invite-only family app to strangers turned out to be mostly a deployment and isolation problem: how to run a private family environment and a self-serve public release from the same repository without them ever bleeding into each other. Here is how the pipeline works.

## One repo, two isolated Firebase projects

The repository deploys to two completely separate Firebase projects:

- **Private family / staging project** — invite-only, gated by an `allowedUsers/{email}` collection, deployed automatically on every push to `main`.
- **Public self-serve project (`a-baby-app`)** — open to any signed-in caregiver, deployed only on `v*` git tags or a manual `workflow_dispatch`.

Inside Dart, the target project is chosen at compile time via `--dart-define=APP_ENV=public` (`lib/core/app_env.dart`). It defaults to `private`, so local runs and `main` branch builds never accidentally point at the public database or drop the invite gate.

```dart
const String kAppEnv = String.fromEnvironment(
  'APP_ENV',
  defaultValue: 'private',
);

bool get isPublicAppBuild => kAppEnv.trim().toLowerCase() == 'public';
bool get kInviteOnly => !isPublicAppBuild;
```

Two workflow choices in `.github/workflows/ci.yml` and `.github/workflows/deploy-public.yml` came directly from lessons learned shipping on `main`:

1. **Checks and deploy live in one workflow.** Splitting CI and deploy into separate workflow files meant a deploy workflow would run in parallel with lint checks rather than waiting on them. Combining them into a single workflow with `needs: [app, functions, firestore-rules]` ensures nothing publishes unless every check passes.
2. **Queued concurrency on deploys.** Pull requests cancel superseded runs, while `main` and `deploy-public` queue runs in push order (`cancel-in-progress: false`). Two merges close together can never finish out of order and overwrite newer code or rules with an older build, and an in-flight deploy is never cut off mid-flight.

## Splitting the marketing site from the Flutter PWA

In the earlier Flutter post, the honest tradeoff for Flutter Web was clear: a ~1.1 MB gzipped `main.dart.js` plus CanvasKit is fine for a utility app you open several times a day, and completely wrong for a landing page that needs instant first paint, search indexing, and clean link previews.

Firebase Hosting supports multiple sites inside a single project, so `firebase.public.json` splits the public release cleanly into two targets deployed together:

```json
{
  "hosting": [
    {
      "site": "a-baby-app",
      "public": "build/marketing",
      "headers": [
        { "source": "**", "headers": [{ "key": "Cache-Control", "value": "no-cache" }] }
      ]
    },
    {
      "site": "a-babyapp",
      "public": "build/web",
      "rewrites": [{ "source": "**", "destination": "/index.html" }],
      "headers": [
        { "source": "**", "headers": [{ "key": "Cache-Control", "value": "no-cache" }] }
      ]
    }
  ],
  "firestore": {
    "rules": "firestore.public.rules",
    "indexes": "firestore.indexes.json"
  }
}
```

- **[`a-baby-app.web.app`](https://a-baby-app.web.app)** serves the static marketing site (`build/marketing/`): a single-file HTML/CSS landing page with zero external requests, plus `/privacy.html`, `/terms.html`, `robots.txt`, `sitemap.xml`, and screenshots.
- **[`a-babyapp.web.app`](https://a-babyapp.web.app)** serves the Flutter PWA (`build/web/`), with SPA rewrites to `/index.html` and `--dart-define=LEGAL_BASE_URL=https://a-baby-app.web.app` so in-app links point back to the marketing site's legal pages.

### Assembling one template for two worlds

The marketing page lives as a single source file (`web/website.html`). On the private project it stays marked `<meta name="robots" content="noindex">` so the private staging copy never competes in search results.

During a public release, `tool/build_marketing_site.dart` transforms that template into `build/marketing/`:

- Strips the `noindex` tag and injects `<link rel="canonical">` and `og:url` pointing at `https://a-baby-app.web.app/`.
- Rewrites app CTAs to `https://a-babyapp.web.app`, keeps legal links root-relative, and keeps `og:image` and `twitter:image` anchored on the marketing origin.
- Swaps the private invite-only footer copy for open self-serve wording.
- Asserts at the end that no private origin string remains anywhere in the rendered HTML — failing the build if a link was missed.
- Generates `robots.txt` and `sitemap.xml` stamped with the build date.

A dedicated test suite (`test/public_env_and_marketing_test.dart`) checks all of those invariants — including parsing the embedded `SoftwareApplication` JSON-LD block — on every PR.

### Screenshots generated at 3:40 PM every time

Every screenshot on the marketing page is rendered programmatically from the real Flutter app (`dart run tool/screenshots/run.dart`) over a deterministic demo household, with no Firebase connection at all.

Because the demo data is built relative to the clock, running it at 9 AM would show an empty afternoon. Rather than plumbing a fake clock through the entire app, `tool/screenshots/run.dart` calculates a POSIX `TZ` offset where the local time is currently **3:40 PM** and spawns `flutter test tool/screenshots/screenshots_test.dart` with `TZ` set in its environment. Every time the UI changes, one command regenerates light mode, dark mode, Insights, Growth, Timeline, Fridge, Nursery mode, and the 1200×630 social card with consistent afternoon data.

## How Firestore rules, indexes, and hosting deploy safely

Before either workflow touches Firebase, three jobs run in parallel:

| Job | What it checks |
|---|---|
| `app` | `dart format`, `flutter analyze`, `flutter test`, release web build (stamped with `APP_BUILD` commit SHA and UTC timestamp), offline service worker stamping, and marketing site assembly on public runs |
| `functions` | `npm ci`, TypeScript compile, and unit tests in `functions/` on Node 24 |
| `firestore-rules` | Boots the Firestore Emulator (Java 21 + Node 24) and runs the full `rules-tests/` suite against both private and public rules |

The `functions` job is worth calling out: background push notifications are built and merged, but the Cloud Function itself is **intentionally not deployed** because enabling Cloud Functions requires leaving Firebase's Spark free tier. Compiling and unit-testing `functions/` on every commit keeps that code from quietly rotting until the day it is turned on.

### Preventing drift between private and public rules

Private `firestore.rules` and public `firestore.public.rules` are both ~565 lines long, enforcing caregiver membership, owner-only roster changes, and per-field schema validation across every subcollection (`feedings`, `diapers`, `growth`, `meds`, `pumps`, `bottles`, `fridgeLog`, `appointments`, `checks`, `stays`, `sleeps`).

Maintaining two rules files by hand invites silent drift. To make drift impossible, `rules-tests/firestore-rules.public.test.js` strips only `mayStartHousehold()` from both files and asserts the rest is identical:

```js
it("stay identical to private firestore.rules outside mayStartHousehold()", () => {
  const normalize = (src) =>
    src
      .replace(/\r\n/g, "\n")
      .replace(
        /^[ \t]*(?:\/\/.*\n[ \t]*)*function mayStartHousehold\(\) \{[\s\S]*?\n[ \t]*\}/m,
        "    /* mayStartHousehold */",
      );

  assert.equal(normalize(publicRules), normalize(privateRules));
});
```

On the private project, `mayStartHousehold()` checks `exists(/databases/$(database)/documents/allowedUsers/$(myEmail()))`. On the public project, it checks `signedIn()`. Everything else — tenant isolation, invite acceptance, and field bounds — is guaranteed identical on every commit.

### Build-once artifacts, late auth, and deploy order

Once all three check jobs pass, the `deploy` job downloads the exact `build/web` (and `build/marketing`) artifacts compiled during verification instead of rebuilding. It installs the lockfile-pinned `firebase` CLI (`rules-tests/node_modules/.bin/firebase`) and downloads artifacts *before* calling `google-github-actions/auth`, so the service account credentials are never present while `npm ci` runs.

From there, Firebase resources deploy in a fixed sequence:

1. **Firestore indexes first** (`firestore:indexes`), marked `continue-on-error: true` with an explicit failure check at the end of the job. Missing indexes break queries while extra ones are harmless — and carrying a missing-IAM-role failure to the end ensures an index permission issue still turns CI red without blocking a critical app fix.
2. **Hosting second** (`hosting`), publishing both `a-baby-app` and `a-babyapp` from `firebase.public.json`.
3. **Firestore rules last** (`firestore:rules`), so stricter validation never goes live ahead of the client build that satisfies it.

I wrote more about why this `indexes → app → rules` order and same-origin `authDomain` matter when there is no server tier in [the Logbook architecture post](/nextjs-blog/posts/no-server-by-design-firestore-rules-as-the-backend/).

## Hardening a public release on the free tier

Opening a Firestore-backed app to self-serve traffic adds three problems that an invite-only family app does not have:

### 1. Local-only mode first, cloud sync optional

Anyone landing on `a-babyapp.web.app` can tap **Use on this device only (no account)** and start logging immediately. Records are stored in an IndexedDB-backed local store (`lib/core/local_mode.dart`), which removes signup friction *and* means casual visitors consume zero Firestore reads or writes.

If they later want backups or real-time sharing across caregivers, tapping **Settings → Turn on cloud sync** signs in with Google and migrates their local history into Firestore automatically — persisting a `pending_local_cloud_migration` flag across mobile OAuth redirects so an iPhone redirect never loses track of the migration.

### 2. Firebase App Check without breaking offline startup

Public builds inject a free **reCAPTCHA v3** site key via GitHub Actions repository variables (`PUBLIC_APP_CHECK_RECAPTCHA_SITE_KEY`) rather than secrets (site keys ship in the browser bundle anyway).

In `lib/core/app_check.dart`, activation is wrapped in a `try/catch` and never throws. On an offline cold start, or in a browser with strict privacy extensions blocking reCAPTCHA, App Check degrades quietly instead of hanging boot behind the loading screen.

### 3. A stamped offline shell that ignores marketing assets

Firebase Hosting sets `Cache-Control: no-cache` on every file so browsers revalidate ETags immediately instead of holding onto unhashed Flutter filenames like `main.dart.js` for Hosting's default one-hour `max-age`.

For offline launches, `web/app_sw.js` is stamped after every release build by `tool/stamp_service_worker.dart`, which hashes the shell's file paths and contents with 64-bit FNV-1a and writes the manifest into the worker. Two exclusions make that practical:

- **`canvaskit/` is excluded** from the stamped shell because the app caches the CDN-served CanvasKit files separately on first load rather than precaching 37 MB of browser variants.
- **`screenshots/` is excluded** because the app never renders marketing screenshots — regenerating them should never look like a new app version or prompt every caregiver's phone to reload.

When a real build ships, the updated worker downloads in the background and shows a calm *"A new version of the app is ready · Reload"* banner instead of interrupting someone mid-entry.

## Try it out

- **Marketing page & install guide:** [a-baby-app.web.app](https://a-baby-app.web.app)
- **Open the web app (PWA):** [a-babyapp.web.app](https://a-babyapp.web.app)
- **Source code:** [github.com/greentea524/baby-app](https://github.com/greentea524/baby-app)

Local-only mode is free with no ads or tracking, and optional cloud sync is free right now as well. Background push notifications while the app is closed remain off for now (the in-app next-feed countdown works out of the box). If you try it with your own family or spot anything rough around the edges, let me know.
