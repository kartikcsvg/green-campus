# Green Campus – GSC Valod

A bilingual Gujarati and English plant-learning resource for the Green Campus initiative at Government Science College, Valod.

## Current features

- Responsive QR-code landing page in Gujarati and English
- QR code generated in the browser with QRCode.js
- Convolvulaceae family information page with a modern botanical design
- General botanical characteristics and specimen-observation notes
- External botanical references for further learning
- Searchable plant library with Gujarati and English labels
- Plant-library category filters for families and species
- Individual QR codes on species profiles, generated from each page's current URL
- Individual bilingual species profiles for *Ipomoea purpurea*, *Ipomoea nil*, *Ipomoea indica* and *Ipomoea alba*
- QR destination is built relative to the current site location, so it works when hosted under a GitHub Pages project path

## Repository contents

| File | Description |
| --- | --- |
| `qr.html` | Landing page with a QR code and a direct link to the plant guide |
| `convolvulaceae.html` | Gujarati and English educational guide to the Convolvulaceae family |
| `plant-library.html` | Searchable bilingual library of current family and example entries |
| `ipomoea-purpurea.html` | Gujarati and English species profile for *Ipomoea purpurea* |
| `ipomoea-nil.html` | Gujarati and English species profile for *Ipomoea nil* |
| `ipomoea-indica.html` | Gujarati and English species profile for *Ipomoea indica* |
| `ipomoea-alba.html` | Gujarati and English species profile for *Ipomoea alba* (Moonflower) |

## Run locally

1. Clone or download this repository.
2. Open `qr.html` in a modern browser to view the QR landing page.
3. Open `convolvulaceae.html` to view the plant guide directly.
4. An internet connection is needed for Google Fonts and the QRCode.js CDN library.

## Deploy with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under Build and deployment, select **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then save.
4. Wait for GitHub Pages to publish the site.
5. Open the published `qr.html` page and test the QR code and direct information link on desktop and mobile.

The QR destination is calculated from the current page URL. This avoids hard-coding a username or repository URL.

## Botanical accuracy

The plant guide summarizes family-level characters. Characteristics can vary among genera and species. It is not a species-level identification, food-safety or medical guide. Consult the linked botanical references or a qualified botanist for precise identification.

## Contributions

Issues and pull requests for corrections, accessibility, documentation, and useful plant-learning improvements are welcome. Please explain the proposed change and include supporting references for botanical edits.

## License

The original project source code is licensed under the MIT License. See the [`LICENSE`](LICENSE) file for the full terms. This license does not automatically apply to third-party assets, including Wikimedia Commons photographs, which remain subject to their individual licenses and attribution requirements. External libraries and fonts are subject to their own licenses and terms.

## Photo credits

The plant profiles and Convolvulaceae photo gallery use files hosted by Wikimedia Commons. Please retain the author attribution and license links shown with each image when reusing or adapting the pages:

- Magnus Manske, *Ipomoea purpurea* flower and plant photographs — CC BY-SA 2.5.
- Dinesh Valke, *Ipomoea nil* photograph — CC BY-SA 2.0.
- PapiPijuan, *Ipomoea indica* flower photograph — CC BY-SA 4.0.
- Epibase, *Ipomoea alba* photograph — CC BY 3.0.

The images are examples of different species within the family, not a single-species photo set. See each linked Commons file page for full attribution and license terms.
