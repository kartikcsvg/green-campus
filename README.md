# Green Campus – GSC Valod

A small web project for the Green Campus initiative at Government Science College, Valod. The current repository contains a QR-code landing page for the **Convolvulaceae (Morning Glory) plant family**.

## Current status

- [x] Responsive QR-code landing page in Gujarati and English
- [x] QR code generated in the browser with QRCode.js
- [ ] Publish the plant information page
- [ ] Replace the placeholder GitHub Pages URL
- [ ] Verify the QR code and direct information link after deployment

> **Important:** The current `qr.html` file still uses the placeholder URL `https://yourusername.github.io/gsc-valod/convolvulaceae.html`. The linked `convolvulaceae.html` page is not yet present in this repository, so the QR code and direct link are not ready for public use.

## Repository contents

| File | Description |
| --- | --- |
| `qr.html` | Gujarati/English landing page that generates a QR code for the plant information page |

## Run locally

1. Clone or download this repository.
2. Open `qr.html` in a modern web browser.
3. The QRCode.js library and Google Fonts are loaded from external CDNs, so an internet connection is required for those resources.

## Deploy with GitHub Pages

1. Add the plant information page (planned filename: `convolvulaceae.html`).
2. Edit `INFORMATION_PAGE_URL` in `qr.html` and replace the placeholder with the actual published page URL.
3. In the repository, open **Settings → Pages**.
4. Configure GitHub Pages to deploy from the `main` branch and the repository root.
5. Wait for deployment, then open the published page and test both the QR code and the direct link on desktop and mobile.

Do not print or distribute the QR code until it points to the real, published information page.

## Planned improvements

- Add the Convolvulaceae information page with reviewed plant information.
- Add a clear project homepage and navigation as the project grows.
- Test responsive layout, QR scanning, and keyboard accessibility.
- Document image, text, and third-party library sources.

## Contributions

Issues and pull requests for bug fixes, accessibility, documentation, and useful plant-information improvements are welcome. Please describe the problem and the proposed change clearly.

## License

No license has been added yet. Until the repository owner chooses and adds a license, the source code should not be assumed to be available for reuse, modification, or redistribution.
