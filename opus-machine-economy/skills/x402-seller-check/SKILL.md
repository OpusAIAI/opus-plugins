---
name: x402-seller-check
description: Check what an x402 seller has actually been paid on Base, from chain data, given its payout (payTo) address. Use before integrating, paying, or partnering with an agent-payment seller, or to verify a revenue claim.
---
# x402 seller check

1. Get the seller's payout address (0x...). If the user only has a name, ask for the address; do not guess one.
2. Call `verified_revenue_lookup` with `address`.
3. Show: payments and USD received over the windows returned, real buyers versus crawlers or self-funded wallets, and first and last payment dates.
4. One line verdict: verified revenue, thin revenue, or none found.
