# Wave 5 Submission Form — Draft Content

Character limits:
- **Updates in this Wave**: max 3,000 characters
- **7th Wave Milestone**: ~1,000 characters (matching 6th Wave length)

---

## Updates in this Wave

> Paste this into the "Updates in this Wave" field (max 3,000 chars)

Live demo: https://privadex.vercel.app/

This wave addressed both jury recommendations and hardened the protocol from 10 to 16 deployed Leo contracts with full frontend integration.

**LP Fee Distribution (Jury Recommendation #1)**
Built a fee tracking pipeline across contracts and frontend. When a user adds liquidity, the on-chain `add_liquidity` transition verifies `reserve_a_snapshot`, `reserve_b_snapshot`, and `total_shares_snapshot` against live state in the finalize block before minting `LPPosition` records. The frontend records the USD deposit value at execution time. On subsequent visits, earned fees are computed as `currentPositionValue - totalDeposited` using live reserves from `fetchPoolReserves()`. Displayed per-position in Pool and Portfolio pages. The 0.3% swap fee stays in pool reserves under x*y=k constant-product math, so LP shares appreciate with every trade.

**Dark Pool Expansion to 4 Pairs (Jury Recommendation #2)**
Wrote and deployed 3 new dark pool contracts in Leo 4.0 syntax (`fn` + inline `final {}` blocks): `privadex_darkpool_btcx_v1` (BTCx/USDCx), `privadex_darkpool_ethx_v1` (ETHx/USDCx), `privadex_darkpool_btcx_ethx_v1` (BTCx/ETHx). Each contract escrows tokens via `token_registry.aleo::transfer_private_to_public`, batches orders into 120-block epochs, and settles at AMM mid-price. Added `assert_pool_snapshot()` public function to all 5 non-ALEO AMM contracts so dark pools can verify oracle prices via cross-program snapshot verification. Frontend blind router now evaluates the dark pool venue for all 4 pairs with a dynamic pair selector UI.

**AMM Contract Upgrades (Leo 4.0 Migration)**
Migrated 5 AMM contracts from Leo 3.5 to Leo 4.0 syntax: `async transition` → `fn`, `async function` → inline `final {}` blocks, `.await()` → `.run()`, `Future` → `Final`, `token.aleo/Type` → `token.aleo::Type`. Deployed via `leo deploy --yes` with consensus version V14 compatibility. All 6 AMM pools now include `cumulative_volume_a/b`, `cumulative_fee_a/b`, and `last_swap_block` on-chain mappings for real-time analytics.

**Remove Liquidity**
Wired the Remove button to the `removeLiquidity` hook calling `remove_liquidity(lp_in, reserve_a_snapshot, reserve_b_snapshot, total_shares_snapshot, min_amount_a, min_amount_b)` with 2% slippage protection. New modal with percent slider (25/50/75/100%), real-time output preview, and auto-refetch after success.

**Production Hardening**
Stripped `console.log/debug/info` from production bundle via esbuild `pure` to prevent leaking record plaintexts and merkle proofs. Removed all mock data fallbacks — UI shows explicit empty states. Network env-configurable (`VITE_NETWORK=testnet|mainnet`). Build runs full TypeScript typecheck before deploy.

**16 deployed programs:** 6 AMM pools + 4 dark pools + orderbook + token wrapper + 2 shared infrastructure (token_registry, USDCx stablecoin).

---

## 6th Wave Milestone (already filled — reference only)

> This field is already filled in the form. Shown here for context when writing Wave 7.

After the hackathon, Veiled Markets will focus on mainnet readiness. This includes a comprehensive security audit of all four contracts, optimizing gas costs for cross-program calls, and implementing proper rate limiting and monitoring infrastructure. We plan to integrate additional Aleo wallets beyond Shield, build an SDK for third-party market creation, and explore cross-chain oracle integration for automated market resolution of real-world events. The governance system will be fully activated with community-elected resolver committees and protocol parameter voting. Long-term, we aim to become the primary privacy-preserving prediction market on Aleo with institutional-grade liquidity and compliance tooling.

---

## 7th Wave Milestone

> Paste this into the "7th Wave" field (max ~1,000 chars)

Following mainnet readiness in Wave 6, Wave 7 targets the public mainnet launch and ecosystem expansion. Priorities: (1) execute the mainnet deployment with a phased liquidity bootstrap program and LP incentive emissions to seed all 6 AMM pools and 4 dark pools; (2) launch an institutional gateway featuring KYC-gated deposit flows, compliance reporting hooks, and fiat on/off ramps via USDCx; (3) ship a mobile-first progressive web app with full swap, LP, and dark pool intent submission parity with the desktop client; (4) integrate additional execution venues including a perpetuals module using existing reserve snapshot patterns, and a shielded limit-order aggregator; (5) expand beyond Aleo via a cross-chain messaging bridge for shielded ALEO-EVM stablecoin swaps; (6) open a public bug bounty program with tiered rewards tied to TVL, and publish quarterly transparency reports covering volume, fees, and governance activity.

---

## How to use this file

1. Copy the **Updates in this Wave** section into the form field
2. Leave **6th Wave Milestone** as is (already filled)
3. Copy the **7th Wave Milestone** section into the 7th Wave field
4. Product Category: `prediction market` (already filled)
5. Click **Submit the product**
