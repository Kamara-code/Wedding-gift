# BridalVault 💍

> *Lock Love. Unlock Milestones.*

BridalVault is a luxury wedding gift registry platform — delivered as a single, self-contained HTML file. Couples curate a registry of gifts and experiences that unlock at meaningful life milestones: Engagement, Wedding Day, and First Anniversary. Guests can contribute in fiat (USD/NGN) or cryptocurrency (SOL via Phantom Wallet).

---

## Features

### 🔒 Milestone-Locked Registry
Gifts are tied to one of three unlock milestones:
- **Engagement** — gifts available immediately upon engagement
- **Wedding Day** — unlocked on the wedding date
- **First Anniversary** — held in the vault until the one-year mark

### 🎁 Gift Registry & Contributions
- Browse curated gift items (experiences, luxury goods, honeymoon packages)
- Contribute partial or full amounts toward any gift
- Choose from preset amounts or enter a custom value
- Leave a personal message with your gift

### 💜 Phantom Wallet / Solana Integration
- Connect a [Phantom](https://phantom.app/) browser wallet
- Gift in SOL (Solana Devnet)
- View wallet address, balance, and transaction history inline
- Auto-connects if the wallet was previously trusted

### 💵 Multi-Currency Support
Contributions can be made in:
- **USD** — US Dollars
- **NGN** — Nigerian Naira
- **SOL** — Solana cryptocurrency

### 📊 Live Donor Wall
A real-time feed displays contributor names, messages, chosen milestone, and gift amounts with smooth animations as new gifts arrive.

### 📈 Vault Progress Tracking
- Total amount raised and donor count
- Percentage funded toward the goal
- Per-item funding progress bars

### 📱 Fully Responsive
Optimised for all screen sizes — desktop, tablet, and mobile — with a hamburger menu for smaller viewports.

### ✨ Premium UI Details
- Dark luxury aesthetic with gold (`#C9A84C`) accents
- Custom cursor (desktop)
- Animated grain overlay
- Scroll-reveal animations
- Animated counting stats
- Sticky marquee banner
- Toast notifications

---

## Getting Started

No build step or dependencies required. BridalVault is a single `.html` file.

```bash
# Just open it in any browser
open bridalvault.html
```

Or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8080
```

---

## Using the Vault

### For Couples (Registry Owners)
1. Click **"Create Your Vault"** to open the setup modal
2. Add gift items and assign each to a milestone tier
3. Share your vault URL with guests

### For Guests (Gift Contributors)
1. Browse the registry and select a gift item
2. Choose a milestone to contribute toward
3. Select a currency (USD, NGN, or SOL)
4. Pick a preset amount or enter a custom value
5. Enter your name and an optional message
6. Click **"Send Gift"** — your contribution appears on the live Donor Wall

### Phantom Wallet (SOL Gifts)
1. Install the [Phantom browser extension](https://phantom.app/)
2. Click **"Connect Phantom"** in the nav or Wallet section
3. Approve the connection in the Phantom popup
4. Select SOL as your currency and send your gift

> **Note:** The Phantom integration uses **Solana Devnet** — no real funds are transferred in the current demo.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Structure | Vanilla HTML5 |
| Styling | Vanilla CSS3 (custom properties, grid, flexbox) |
| Interactivity | Vanilla JavaScript (ES6+) |
| Fonts | Google Fonts — Cormorant Garamond, DM Sans, Cinzel |
| Wallet | Phantom Wallet SDK (Solana) |
| Network | Solana Devnet |

No frameworks. No bundler. No npm. Zero external dependencies beyond Google Fonts.

---

## Sections

| Section | Description |
|---|---|
| **Hero** | Tagline, CTA, live registry preview panel, animated stats |
| **How It Works** | 4-step explainer (Create → Curate → Share → Unlock) |
| **Vault Registry** | Full registry demo with gift items and gifting panel |
| **Donor Wall** | Live feed of contributions |
| **Milestones** | Explainer cards for the three unlock tiers |
| **Phantom Wallet** | Wallet connect UI and SOL transaction log |
| **FAQ** | Accordion-style frequently asked questions |
| **Footer** | Brand links and legal |

---

## Demo Data

The file ships with demo registry data (couple name, wedding date, gift items, seed donors) so it works out of the box without any backend. All contributions made in the demo update the UI state in memory — refreshing the page resets to the seed state.

---

## Customisation

All visual tokens are CSS custom properties at the top of the `<style>` block:

```css
:root {
  --gold: #C9A84C;
  --ivory: #F5F0E8;
  --void: #080808;
  /* ... */
}
```

To personalise the registry, edit the HTML directly — update the couple's name, wedding date, gift items, milestone labels, and seed donor data in the `<body>`.

---

## Browser Support

Works in all modern browsers. The custom cursor requires a pointer device (`pointer: fine`) and is hidden automatically on touch screens.

---

## License

This project was created as a design/prototype demo. Check with the original author regarding usage rights before deploying commercially.
 
