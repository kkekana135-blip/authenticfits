# AuthenticFits

AuthenticFits is a responsive, single-page storefront for Bombs & Banter merchandise. The page uses a full-screen product showcase, an interactive 3D-style carousel, size and color selection, a persistent shopping bag, drop-date information, and a contact page.

The entire application is contained in [`index.html`](index.html). Styles, scripts, and product images are included in that file, so it can be opened directly in a browser or hosted by any static web host.

## Features

- Responsive desktop and mobile layouts
- Draggable and keyboard-accessible product carousel
- Back, front, and flat product views
- Black and white color options
- S, M, L, and XL size selection
- Shopping bag with quantity controls
- Bag contents saved in browser `localStorage`
- Contact details with copy-to-clipboard support
- Drop-date drawer
- Reduced-motion support
- No build step or package installation required

## Run locally

Open `index.html` directly in a browser, or serve the folder with a local HTTP server:

```bash
python3 -m http.server 8080
```

Then visit:

```text
http://localhost:8080
```

## Configuration

Edit the constants near the bottom of `index.html`:

```javascript
const CONTACT = [
  {label:'Email', value:''},
  {label:'Phone', value:''},
  {label:'WhatsApp', value:''}
];
const PRICE = 650;
```

- Add the public contact values to `CONTACT`.
- Change `PRICE` to update the displayed and cart totals.
- Update `ITEMS` and `HERO` to change carousel views or product positioning.
- Replace entries in `IMG` to use different embedded product images.

The contact page and checkout flow are not payment integrations. The checkout action directs customers to the contact page and displays a message that online payment is not configured.

## Bag storage

Shopping bag data is stored under the `af-bag` key in browser `localStorage`. To reset it during testing, open browser developer tools and run:

```javascript
localStorage.removeItem('af-bag');
```

## Keyboard controls

- Left Arrow: previous product
- Right Arrow: next product
- Escape: close the shopping bag or drop-date drawer

## Deployment

Because the project is static, it can be deployed to GitHub Pages or any static hosting service. Deploy the repository with `index.html` as the root entry file.