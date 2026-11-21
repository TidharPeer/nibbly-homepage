# Nibbly homepage

Landing page, Terms of Service, and privacy policy for the Nibbly game. The site is static HTML, CSS, and JavaScript, using artwork and copy from the game project.

## Build

Run `node build.mjs`. This copies the homepage and `terms.html` into `dist/` and generates `dist/privacy.html` from `privacy.json`. The game images are in `dist/assets/`.

## Vercel

Import this repository into Vercel with the repository root as the project root. `vercel.json` sets the build command and `dist` output directory. No environment variables or package installation are required.

The App Store link is live in `index.html`. The Google Play area remains a coming-soon placeholder; add its store URL after release. Review `privacy.json` and `terms.html` against the released game's data practices and purchase setup before using their URLs in store listings.
