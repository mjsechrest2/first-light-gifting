# First Light Gifting — Ocean City, MD Storefront

Static, zero-backend storefront website for **First Light Gifting (by Gaya)** — boutique coastal gift baskets ($79.99–$99.99) hand-delivered across Ocean City, West Ocean City, Ocean Pines, Berlin, and Fenwick Island.

## What's Inside
- `index.html` — Complete self-contained storefront (signature 6-basket grid, Unwrapped vs. Heat-Shrink Dome Wrap toggle, 5-step custom basket builder with live enclosure card preview, Ocean City delivery-zone & Sunday condo check-in scheduler, slide-over cart with itemized 6% Maryland sales tax excluding gift card face value, promo code `FIRSTLIGHT10`, B2B inquiry modal, and FAQ accordion).
- `assets/logo.svg` — Standalone scalable vector brand seal for favicons, hangtags, stickers, and social avatars.
- `BUSINESS_BLUEPRINT.md` — Full market, Maryland/Worcester County compliance, sourcing cost/unit economics, and 90-day Ocean City launch plan.
- `.nojekyll` — Tells GitHub Pages to serve the static site directly without Jekyll processing.

## Quick Deploy to GitHub Pages
1. Create a new public repository on GitHub (e.g., `first-light-gifting`).
2. Upload `index.html`, `.nojekyll`, `README.md`, `BUSINESS_BLUEPRINT.md`, and the `assets/` folder.
3. Go to **Settings → Pages → Build and deployment**.
4. Set **Source** to `Deploy from a branch`, **Branch** to `main` / `/ (root)`, and click **Save**.
5. Your site will go live at `https://<your-username>.github.io/first-light-gifting/`.

> **Note on scaling:** GitHub Pages works cleanly for soft launching and prototyping (1 GB site / 100 GB monthly soft bandwidth). When order volume scales, push the exact same repo to **Cloudflare Pages (Free)** for unlimited static bandwidth and commercial-use peace of mind.

## Connecting Live Payments & Order Intake (No Backend Fees)
- **Stripe Payment Links** (`$0/mo`, `2.9% + $0.30` per US card): Create links for the `$79.99`, `$89.99`, and `$99.99` tiers in your Stripe Dashboard and attach them to the checkout step.
- **Formspree Free** (`$0/mo`, `50 submissions/mo`): Point the order request and B2B partner forms at your Formspree endpoint URL so every order emails Gaya immediately with delivery window and condo unit details.

## Swapping in Real Basket Photos
When you shoot Gaya's morning-light unwrapped and heat-shrink wrapped basket photos:
1. Export compressed WebP/JPEG files into `assets/photos/`.
2. Replace `basketSVG(p, state.wrapped)` inside `renderGrid()` in `index.html` with `<img src="${state.wrapped ? p.wrappedImg : p.img}" alt="${p.name}" class="w-full h-full object-cover" />`.

## Before Taking Your First Wine Order
Verify licensing directly with the **Worcester County Board of License Commissioners** (`410-632-1908, Option #6`) — Maryland does **not** have a statewide Gift Basket Permit, and Title 33 (Worcester County) does not currently list one. Until licensed, keep default baskets **Zero-Proof** (`<0.5% ABV`) or swap for a local winery tasting voucher (**Windmill Creek Winery**, Berlin, MD).
