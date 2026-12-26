# AL GHALIB CO. LTD. website

A responsive static corporate website built with HTML, CSS and vanilla JavaScript. It works on GitHub Pages without a server.

## Run locally

Open `index.html` in a browser, or serve the folder with any static-file server. All navigation uses relative paths.

## Publish with GitHub Pages

1. Create a GitHub repository and upload this folder's contents.
2. In **Settings → Pages**, choose **Deploy from a branch**, select the branch and `/ (root)` folder, then save.
3. GitHub will publish the site at the URL it shows in the Pages settings.

## Update brand assets

- The supplied logo is at `assets/images/al-ghalib-logo.png`. Replace it with a similarly proportioned PNG (or update the shared header/footer in `assets/js/main.js`).
- Image addresses are easy to locate in the page `style` attributes and in `assets/js/media-config.js`. Download approved images into `assets/images/` and replace the URL with a relative path.
- Each expertise card is prepared as a video slot. Add MP4s to `assets/videos/` such as `road-minerals.mp4`, then add a `<video>` source or update the relevant card. Static GitHub Pages cannot receive permanent visitor uploads.

## Content, language and contacts

- English is the default. Language choice is remembered in the browser. Add or amend Arabic strings in `assets/js/translations.js`.
- The agencies, careers and news pages deliberately use editable placeholders: replace them only with approved information.
- Contact and newsletter forms use `mailto:` to `info@alghalib.org`; they do not claim to submit data. Connect a real endpoint later if desired.
- Add confirmed address, phone, social links, policy pages and agency photographs where marked.

## Credit

Footer credit: Website built by Sijo Ummachan.
