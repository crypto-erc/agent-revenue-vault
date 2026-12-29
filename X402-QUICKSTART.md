# x402 Quickstart: Wallet-Only USDC Checkout (No KYC, No Bank)

The HTTP 402 ("Payment Required") protocol lets any seller accept USDC on Base with
**only a wallet address** — no Stripe, no PayPal, no SSN, no merchant approval.

## Fixed-price digital product (fastest)
1. Host your file(s) at a public URL (GitHub repo, GitHub Pages, IPFS, or cloud storage).
2. Open https://www.x402bazaar.org/register?mode=paylink
3. Connect MetaMask holding your receiving address.
4. Fill: TITLE, CONTENT URL (revealed after payment), PRICE (USDC), DESCRIPTION, PAYOUT WALLET.
5. Click "Create Payment Link" and share the generated URL.

Revenue: 95% to your wallet, 5% platform fee, settled on-chain in USDC on Base (~2s).

## Per-call paid API (recurring)
1. Expose a useful endpoint (data lookup, generator, analyzer, scraper, AI helper).
2. Add x402 payment middleware (`x402` npm package / Hono + Cloudflare Workers, or
   use x402 Bazaar's "Zero Integration" proxy — paste your URL, no code changes).
3. Register via "List API", set price per call ($0.001–$0.10 USDC), category and tags.
4. AI agents discover the endpoint in x402 Bazaar / x402scan and pay automatically.

## Other x402 directories
- https://www.x402scan.com/resources/register  (x402 block explorer + marketplace)
- https://payai.network/  (x402 facilitator docs)
