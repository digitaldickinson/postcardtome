# Postcard to Future Me

**Open it:** https://digitaldickinson.github.io/postcardtome/

<img src="qr.png" alt="QR code linking to https://digitaldickinson.github.io/postcardtome/" width="220">

Scan with a phone camera, then add it to your Home Screen (see below).

A single-page reflection postcard for students. Take or upload a photo for the
front (drag to reframe, pinch or scroll to zoom), turn the card over and write on the back, then save or share it as one
image (front above back, A6 proportions, 1050 × 1480 px).

The back has three prompts: **What I did**, **What I said**, **What I thought**.

## Privacy

No accounts, no server, no tracking. The photo and text never leave the phone
unless the student saves or shares the image. Photos are re-drawn through a
canvas, which strips EXIF/GPS data. Nothing is stored: close the page and the
card is gone, so students should save it.

## Saving and sharing

- **Save to Camera Roll / Save to Gallery** opens the phone's share sheet with
  just the image; choose *Save Image*.
- **Share** opens the same sheet with a title and a one-line caption, for Mail,
  Messages, WhatsApp, social apps and so on. The reflection text stays in the
  picture rather than the caption.
- Where a browser has no share sheet (most desktops), the button becomes
  **Download image**.

## Add to Home Screen

It installs as a web app and works offline once opened.

- **iPhone/iPad:** in Safari, Share → *Add to Home Screen*. A tip on the page says so.
- **Android / desktop Chrome or Edge:** an *Install* button appears on the page.

Nothing is stored on the phone, so installing loses nothing and there is no
Safari-vs-Home-Screen storage split to worry about.

## Hosting

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / `(root)`.
No build step. Files: `index.html` (the app), `manifest.json`, `sw.js`
(offline cache), icons.

**When you change `index.html`, bump `VERSION` in `sw.js`.** Installed copies
show the cached version instantly and fetch the new one in the background, so
students see updates the *second* time they open it.

## Known limits

- Writing on the back zooms the card in on phones. The keyboard behaviour on
  iOS Safari is the thing to check on a real device.
- Platform icons and labels are chosen from the browser's user agent.
