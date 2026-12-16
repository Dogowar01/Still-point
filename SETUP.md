# Stillpoint 🌿
A private, offline-first daily wellbeing app. No accounts, external AI APIs, analytics or paid services.

## Publish on GitHub Pages
1. Open Settings → Pages in this repository.
2. Choose Deploy from a branch, main, /(root), and Save.
3. When GitHub reports the site is live, open its published URL in Safari on iPhone. Share → Add to Home Screen.
4. If an old home-screen icon persists, export a private backup before removing and re-adding the web app. Restore the backup if needed.
5. In Stillpoint Settings, download the recurring calendar reminder or create a daily 7:30 am reminder manually in Apple Reminders with the website link. The static site does not deliver native scheduled push notifications.

## Content and privacy
Expanded library: 260 original mood-based affirmations, 100 wisdom stories (traditional retellings and explicitly labelled original Buddhist-inspired stories), 108 Chinese proverbs, classical sayings and poetry excerpts, 110 journal prompts and 20 guided meditations. The app remembers used items and prioritises unseen items in each pool; once exhausted, it uses the least recently selected item. Affirmations prioritise unseen content in the selected mood, then unseen content in compatible moods before repeating. The Chinese translations are loose English renderings and individual attributions have not undergone scholarly source verification. Content stays stable within the day for the same mood. Future packs should append items without reordering existing IDs. Bump the service worker cache version when changing app files.

Mood history, favourites, journal and preferences are stored locally in the browser. Export a private backup before clearing browser storage or moving devices. The backup is unencrypted JSON: keep it private. Voice guidance depends on device speech synthesis support. The timer is intended for use with the app open.

## Deployment status
The app source is committed; GitHub Pages must be enabled in repository settings. Test the installed app, offline mode, reminder import and speech on the target iPhone before relying on them.

## Personalise appearance and section order
Choose Sage (original), Plum or Light blue in Settings → Colour and appearance. Each palette supports light, dark and system display modes. Tap Arrange on Today, My space or Settings to drag cards by their handles or move them with the arrow buttons. Changes save automatically to the existing local record; Reset order restores that page's defaults. The palette and layouts are also included in private backups. Older backups without layout preferences use the defaults.


## v1.3 refinements
Morning/evening mode follows local time (evening from 5 pm) or can be selected manually. Evening check-ins, intentions and journal entries are separate from daytime entries; 50 distinct evening reflection prompts use the same unseen-first selection logic. Arrange → Show/Hide controls Today cards; World wisdom is hidden by default and includes 30 original, labelled contemplative reflections. Refresh buttons choose a different item, favouring unseen content. Five-minute and one-minute sessions share optional locally synthesised rain, ocean, forest breeze and bowl sounds (not recordings; bowl tones gently fade and recur). Silence is default. Audio and timer pause when the app is backgrounded. Browser audio support and behaviour should be tested on iPhone. Local records retain their existing IDs; new preferences default sensibly for existing installs.


## v1.4 — Bodhi
Bodhi is an original SVG monk with breathing, blinking, greeting, mood reactions, gestures on tap, evening rest, synchronised meditation breathing and a completion bow. His robe follows the selected palette. Settings → Bodhi companion controls visibility, size and messages; visibility also follows Today → Arrange. Existing custom card orders retain their relative order, with Bodhi inserted at the top. He appears in both meditation lengths when enabled. All animation is local; no network, AI, audio or personal data is sent anywhere. Reduced-motion preferences are respected. Test touch and animation on your iPhone.


## v1.4.1 — Bodhi visibility and anime refinement
The monk is now a larger original chibi anime vector with expressive eyes, shaded robes and a detailed cushion. The release uses versioned script and style URLs, a fresh offline cache and a visible version footer to reduce stale assets. A one-time migration unhides Bodhi; users may turn him off again normally. No journal or history data is removed. If the home-screen app is stale, close it fully and reopen while online, then check the footer for 1.4.1. Do not clear site data without exporting a backup.


## v1.5 — Realistic Bodhi
Uses the selected second concept image as a compact local WebP asset, on Today and during meditation. The original light-blue image is the fallback; sage and plum use optional canvas recolouring of blue fabric. Portrait motion, lighting and messages respond to mood, taps, meditation progress and completion. The portrait is not a rigged character: true blinking, facial changes and independent hand gestures from the earlier vector version are replaced by gentle image motion and light effects. Existing local preferences and history remain; Bodhi is shown once on upgrade and can be hidden again. Reduced motion is respected. The version footer reads 1.5.


## v1.6 — Facial animation
Uses small, registered eyelid and smile image layers derived from the original portrait. Blink while idle, close eyes for meditation and rest, smile when happy. The entire registered portrait moves together during gestures and breathing. Facial layers are cached offline; reduced motion remains supported. This is a layered 2D character, not a fully rigged model. Version footer: 1.6.


## v1.6.1 — Fixed camera
The original portrait stays at exactly the same scale and position. The garden, cushion and portrait lighting no longer move or pulse. A canvas overlay gently deforms only a small feathered area inside the monk's robe; the eyelid and smile layers continue to work independently. Greeting and completion use expression changes rather than whole-image nods or bows. The monk is not a fully articulated model. Body movement respects reduced motion, and the underlying image remains visible if canvas is unsupported. Version footer: 1.6.1.


## v1.6.2 — Cherry blossom ambience and larger meditation companion
Bodhi uses a larger meditation portrait on both companion size settings, with compact sizing on short screens. The local robe deformation is stronger, with 25 eased frames and a 50 ms render interval; the portrait, garden, camera and cushion are fixed. A hand-drawn SVG cherry blossom branch decorates the upper-left corner, and sparse drifting petals decorate the app and meditation dialog without intercepting touches. Reduced motion disables the falling petals and robe movement. Existing stored preferences and records are unchanged. Version footer: 1.6.2.


## v1.6.3 — Bodhi rendering repair
Removed both animated body canvases. An intact base portrait is always visible, with a feathered CSS-masked copy of the same robe moving locally above it. If masking is unsupported or reduced motion is enabled the robe overlay stays hidden. This avoids the previous per-pixel canvas rendering failure. The garden and camera do not move. The default evening expression now has open eyes with periodic blinks, and the happy and peaceful expressions are temporary before returning to the normal expression. Meditation begins with open eyes, then closes them; completion reopens them with a smile. The large meditation portrait and cherry blossom decoration are unchanged. Version footer: 1.6.3.


## v1.7 — More visible Bodhi animation
Replaced the small masked robe patch with full, opaque image frames generated locally offscreen. Original portrait remains the fallback, with no visible canvas. Soft local deformation animates the head, neck, shoulders and robe without transforming the camera or garden. Facial expressions are composited before deformation so they follow the head. Idle breathing, occasional head tilt, tap/mood responses and meditation timing are retained; reduced motion leaves expression changes but suppresses deformation. No new dependencies or paid services. Version footer: 1.7.


## v1.8 — Character cutout and botanical blossoms
Replaces on-device frame generation with a feathered upper-body SVG rig and a small inpainted background plate. The original portrait remains the fallback; the head, shoulders and upper robe move together while the garden and cushion remain fixed. Meditation drives the rig from the breathing timer. All files are local and reduced-motion settings are respected. A detailed shaded botanical branch and larger, individually shaped drifting petals replace the original flat decoration. Version footer: 1.8.


## v1.8.1 — Comfortable reading
Increases story and paragraph text from 14px to 17px, section headings from 17px to 20px, quotations from 23px to 26px, and enlarges labels, buttons, journal, companion messages and meditation guidance. Relative font units, generous line heights and mobile wrapping improve legibility across all palettes. No changes to stored preferences or animations. Version footer: 1.8.1.


## v1.8.2 — Companion compatibility repair
Bodhi uses normal HTML images, a fixed background plate and a separately animated CSS-clipped character layer, rather than nested SVG transforms. The original image and facial layers remain visible if any movement asset fails. The companion reports when device Reduce Motion disables body animation, and retries loading on returning online. Portrait geometry is isolated from typography. Larger fonts and other preferences are preserved. Version footer: 1.8.2.
