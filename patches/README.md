# Tracker.gg profile fallback

This patch targets the desktop Tracker view in Bakkboard 1.6.5. In that release, Tracker can return a blocked response that Bakkboard reports as `rate_limited` without a retry timestamp. The background timer can then retry immediately. The patch honors a supplied retry timestamp or uses a 20-minute cooldown when the backend supplies none.

**Open on Tracker.gg** opens the selected player's public profile in the default browser. This gives users access to the public stats page when the in-app request fails. Automatic charts still require working API access from Tracker Network.

## Apply to the desktop source

This fork contains the Bakkboard website. Run these commands from the desktop application's source directory containing `static/app.js` and `static/index.html`. Use the path to the patch file in this fork.

```sh
git apply --check --ignore-space-change /path/to/tracker-gg-profile-fallback.patch
git apply --ignore-space-change /path/to/tracker-gg-profile-fallback.patch
node --check static/app.js
```

In the desktop app, open **Charts → Tracker.gg** and select a player. **Open on Tracker.gg** should open that player's public profile. For a `rate_limited` response without `retry_after`, the UI should display a cooldown and wait before sending another request. Existing cached results can still render.
