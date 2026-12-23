# Notes for Claude

- Always push changes straight to `main` (the owner's standing instruction). No pull requests needed.
- Med/feed time changes ship as one-time `fixXxxN()` migrations in `index.html` that update the items saved in the browser (localStorage key `nicu-care-v1`). Add each new fix to all three call sites (startup + both import paths).
- To take a med off the schedule temporarily, set `active = false` (shows under Care items → Paused) instead of deleting it.
- **Bump `const VERSION` in `index.html` on every change** (format `YYYY-MM-DD.N`). Open copies of the app only reload themselves when it changes; forgetting it means phones keep the old version.
- The app has an English/Español toggle. Spanish is a display-time translation: the `ES` dictionary and `ESRX` rules in `index.html` (between `/*ES_BEGIN*/` and `/*ES_END*/`). Any new or changed on-screen text, med name, dose line or tip needs a matching Spanish entry there, or it shows in English. In Spanish mode, `MISS` (browser console) lists text that had no translation.
