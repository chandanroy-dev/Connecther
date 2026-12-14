# ConnectHer

ConnectHer is a single-page, responsive landing page for a membership-based social connection service. It presents the brand, its features, three monthly membership plans, a step-by-step "How It Works" section, member testimonials and an FAQ, and it includes a client-side Razorpay Checkout integration with a sample Node.js backend for creating payment orders.

![ConnectHer landing page design](landing.png)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Payments (Razorpay)](#payments-razorpay)
- [Project status](#project-status)
- [License](#license)

## Features

| Section | What it shows |
|---|---|
| Header | Brand mark and tagline, in-page navigation (Home, Features, Pricing, Testimonials, FAQ) and a Join Now button |
| Hero | Headline, short pitch, Join Now and Learn More buttons, and a row of highlight stats |
| Why Choose ConnectHer | Four feature cards: Verified Profiles, Private Messaging, Smart Matching, Privacy Control |
| Pricing | Three monthly plans: Basic Access (₹299), Plus Access (₹399) and Premium Access (₹499), each with a Pay button |
| How It Works | Four steps: create a profile, verify the account, browse members, start connecting |
| Testimonials | Review cards with rating, date and text |
| FAQ | Expandable questions built with native details elements, no JavaScript needed |
| Call to action and footer | Create Account banner and footer links (Privacy Policy, Terms of Service, Refund Policy, Contact Us, Support) |

The layout is responsive, with breakpoints at 1100 px and 640 px in `styles.css`.

## Tech stack

| Part | Technology |
|---|---|
| Page | HTML5, CSS3 (no framework, no build step) |
| Payments, browser side | Razorpay Checkout script, vanilla JavaScript (`razorpay-payment.js`) |
| Payments, server side (sample) | Node.js, Express, `razorpay`, `cors`, `dotenv` (`razorpay-server-sample.js`) |

## Project structure

```
connecther/
├── index.html                  # The landing page
├── styles.css                  # Main layout, hero, sections and responsive rules
├── reviews-scroll.css          # Testimonials section styles
├── faq.css                     # FAQ section styles
├── payment.css                 # Payment button styles
├── razorpay-payment.js         # Browser side: Pay buttons open Razorpay Checkout
├── razorpay-server-sample.js   # Sample Express server that creates Razorpay orders
├── hero-bg.png                 # Hero background image
└── landing.png                 # Full-page design preview
```

## Getting started

### View the page only

The page is static. Open `index.html` in a browser, or serve the folder with any static file server.

### Run with the sample payment server

The sample server also serves the static files from the same folder.

1. Install Node.js.
2. In the project folder, install the dependencies named in the sample file:

   ```bash
   npm install express razorpay cors dotenv
   ```

3. Create a `.env` file (never commit it) with these variables:

   | Variable | Purpose |
   |---|---|
   | `RAZORPAY_KEY_ID` | Your Razorpay key ID |
   | `RAZORPAY_KEY_SECRET` | Your Razorpay key secret, kept on the server only |
   | `PORT` | Port for the server (defaults to 3000) |

4. Start the server:

   ```bash
   node razorpay-server-sample.js
   ```

5. Open localhost:3000 in a browser.

## Payments (Razorpay)

How the flow is built:

1. Each Pay button carries its plan name, description and amount in `data-` attributes.
2. `razorpay-payment.js` sends the plan and amount to `POST /create-razorpay-order`.
3. The sample server checks the amount against its own list of allowed plans (Basic 29900, Plus 39900, Premium 49900 paise) and creates the order with Razorpay.
4. The browser opens Razorpay Checkout with the returned order ID and shows the payment ID on success.

Security notes:

- The key secret must live only in server environment variables. Never put it in front-end code or commit it to the repository.
- The server, not the browser, decides the amount, so a changed button amount is rejected.
- The sample does not verify the payment signature on the server after checkout; a production setup needs that step before granting membership.

## Project status

This is a front-end landing page with a sample payment backend. It is not a full product yet:

- There is no member sign-up, login, profiles, matching or messaging behind the page; the buttons link to sections of the same page.
- `index.html` currently loads `razorpay-server-sample.js` (Node.js server code) as a browser script instead of `razorpay-payment.js`, so the Pay buttons are not wired up until that script tag is changed.
- The checkout options refer to an `Image.png` logo that is not in the repository.
- Footer links (Privacy Policy, Terms, Refund Policy, Contact, Support) are placeholders.

## License

No license file has been added to this repository yet.
