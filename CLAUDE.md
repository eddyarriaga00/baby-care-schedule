# Notes for Claude

- Always push changes straight to `main` (the owner's standing instruction). No pull requests needed.
- Med/feed time changes ship as one-time `fixXxxN()` migrations in `index.html` that update the items saved in the browser (localStorage key `nicu-care-v1`). Add each new fix to all three call sites (startup + both import paths).
- To take a med off the schedule temporarily, set `active = false` (shows under Care items → Paused) instead of deleting it.
- **Bump `const VERSION` in `index.html` on every change** (format `YYYY-MM-DD.N`). Open copies of the app only reload themselves when it changes; forgetting it means phones keep the old version.
