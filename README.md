# Desvina's Multiverse — Birthday Edition 21

A responsive, single-page birthday journey with a space theme.

## App

- `index.html` — interactive birthday experience.
- `assets/photos/` — original photo collection (15 files, still needs uploading).
- `assets/songs/` — three original MP3 soundtracks (still need uploading).
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.

## Add the original assets

The source archive `Multiverse.zip` contains the original media. Keep the filenames unchanged and place:

- All 15 images in `assets/photos/`.
- All 3 MP3 files in `assets/songs/`.

The website already references those exact filenames. The empty `.gitkeep` files only preserve the folders until the media is added.

## Privacy — read before publishing

GitHub Pages websites are publicly accessible on the internet, even when their source repository is private. Publishing this site will expose the bundled photos and audio to anyone who has the site URL (and potentially search engines). Only publish if you are comfortable with that.

The login is a playful birthday gate, not secure authentication. The wishlist opens WhatsApp with a prefilled message; the visitor must tap Send.

## Deploy

The workflow deploys the repository root on every push to `main`. In **Settings → Pages**, select **GitHub Actions** as the build and deployment source.
