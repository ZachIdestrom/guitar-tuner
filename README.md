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

Offline caching is cache-first, so edits will not show up until you bump `VERSION` in `sw.js` (for example `tuner-v1` to `tuner-v2`) and redeploy. Old caches are deleted on activate. Reload twice, or reopen the app, to pick it up.
