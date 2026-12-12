# ASCENT

A small precision game. Drag the dot. Pass every gate. Touch nothing.

**Play:** https://yassin-alrashidi.github.io/ascent/
**Android app:** [ascent.apk (v1.0)](https://github.com/Yassin-Alrashidi/ascent/releases/download/v1.0/ascent.apk)

Five stages, about ten minutes end to end, then an endless mode. `index.html` is the whole game: no build step, no dependencies, no network requests. It is also an installable PWA (manifest, icons, offline service worker), so it works from the link with no connection after the first visit.

- Drag (or arrow keys) to move.
- Each stage adds something: wind, sliding gates, a hunter that follows you.
- Three lives. Clearing a stage gives one back.
- Best altitude is kept in the browser.

Fonts: Anton and JetBrains Mono, embedded in the file.

## The Android app

`ascent.apk` is attached to the [v1.0 release](https://github.com/Yassin-Alrashidi/ascent/releases/tag/v1.0). It bundles the whole game inside the app, so it plays offline and needs no network at all.

**Signing:** the APK is signed with a private key that is deliberately not in this repository. Any future build must be signed with that same key, or Android will refuse to install it over the existing app. Keep the keystore backed up somewhere safe.

![ASCENT](cover.png)
