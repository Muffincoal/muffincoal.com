# Muffincoal’s website

[muffincoal.com](https://muffincoal.com) is my little corner of the internet.

Open `index.html` in a browser to preview the page. The fonts and images are local, so no build step is needed for a preview.

The introduction and links live in `index.html`. The layout and landscape are in `style.css`. The muffin in the header and browser tab is `favicon.svg`. The other SVGs are in `assets/icons/`.

## Publishing

Cloudflare deploys `main` to [muffincoal.com](https://muffincoal.com) through the `muffincoal-website` Worker. It publishes `index.html`, `style.css`, `favicon.svg`, and everything in `assets/`. If you add another top-level page, include it in the build command under **Settings → Builds** in Cloudflare.

## Credits

- [Mountain Dusk Parallax Background](https://ansimuz.itch.io/mountain-dusk-parallax-background) by Luis Zuno (ansimuz), CC0. The scene combines the moon and clouds from version A with the mountains, water, and pines from version B. CSS positions and tints the layers.
- [Koko](https://jamesurobertson.itch.io/koko) by James U. Robertson, CC0. Click, tap, or focus the cat and press Enter to pet her.
- DM Sans and Jersey 10 are bundled under the SIL Open Font License. See the licenses in `assets/fonts/`.
