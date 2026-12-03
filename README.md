# Adom Fresh — website

Website for **Adom Fresh multi-purpose liquid soap**. *Gentle on hands, tough on grease.*
Pink, yellow and green, in 450ml and 750ml bottles and 5L gallons. Dome Pillar 2, Accra.

It's a single static page: no build step and no server. Customers choose what they want and the order is sent on WhatsApp.

## Features

- **Place your order:** customers pick any mix of sizes and colours with quantities. They add their name and choose delivery or pickup, and WhatsApp opens with the full order typed out.
- **Product picker:** choose a colour and size, see the photo, then tap **Add to order** (or order just that item).
- **Order counter:** the menu shows how many items are in the order, and a bar at the bottom links back to it. The order stays saved on the customer's device.
- **Call or WhatsApp:** one number for both, 059 632 2538.
- **Floating 3D soap bubbles** (Three.js) across the whole page. Tap a bubble to pop it.
- **Works on phones and desktops,** in light and dark mode.

## Folder structure

```
index.html          the whole site: page, styles and scripts
media/              product photos and the two short videos
logo/               logo files used on the site
icons/              favicon (SVG), Apple touch icon, app icons
favicon.ico         browser-tab icon
site.webmanifest    name, colours and icons for "Add to home screen"
brand/              full logo kit (SVG and PNG, light and dark, plus favicons), for print and social media
```

## Common edits

All of these are in `index.html`.

**Prices.** Search for `const PRICE` and replace `null` with the price in cedis:

```js
const PRICE={'450ml':25,'750ml':35,'5L':180};
```

The numbers above are only an example. Once all three sizes have a price, the site shows the price on each item, line totals and a grand total, and includes them in the WhatsApp message. Leave them as `null` and it says "Price confirmed on WhatsApp" instead.

**Phone number.** Search for `233596322538` (the WhatsApp and call links) and `059 632 2538` (the number shown on the page), and replace every match.

**Photos.** Replace the files in `media/`, keeping the same file names, or update the `src` paths in `index.html`.

## Publish with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, set the source to **Deploy from a branch**. Choose `main` and `/ (root)`, then click **Save**.
3. After a minute or two, the site is live at `https://stanley-0.github.io/adom-fresh/`.

The empty `.nojekyll` file tells GitHub Pages to serve the files exactly as they are.

## Run it locally

Any static server works, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The page loads Three.js (for the bubbles) from jsDelivr and its fonts from Google Fonts, so it needs an internet connection.
