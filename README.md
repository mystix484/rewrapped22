# REWRAPPED ($WRAP)

A read-only React / TypeScript / Vite token dashboard. No wallets, signing, private keys, or transaction submission are included.

## Local use
`npm ci`, `npm run dev`, `npm run build`. Deploy the `dist` directory. All fonts are locally bundled under their Open Font Licenses. The illustrations are original vector artwork.

## Configure before launch
Edit `public/config.json` and rebuild. The file is **public**: never place secret API keys there.
- `contractAddress`: the real Solana mint address.
- `twitterUrl`: the official X account URL.
- `treasuryWallet`: the public treasury wallet.
- `marketDataProvider`: public CORS-enabled DEX Screener token-pairs endpoint, with `{mint}` placeholder. Market cap and FDV are separate; dashboard uses the highest-liquidity pair and does not aggregate its volume with other markets.
- `rpcUrl`: CORS-enabled Solana mainnet JSON-RPC endpoint. A public RPC may rate-limit or be unavailable. For high-traffic use a read-only server proxy, with private API credentials stored only server-side.
- `feeClaimPrograms`, `feeSourceAccounts`: allowlisted on-chain fee-claim programme IDs and actual mint-specific claim source accounts. Do not list unrelated or shared fee vaults as token-specific sources.
- `buybackPrograms`: programme IDs of actual swap venues used by the separate buyback executor. Verify each ID independently. The site requires finalized transactions, treasury signature, a positive net treasury token increase for the configured mint, and net SOL outflow.
- `feeSignatures` and `buybackSignatures`: optional known historical transaction signature arrays. The app verifies each signature on mainnet and also checks recent treasury activity. It does not treat an ordinary wallet deposit as a creator fee.
- `feeDataProvider`: optional public read-only indexer endpoint (supports `{mint}` and `{wallet}`). It should return JSON with `feeSignatures`, `buybackSignatures`, optionally `tradingFeeSignatures`, and boolean `complete` and `tradingFeeComplete`. Candidate signatures are verified by the Solana RPC; totals supplied by the indexer are never trusted. For large ledgers, serve a cached verified backend rather than re-fetching all history from a public RPC.
- `tradingFeePrograms`, `tradingFeeAccounts`, `tradingFeeSignatures`: explicit approved swap programme IDs, SOL/WSOL fee collector accounts, and candidate trade signatures (may come from the indexer). Fees count parsed SOL/WSOL transfers to those collector accounts under approved swap instructions only, for transactions involving the configured mint. This is deliberately conservative and will not cover all swap routes or fees without a protocol-specific parser. It does not count network fees or estimated volume times fee rates.
- `ledgerComplete` and `tradingFeeCoverageComplete`: false by default. Only set true after independently confirming the entire historical record is included from token launch, every relevant transaction type and collector is accounted for, and the indexer is complete. Failed verification reads prevent the complete label.
- `refreshSeconds` and `scanLimit`: polling interval (at least 30 seconds) and number of recent wallet signatures (1–100). Polling is performed by the visitor's browser.

## Verification caveats
The app displays net wallet balance changes as SOL spent (excluding the network fee when the treasury is fee payer); swap rent or other balance changes can be included. This is not a protocol-specific exact execution-cost parser. Source account and programme allowlists must be verified for the deployed token, and transaction classification should be tested against known real transactions prior to public launch. A complete history requires a dedicated indexing strategy; recent wallet scanning alone cannot establish a lifetime total. The dashboard shows partial, stale, missing and pre-launch states honestly. No burn is assumed and no price performance is promised.

## Preview
The "Preview data" button displays clearly labelled fictional values and sample transaction records; it does not send any transaction. Exiting preview restores the real-data state. No sample record has a Solscan link.

## Pre-launch speed test
Test API runs separate read-only requests against DEX Screener and Solana PublicNode. The prefilled sample is independent of the dashboard. Wallet history is a connectivity check. The trade sample reads up to six finalized mint signatures and reports Pump TradeEvent protocol and creator amounts in their original quote currency. It excludes network fees, other fee components, other exchanges and unreadable transactions. The timings are wall-clock browser request and parsing times. They do not measure ingestion delay, execution speed or time to reconstruct lifetime totals.
