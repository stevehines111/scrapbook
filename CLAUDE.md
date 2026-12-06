# Scrapbook

Lay out your own photos on a sheet, print the sheet on a Canon PIXMA PRO-100,
cut the photos out and glue them into a physical scrapbook. Replaces doing this in Lightroom.
Used on a Windows desktop, a shared MacBook and a Windows school laptop, so it is a web page with
nothing to install. Hosted on GitHub Pages: https://stevehines111.github.io/scrapbook/

## Decisions (Steve's)
- Freeform layout: pick the sheet, drop photos, drag, resize, crop, nest, print. Packing only on the Auto organize button.
- Sheet sizes: 13 × 19 (A3+), 8.5 × 11 (Letter), 4 × 6.
- Photos come in as files, a Google Photos album zip, or picked straight from Google Photos (the Google Photos button).
- Clearing the tray: × on a photo (or Delete on a focused one), Clear used (every photo on any sheet right now), Clear all.
  Clearing never touches the sheets; undo brings photos back. No "printed" tracking: the browser can't tell a print from Cancel.
- Public static page. Photos never leave the computer: no uploads, no server, no analytics. Google Photos come from
  Google straight to the browser (or through the relay on your own Google account, stored nowhere, if it is turned on).
- Work saves on the computer by itself; a refresh loses nothing. Another computer: carry a scrapbook file (File menu).
  Save PDF sits under the ▾ on Print. (Option B of the 2026-10-02 mock, built on Steve's go-ahead.) Google Drive built
  into the page: not built; revisit only if carrying a file gets old. It would upload photos to your own Drive and need
  a Drive scope in the Cloud project.

## Stack
- One file, `index.html`: HTML, CSS and JS inline. No build step, no framework.
- `privacy.html`: the privacy page Google's sign-in screen links to. Nothing in the app links to it. Keep it true
  when what the page loads or sends changes.
- JSZip (cdnjs), heic2any (jsdelivr) and pdf-lib 1.17.1 (cdnjs), each loaded only when needed (a zip or scrapbook
  file, a HEIC photo, Save PDF), with SRI hashes.
- DM Sans from Google Fonts, system font fallback.
- Layout model is in inches. Each photo: x, y, w, h, rotation (0/90/180/270), crop (zoom >= 1, pan -1..1).
  The image always covers its frame.
- Photos cleared from the tray stay loaded and are listed in `doc.hidden`, so sheets keep them and undo covers clearing
  (and Start over, and opening a scrapbook file). Undo does not survive a refresh; the work does.
- Images: ~400px tray thumbnails, ~2000px on-screen previews, the original file for printing.
- `samples/`: 8 picsum.photos images (Unsplash license), used by "Try sample photos".
- `relay/Code.gs`: Google Apps Script relay for Google Photos downloads (below). Deployed 2026-09-29 on Steve's
  Google account as "Scrapbook relay"; its URL is `RELAY_URL` in `index.html`.

## Google Photos
- Google Cloud project `scrapbook-510121`: Photos Picker API on, OAuth app In production, unverified (Steve published it
  2026-12-06). Testing mode expired every approval after 7 days, and a Family Link supervised account (Makenna's) needs
  a parent's approval each time, because the Photos scope is "sensitive" and Family Link only waives approval for
  name/email sign-ins. Unverified means a "Google hasn't verified this app" screen on first approval and a lifetime cap
  of 100 users; anyone with a Google account can now use the button for their own photos. Verification is not needed
  for family use (the console's "requires verification" banner can sit); adding a logo would force it. `Back to
  testing` on the Audience page undoes the publish.
  Branding page: home page, `privacy.html` and authorized domain `stevehines111.github.io`.
  Web Client ID (public): `513388922895-t19kimvqn3g27m9he4lflflnn8ldbn1b.apps.googleusercontent.com`.
  Authorized origins: `https://stevehines111.github.io` and `http://localhost:8000` only. Scope: `photospicker.mediaitems.readonly`.
- The button (tray empty state, and under Add photos) shows only on those two origins. `?gp=test` also shows it on
  localhost / 127.0.0.1 for mocked tests; it changes nothing on the real origins.
- Sign-in: Google Identity Services token client (`accounts.google.com/gsi/client`, loaded only on those origins; no SRI,
  Google does not version it). First connect in a page session shows the account chooser. Token in memory only, reused
  until it expires. `Switch account` in the panel forces the chooser.
- Picking: creates a Picker session and opens `pickerUri/autoclose` in a new tab. Sign-in and the tab open synchronously
  inside a click; after a sign-in, the panel's `Pick photos` button is the fresh click. Polls at Google's interval, paused
  while the tab is hidden, until photos are picked or Google's timeout.
- Bringing them in: photos only (videos skipped), each downloaded at its own width and height (`=w{w}-h{h}`, a JPEG even
  for HEIC originals) with the bearer token, 4 at a time, into the normal import. The session is deleted after.
- Direct download from `lh3.googleusercontent.com` with the Authorization header works in Chrome: real sign-in test
  2026-09-29, Steve's account, 7 photos, zero relay calls (a probe on a made-up lh3 path had been refused, which was
  misleading). The relay stays as a fallback: if a direct download fails as a network/CORS error, downloads go through
  the relay; with `RELAY_URL` empty, a `Google Photos download blocked` toast and the exact error in the console.
- Relay (`relay/Code.gs`): a text/plain POST `{ url, token }` (no CORS preflight); refuses any host but
  `lh3.googleusercontent.com`; fetches with the caller's own token; returns `{ ok, mimeType, data }` (base64). Stores
  nothing, no secrets. Runs on the deploying account's Apps Script quota. To turn it on:
  1. script.google.com → New project → paste `relay/Code.gs` over `Code.gs` → Save.
  2. Deploy → New deployment → type Web app. Execute as: Me. Who has access: Anyone. Deploy, authorize when asked.
  3. Copy the web app URL (ends in `/exec`) → set `RELAY_URL` in `index.html` → commit.
- Checked with Google mocked (Playwright routes on port 8101) and with a real sign-in on localhost:8000. Not yet
  established: that Makenna's approval now lasts past 7 days (published 2026-12-06), Safari on the MacBook.

## Auto organize
Top-bar button that packs the current sheet's photos into the safe area (the 0.25 in inset). It guarantees:
- Sizes and crops kept. Nothing shrinks or gets re-cropped.
- Guillotine layout: every cut runs straight across the remaining piece, so a paper trimmer separates everything.
- Edge to edge from the top-left of the safe area. A photo may turn 90° (frame and image together).
- Best of many sort, fit and split rules: most photos on the sheet, then fewest turned photos (upright looks right
  on screen), then the largest empty rectangle. Same input, same result.
- Overflow goes to new sheets of the same size and orientation, right after the current one. A photo too big for the
  safe area either way round (e.g. Full sheet) stays where it is.
- One undo step puts everything back, including removing added sheets.

All sheets (the arrow beside the button; on with 2+ sheets): same guarantees, across every sheet.
- Sheets of the same paper size share one pool. Photos never move to a different paper size; portrait and landscape
  sheets of the same paper do share.
- Fills sheets first to last. Each takes the most photo area that fits (not the most photos), around any photo too big to move.
- Overflow goes to new sheets after the last sheet of that size. Sheets it empties are removed; sheets that were blank stay.

## Saving and the scrapbook file
- IndexedDB database `scrapbook` (every stevehines111.github.io page shares one origin): store `photos` (original,
  thumbnail and preview blobs, saved once as each photo comes in) and `meta` key `state` (layout and Cut marks, saved
  0.4 s after a change, and when the tab is hidden or closed). On load, photos cleared from the tray and on no sheet are
  deleted. Top-left status: Saved / Saving… / Not saved (storage full) / In another tab.
- One tab saves at a time (Web Locks, `scrapbook-saving`). A second tab opens the saved work and does not save. Its
  `Use here` takes over: untouched, it reloads with the other tab's latest; changed, its own work is saved.
- "Leave site?" only when work would be lost: a save still writing, or a tab that isn't saving and was changed.
- Saved work lives in one browser on one computer. Clearing browser data deletes it; Safari may delete it after a stretch
  without visits. The scrapbook file is the backup.
- Scrapbook file (`Scrapbook YYYY-MM-DD.scrapbook`): an uncompressed zip of `scrapbook.json` (`app`, `version` 1, `doc`,
  `cutMarks`, `photos: [{ id, name, file }]`) and `photos/` (the originals). Open from File or by dropping it on the
  page (a `.zip` with `scrapbook.json` works too). Opening gives everything new ids, replaces what is open and is one
  undo step.

## Save PDF
- Built in the page with pdf-lib: one page per sheet with photos (all, or This sheet), each at its exact paper size,
  72 pt to the inch. Each photo is its own file embedded once (JPEG and PNG as they are, anything else re-encoded as a
  full-size JPEG), clipped to its frame and placed with the same geometry as screen and print. JPEG EXIF orientation is
  applied in the PDF (browsers show photos turned by it; pdf-lib embeds raw pixels). Cut marks shared with Print.
- Checked 2026-10-02 against Chrome's print output of the same sheets (13 × 19, 8.5 × 11 landscape, 4 × 6 full sheet;
  turned, cropped, all 8 EXIF orientations, PNG, WebP): same page sizes, worst 16 px patch differs by under 4 of 255 at
  40 dpi. Not yet established: Safari on the MacBook (saving, Save PDF, scrapbook file).

## The print-size check (the one that matters)
A wrong physical print size is the risk. Print sets `@page { size: <W>in <H>in; margin: 0 }` and draws the
sheet in real inches with full-resolution images. To check after any change to printing: serve the folder,
drive it with Playwright + installed Chrome, place a photo, set it to 4×6, and `page.pdf({ preferCSSPageSize: true })`.
The page must be exactly 936 × 1368 pt (13 × 19), 612 × 792 pt (8.5 × 11) or 288 × 432 pt (4 × 6), landscape
swapped, and the 4×6 photo 288 × 432 pt within 1 pt. Save PDF must give the same: same page sizes, the 4×6 photo
288 × 432 pt in the same spot. Last run 2026-10-02 (after Save PDF): print and PDF both exact.
Keep test scripts and node_modules out of this repo.

## Out of scope for now
Google Drive sync, more than one saved scrapbook in the browser, captions or text, stickers or backgrounds, color
profiles, phone layout.
