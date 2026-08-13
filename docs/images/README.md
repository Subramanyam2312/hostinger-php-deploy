# Screenshots to capture

`README.md` references `docs/images/hero.png`, which does not exist yet. Until it does, the image at the top of the README renders as a broken-image icon on GitHub.

## What to capture

**One screenshot, `hero.png`.** The hPanel **File Manager** showing the deployed directory layout — the moment the guide is really about.

1. Sign in to hPanel and open **Files → File Manager**.
2. Navigate to `~/domains/<your-domain>/` so the listing shows `app/`, `database/`, `storage/`, `vendor/`, `.env` and `public_html/` side by side.
3. Capture the file listing. The point is that `.env` and `app/` sit *outside* `public_html/`.

## Phone-friendly capture

You said you record on your phone, so:

- Open hPanel in your phone browser, request the **desktop site** (Chrome: ⋮ → Desktop site; Safari: ᴀA → Request Desktop Website). Mobile hPanel collapses the file listing into a narrow column that doesn't show the layout.
- Screenshot rather than photograph the screen.
- Landscape orientation.

## Before you commit it

**Crop or blur:**
- Your domain name, if you don't want it public
- The `uXXXXXXXX` account identifier in any path
- Your name and email in the hPanel header bar

Save as `docs/images/hero.png`, target under 400 KB. Then delete this file.
