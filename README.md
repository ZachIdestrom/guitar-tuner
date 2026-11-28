# Guitar Tuner

A free, chromatic guitar tuner PWA. Pick a preset or build your own tuning, then tune each string to it. No framework, no build step, no backend, no analytics. The mic audio never leaves the device.

## Run locally

```
python3 -m http.server
```

Open http://localhost:8000. `localhost` counts as a secure context, so the mic works. Add `?selftest` to the URL to run the pitch-detector self-check.

## Deploy to GitHub Pages

1. Create a new GitHub repo and push these files to `main`.
2. Repo Settings > Pages > Build and deployment: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Open the `https://<user>.github.io/<repo>/` URL. The mic only works over HTTPS, which Pages provides.

All paths are relative, so the subpath is fine.

## Add to the iOS home screen

Open the site in Safari, tap Share, then "Add to Home Screen".

## Ship an update

Push to `main`. The service worker is network-first, so the next open with a connection shows the new version; the cached copy is only used offline. Bump `VERSION` in `sw.js` only if you add or rename files.

Add `?rec` to the URL to record what the mic hears (debug aid): Stop recording, then Share recording.
