# TAPNOVA — NFC Tap Cards

The TAPNOVA storefront, rebuilt as a single self-contained HTML file. No build step, no framework, no server required. Drop `index.html` on any host and it works.

**Live preview:** https://claude.ai/artifact/HkMX8PdymbnxmKYgZTqYsK

---

## What's in here

| File | What it is |
|---|---|
| `index.html` | The entire site — markup, styles, catalog, pricing, cart and checkout |

Pages (hash routing, so deep links work on any static host):

`#/` home · `#/shop` · `#/p/google` · `#/p/instagram` · `#/p/tiktok` · `#/p/facebook` · `#/cart` · `#/checkout` · `#/how-it-works` · `#/faq` · `#/contact` · `#/bulk` · `#/track` · `#/policy/shipping` · `#/policy/returns` · `#/policy/privacy` · `#/policy/terms`

---

## Hosting it

Any static host works. Pick one:

**GitHub Pages** (free)
1. Repo → Settings → Pages
2. Source: `Deploy from a branch`, branch `main`, folder `/ (root)`
3. Save. Live at `https://robotking873-dev.github.io/tapnova/` in about a minute.
4. For `tapnova.org`: add a file named `CNAME` containing `tapnova.org`, then point your domain's DNS at GitHub Pages.

**Netlify / Vercel / Cloudflare Pages** (free, faster, easier custom domains)
- Connect this repo, leave the build command blank, publish directory `/`.

---

## Setting it up

Everything you'd normally change lives in one `CONFIG` block near the top of the `<script>` in `index.html`:

```js
const CONFIG = {
  email: "thebusinessconnection19@gmail.com",
  formEndpoint: "",      // see below
  stripeLinks: {},       // see below
  freeShipThreshold: 2,
  singleShipFee: 3.95
};
```

### 1. Receiving orders and messages

Out of the box, submitting an order opens a pre-filled email to your address. That works, but it depends on the customer having an email app.

Better: create a free form endpoint (Formspree, Basin, Web3Forms) and paste the URL into `formEndpoint`. Orders and contact messages then land in your inbox automatically, and the email fallback stays in place if the request fails.

### 2. Taking payment

As shipped, checkout collects the order and tells the customer you'll email a payment link. That's deliberate — a static site can't safely hold Stripe secret keys.

To let people pay instantly, create a **Stripe Payment Link** for each pack and paste them in:

```js
stripeLinks: {
  "google-large-1":  "https://buy.stripe.com/xxxxx",
  "google-large-3":  "https://buy.stripe.com/yyyyy",
  "instagram-wallet-5": "https://buy.stripe.com/zzzzz"
}
```

Key format is `<product>-<size>-<quantity>`:
- product: `google` `instagram` `tiktok` `facebook`
- size: `wallet` `counter` `large`
- quantity: `1` `2` `3` `5` `10` `25`

When a cart holds a single item that has a link, a **Pay now** button appears at checkout.

### 3. Changing prices

One place, near the top of the script:

```js
const TIERS = {
  wallet: [[1,14.95],[3,34.95],[5,49.95],[10,84.95],[25,174.95]],
  counter:[[1,24.95],[2,44.95],[3,59.95],[5,89.95],[10,159.95],[25,349.95]],
  large:  [[1,34.95],[2,59.95],[3,84.95],[5,129.95],[10,219.95],[25,474.95]]
};
```

Each row is `[quantity, price for the whole pack]`. Per-card prices, savings and the price tables all recalculate themselves.

### 4. Changing wording or products

`PRODUCTS` holds every product's name, headline, description, designs and feature bullets. `FAQS` holds the FAQ. `POLICIES` holds the four policy pages. All plain text — edit and save.

---

## Pricing, December 2026

Unified by **card size** rather than by platform, so the same physical card costs the same whichever network it points to.

| Qty | Wallet 3.5×2" | Counter 3×3" | Large 4×4" |
|---|---|---|---|
| 1 | $14.95 | $24.95 | $34.95 |
| 2 | — | $44.95 | $59.95 |
| 3 | $34.95 | $59.95 | $84.95 |
| 5 | $49.95 | $89.95 | $129.95 |
| 10 | $84.95 | $159.95 | $219.95 |
| 25 | $174.95 | $349.95 | $474.95 |

Free shipping on 2+ cards; $3.95 on single-card orders.

---

## Notes

- No logos belonging to Google, Instagram, TikTok or Facebook are used anywhere — card artwork is text and generic shapes only, and a disclaimer runs in the footer.
- The cart uses `localStorage` with an in-memory fallback, so it survives a refresh but never leaves the browser.
- No analytics, trackers or third-party scripts are included.
