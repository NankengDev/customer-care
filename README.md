# Customer Support Agent (PWA)

A chat agent for an online shop. It asks for the order number, looks up tracking,
reports the order's location and status, and decides refund/return/cancel claims
using rules that follow your refund policy. Replies are written in a warm,
apologetic, step-by-step customer-care style.

## Files
index.html (app + settings + decision engine), manifest.webmanifest, sw.js, icons/

## 1. Configure (top of the script in index.html, block "SETTINGS")
- refundPolicyUrl : your real refund-policy page (shown in the header and in every decision)
- shop, agent, currency
- returnWindowDays, lateRefundAfterDays, deliveredWaitDays, refundWithoutReturnUnder,
  returnShippingFee, escalateAbove, nonReturnable : change these to match YOUR policy
- The rules themselves live in the function decide(). Edit it if your policy differs.

## 2. Connect your tracking system
Set trackingApiUrl. The app calls  GET <url>?order=ORD-10001  and expects JSON:
{
  "status": "processing" | "in_transit" | "delivered",
  "carrier": "FastShip", "tracking": "FS884412",
  "location": "Regional Sorting Center, Memphis, TN",
  "eta": "2026-12-14T00:00:00Z",          // estimated delivery
  "deliveredAt": "2026-12-05T00:00:00Z",  // when delivered
  "items": [ { "name": "Headphones", "price": 79.99, "qty": 1, "type": "standard" } ]
}
type can be "perishable", "digital" or "final_sale" (non-returnable). If your API
differs, convert it in CONFIG.mapOrder. Return HTTP 404 for unknown orders.
The API must allow CORS from where you host this app.
Never put secret API keys in this file: anyone can read it. Use a small server-side
proxy that holds the key.

## 3. Hook up real actions
Decisions are logged to the browser (localStorage "claims") and passed to
CONFIG.onDecision(record). Call your back office there to issue the refund, email the
return label, or open a ticket. Until you do, those actions are only simulated.

## 4. Host and install
Same as before: unzip, upload the contents to GitHub Pages / Netlify (HTTPS), open the
link, then Install (Chrome/Edge) or Add to Home Screen (iPhone Safari).
After any edit, bump CACHE_VERSION in sw.js.

## Notes
- Demo mode: with trackingApiUrl empty, only sample orders ORD-10001 to ORD-10007 work.
- Recommended before going live: verify the customer (e.g. email or ZIP on the order)
  before showing order details, since an order number alone can be guessed.
- Style is inspired by large-retailer support; no third-party branding is used.
