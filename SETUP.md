# Stillpoint 🌿
A private, offline-first daily wellbeing app. No accounts, external AI APIs, analytics or paid services.

## Publish on GitHub Pages
1. Open Settings → Pages in this repository.
2. Choose Deploy from a branch, main, /(root), and Save.
3. When GitHub reports the site is live, open its published URL in Safari on iPhone. Share → Add to Home Screen.
4. In Stillpoint Settings, download the recurring calendar reminder or create a daily 7:30 am reminder manually in Apple Reminders with the website link. The static site does not deliver native scheduled push notifications.

## Content and privacy
Starter library: 60 original mood-based affirmations, 31 wisdom stories (traditional retellings and explicitly labelled original Buddhist-inspired stories), 31 Chinese proverbs and classical sayings, 31 journal prompts and 8 guided meditations. The app remembers used items and prioritises unseen items in each pool; once exhausted, it uses the least recently selected item. Mood-based pools may exhaust sooner. Content stays stable within the day for the same mood. Future packs should append items without reordering existing IDs. Bump the service worker cache version when changing app files.

Mood history, favourites, journal and preferences are stored locally in the browser. Export a private backup before clearing browser storage or moving devices. The backup is unencrypted JSON: keep it private. Voice guidance depends on device speech synthesis support. The timer is intended for use with the app open.

## Deployment status
The app source is committed; GitHub Pages must be enabled in repository settings. Test the installed app, offline mode, reminder import and speech on the target iPhone before relying on them.