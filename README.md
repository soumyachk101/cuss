# ReRail

<div align="center">

**Gasless USDC payouts on Stellar.**
Set up a grant. Send a link. Get paid — zero XLM required.

[![CI](https://img.shields.io/badge/CI-oxlint%20%2B%20build%20%2B%20test-22c55e?logo=github&logoColor=white)](https://github.com/sukrit-89/CUSS/actions/workflows/ci.yml)
[![Vercel](https://img.shields.io/badge/Vercel-Production%20Ready-black?logo=vercel&logoColor=white)](https://vercel.com)
[![Stellar](https://img.shields.io/badge/Stellar-Protocol%2021%2F22-08B5E5?logo=stellar&logoColor=white)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/Soroban-SDK%2026.1-7C3AED?logo=webassembly&logoColor=white)](https://soroban.stellar.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

</div>

---

## What it does

ReRail distributes USDC to a list of recipients without requiring any of them to hold XLM. An organizer deposits funds into native Stellar **Claimable Balances**, generates unique claim links, and shares them. When a recipient opens a link and connects a wallet, ReRail sponsors every prerequisite on their behalf — account creation, USDC trustline, and the claim transaction itself — all via **Fee-Bump Envelopes** paid by a server-side fee payer. An optional Soroban smart contract (`rerail_registry`) mirrors the full campaign lifecycle on-chain for auditability.

---

## System Architecture

```text
┌──────────────────────────────────────────────────────────────┐
│ ORGANIZER FLOW │
│ │
│ Browser ──→ React App ──→ Supabase Auth (Google OAuth) │
│ │ │
│ ├──→ Supabase PostgreSQL (campaigns, etc.) │
│ │ (RLS: organizer_id = auth.uid()) │
│ │ │
│ └──→ Stellar SDK + Stellar Wallets Kit │
│ ├──→ createClaimableBalance (batch) │
│ └──→ Horizon API (submit TX) │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ RECIPIENT FLOW │
│ │
│ Claim Link ──→ React Claim Page (/claim/:token) │
│ │ │
│ ├──→ GET /api/claim/:token/resolve │
│ │ │
│ ├──→ Wallet State Machine (1–5) │
│ │ - Sponsor Account (/api/account) │
│ │ - Enable Trustline (/api/trustline) │
│ │ - Sign Claim Inner TX │
│ │ │
│ └──→ POST /api/claim/:token/execute │
│ (Vercel Serverless + Fee Payer) │
└──────────────────────────────────────────────────────────────┘
```

![System Architecture](docs/diagrams/system-architecture.svg)

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Runtime | Bun | 1.3+ |
| Frontend | React, TypeScript, Vite | 19, ~6.0, 8.1 |
| Styling | Tailwind CSS | v4 |
| State | Zustand | 5.0 |
| Routing | React Router DOM | 7.18 |
| Animation | Motion (Framer) | 12.42 |
| Icons | Lucide React | 1.26 |
| Validation | Zod | 4.4 |
| CSV | PapaParse | 5.5 |
| Wallets | `@creit.tech/stellar-wallets-kit` | 2.5 |
| Stellar SDK | `@stellar/stellar-sdk` | 16.0 |
| DeFi | `@blend-capital/blend-sdk` | 3.3 |
| Auth + DB | Supabase (`@supabase/supabase-js`) | 2.112 |
| Backend | Vercel Serverless Functions | Node.js 22 |
| Contract | Soroban SDK (Rust) | 26.1.1 |
| Linter | oxlint | 1.71 |
| CI | GitHub Actions | — |

---

## Fee-Bump Transaction Architecture

The core gasless mechanism relies on Stellar's **Fee-Bump Transaction** primitive (Protocol 13+). The recipient signs an inner transaction locally; the server wraps it in a fee-bump envelope signed by the fee payer, covering 100% of network fees.

![Fee-Bump Architecture](docs/diagrams/fee-bump-architecture.svg)

**Key properties:**
- **Inner transaction:** Source = recipient wallet, operation = `claimClaimableBalance`
- **Outer envelope:** Fee source = ReRail fee payer, max fee = 1,000 stroops (0.0001 XLM)
- **Non-custodial guarantee:** The fee payer keypair can ONLY sign outer envelopes — it cannot move organizer or recipient funds
- **Validation:** Every endpoint validates the full inner transaction structure before fee-bumping

---

## Claim Flow States

A recipient progresses through up to five states, each handled by a dedicated serverless endpoint:

| # | State | What happens | Endpoint |
|---|---|---|---|
| 1 | **Link opened** | Resolve the claim token against Supabase. Return amount, asset, campaign name, deadline, and current status. | `GET /api/claim/:token/resolve` |
| 2 | **No Stellar account** | Build a sponsored `createAccount` + `changeTrust` transaction. Recipient signs the inner tx; server co-signs and submits. | `POST /api/account/:token/sponsor` |
| 3 | **Account exists, no USDC trustline** | Fee-bump a `changeTrust` inner tx signed by the recipient. | `POST /api/trustline/:token/execute` |
| 4 | **Ready to claim** | Fee-bump a `claimClaimableBalance` inner tx. Supabase marks the recipient as `claimed`. | `POST /api/claim/:token/execute` |
| 5 | **Claimed** | Resolve returns `410` with the claim tx hash so the recipient can verify on-chain. | `GET /api/claim/:token/resolve` |

![Claim State Machine](docs/diagrams/claim-state-machine.svg)

All fee-consuming endpoints use a database-level atomic lock (`begin_claim` / `begin_gasless_op` RPCs) with a capped attempt budget to prevent replay and race conditions.

---

## Campaign Lifecycle

![Campaign Lifecycle](docs/diagrams/campaign-lifecycle.svg)

### Organizer Flow

1. **Create Campaign** — 4-step wizard (details → fund → upload CSV → review)
2. **Fund & Create Claimable Balances** — Organizer signs `createClaimableBalance` batch (max 100/tx) with time predicates
3. **Sync & Activate** — POST `/api/campaign/sync` reconciles balance IDs from Horizon effects, activates campaign
4. **Share Links** — Generate claim URLs (`rerail.app/claim/:token`) with UUID v4 tokens (122 bits entropy)

### Recipient Flow

1. **Open Link** — GET `/claim/:token/resolve` looks up claim metadata
2. **Wallet State Machine** — Client-side polling (2s interval) through 5 states
3. **Sign Inner TX** — Recipient wallet signs `claimClaimableBalance` locally
4. **Fee-Bump & Submit** — POST `/api/claim/execute` wraps, validates, and submits
5. **Success** — Tx confirmed on-chain, Supabase marks `claimed`, returns tx_hash + explorer link

---

## Database Schema

![Database Schema](docs/diagrams/database-schema.svg)

### Core Data Models

#### Campaigns (`public.campaigns`)

| Column | Type | Description |
|---|---|---|
| `id` | uuid (PK) | Primary key |
| `organizer_id` | uuid (FK) | References `auth.users(id)` |
| `name` | text | Campaign name |
| `token` | text | Asset code (default: `USDC`) |
| `issuer` | text | Stellar issuer public key |
| `amount_per_recipient` | text | USDC amount per recipient |
| `total_pool` | text | Total campaign pool |
| `deadline` | timestamptz | Claim deadline |
| `status` | text | `draft` \| `active` \| `completed` \| `expired` |
| `treasury_address` | text | Organizer's Stellar address |
| `registry_contract_id` | text | Soroban contract ID (optional) |
| `registry_campaign_id` | bigint | On-chain campaign ID |

#### Recipients (`public.recipients`)

| Column | Type | Description |
|---|---|---|
| `id` | uuid (PK) | Primary key |
| `campaign_id` | uuid (FK) | References `campaigns(id)` |
| `name` | text | Recipient name |
| `email` | text | Contact email |
| `wallet_address` | text | Stellar wallet address |
| `amount` | text | Claimable amount |
| `claimable_balance_id` | text | 32-byte hex balance ID |
| `claim_link_token` | uuid (UK) | UUID v4 token |
| `claim_token_hash` | text | SHA-256 hash |
| `status` | text | `pending` \| `claiming` \| `claimed` \| `expired` |
| `claim_attempts` | integer | Attempt counter (max 5) |
| `claimed_at` | timestamptz | Claim timestamp |

#### Transactions (`public.transactions`)

| Column | Type | Description |
|---|---|---|
| `id` | uuid (PK) | Primary key |
| `recipient_id` | uuid (FK) | References `recipients(id)` |
| `campaign_id` | uuid (FK) | References `campaigns(id)` |
| `tx_hash` | text | Stellar transaction hash |
| `tx_type` | text | `create_balance` \| `claim` \| `reclaim` \| `sponsor_account` |
| `stellar_response` | jsonb | Full Horizon response |
| `created_at` | timestamptz | Transaction timestamp |

### Atomic Locking RPCs

```sql
-- begin_claim: atomically locks a recipient row for claiming
CREATE OR REPLACE FUNCTION public.begin_claim(p_token uuid)
RETURNS SETOF public.recipients
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
 RETURN QUERY
 UPDATE public.recipients
 SET status = 'claiming',
 claim_attempts = claim_attempts + 1,
 last_claim_attempt_at = now()
 WHERE claim_link_token = p_token
 AND status = 'pending'
 AND claim_attempts < 5
 RETURNING *;
END;
$$;

-- release_claim: returns a locked recipient to pending (on failure)
CREATE OR REPLACE FUNCTION public.release_claim(p_recipient_id uuid)
RETURNS void
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
 UPDATE public.recipients
 SET status = 'pending'
 WHERE id = p_recipient_id
 AND status = 'claiming';
END;
$$;

-- begin_gasless_op: rate-limits fee-spending operations
CREATE OR REPLACE FUNCTION public.begin_gasless_op(p_token uuid, p_kind text)
RETURNS SETOF public.recipients
LANGUAGE plpgsql SECURITY DEFINER AS $$
BEGIN
 RETURN QUERY
 UPDATE public.recipients
 SET claim_attempts = claim_attempts + 1,
 last_claim_attempt_at = now()
 WHERE claim_link_token = p_token
 AND status = 'pending'
 AND claim_attempts < 10
 RETURNING *;
END;
$$;
```

**Security:** These functions are `SECURITY DEFINER` — they run with the privileges of the definer (not the caller), ensuring atomic locking cannot be bypassed by RLS policies.

---

## Security Architecture

![Security Layers](docs/diagrams/security-layers.svg)

ReRail implements a **5-layer defense-in-depth** security model:

### Layer 1: Protocol Security (Stellar Consensus)

- **Claimable Balance Predicates** enforce time-based access control at the protocol level
 - Recipient: `Claimant.predicateBeforeRelativeTime(deadline)` — can only claim before deadline
 - Organizer: `Claimant.predicateNot(Claimant.predicateBeforeRelativeTime(deadline))` — can only reclaim AFTER deadline
 - Consensus-enforced — no code path can bypass
- **Non-custodial fee payer keypair** — can only pay fees, never move funds

### Layer 2: Cryptographic Security

- **Claim tokens:** UUID v4 (122 bits entropy, ~5.3 × 10³⁶ possibilities)
- **Internal tracking:** SHA-256 hash of UUID — database leak cannot reconstruct valid claim URLs
- **Brute-force enumeration:** Cryptographically infeasible
- **Status transitions:** Irreversible on-chain (claimable balance consumed)

### Layer 3: Application Security

- **Inner TX validation:** Every endpoint validates operation count, type, source account, asset, and balance ID
- **IP-based rate limiting:** 30/min (resolve), 10/min (execute)
- **CSV formula injection protection:** Strips `=`, `+`, `-`, `@`, `\t`, `\r` from all parsed fields
- **Bearer auth** on `/sync`: Organizer session required

### Layer 4: Database Security

- **Row Level Security (RLS)** on all tables
 - Organizers can only access their own campaigns (`auth.uid() = organizer_id`)
 - Recipients accessible through campaign ownership
- **Atomic locking RPCs:** `begin_claim()` locks row + increments counter (max 5 attempts)
- **Token burning:** Claim tokens burned on first success — replay structurally impossible

### Layer 5: Secrets Isolation

- **4 isolated keypairs:** Organizer (client), Recipient (client), Fee Payer (server), Registry Admin (server)
- **Fee payer:** Vercel env var, signs outer envelope only, server-side only
- **Service role key:** Supabase env var, atomic RPC invocation, never in client bundle

### Threat Model & Mitigations

| Threat | Mitigation | Layer |
|---|---|---|
| T1: Organizer reclaims before deadline | Protocol-level predicates — consensus enforced | 1 |
| T2: Link guessing / enumeration | UUID v4 entropy + SHA-256 hashing | 2 |
| T3: Fee payer drainage via replay | Atomic locking + attempt budget + token burning | 3, 4 |
| T4: Cross-organizer data access | RLS policies + auth.uid() checks | 4 |
| T5: CSV formula injection | Input sanitization on all string fields | 3 |

---

## API Surface

![API Flow](docs/diagrams/api-flow.svg)

All endpoints are Vercel Serverless Functions under `/api`.

### 1. `GET /api/claim/:token/resolve`

Resolves a claim link token (UUID v4) to recipient & campaign information.

**Public endpoint** — called by the claim page on load.

**Response `200 OK`:**
```json
{
 "name": "Alice Chen",
 "amount": "50.00",
 "asset_code": "USDC",
 "token": "68916417-5ea8-4869-9a38-1c9a14771182",
 "status": "pending",
 "campaign_name": "ETH Global Hackathon Grants",
 "deadline": "2026-09-01T00:00:00Z",
 "balance_id": "00000000a39c812...",
 "wallet_address": "GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5"
}
```

**Response `410 Gone` (Claimed or Expired):**
```json
{
 "error": "Already claimed",
 "status": "claimed",
 "amount": "50.00",
 "asset_code": "USDC",
 "campaign_name": "ETH Global Hackathon Grants",
 "claimed_at": "2026-08-05T14:22:00Z",
 "tx_hash": "a1b2c3d4e5f6..."
}
```

### 2. `POST /api/claim/:token/execute`

Wraps the recipient's signed `claimClaimableBalance` inner transaction in a Stellar Fee-Bump transaction.

**Request Body:**
```json
{
 "signed_inner_tx_xdr": "AAAAAgAAAAB...base64-xdr..."
}
```

**Response `200 OK`:**
```json
{
 "success": true,
 "tx_hash": "8f3a91b2c...",
 "hash": "8f3a91b2c..."
}
```

### 3. `POST /api/trustline/:token/execute`

Fee-bumps a recipient's USDC `changeTrust` transaction.

**Request Body:**
```json
{
 "signed_inner_tx_xdr": "AAAAAgAAAAB...base64-xdr..."
}
```

### 4. `POST /api/account/:token/sponsor`

Two-phase endpoint to activate a brand-new Stellar account and add its USDC trustline with zero XLM required from the recipient.

**Phase 1** (no body): Returns unsigned `beginSponsoringFutureReserves` → `createAccount` → `changeTrust` → `endSponsoringFutureReserves` XDR.

**Phase 2** (`signed_tx_xdr`): Validates the signed tx field-by-field, co-signs, submits.

### 5. `POST /api/campaign/sync`

Syncs on-chain claimable balance IDs from Horizon to database recipients after funding.

**Query Parameters:**
- `txHash`: Stellar transaction hash
- `campaignId`: Campaign UUID

**Headers:**
- `Authorization: Bearer <supabase_access_token>`

---

## Smart Contract: `rerail_registry`

![Fee-Bump Architecture](docs/diagrams/fee-bump-architecture.svg)

A Soroban smart contract (Rust) that mirrors the full campaign lifecycle on-chain for auditability. **Not required for payouts to work** — claimable balances are native Stellar primitives and operate independently.

### Public Methods

| Method | Auth | Description |
|---|---|---|
| `__constructor(admin)` | Deploy | Sets admin address, initializes campaign counter |
| `admin()` | None | Returns admin address |
| `campaign_count()` | None | Returns total campaigns created |
| `create_campaign(organizer, name, asset, default_amount, total_pool, deadline)` | Organizer | Creates campaign in `Draft` status |
| `create_and_register(organizer, name, asset, default_amount, total_pool, deadline, recipients[])` | Organizer | Atomic: create + register up to 20 recipients + activate |
| `register_recipient(organizer, campaign_id, recipient, amount, claim_token_hash)` | Organizer | Registers single recipient |
| `register_recipients(organizer, campaign_id, recipients[])` | Organizer | Batch registers 1–20 recipients |
| `activate_campaign(organizer, campaign_id)` | Organizer | Transitions `Draft` → `Active` |
| `mark_balance_created(caller, campaign_id, recipient, balance_id)` | Organizer/Admin | Records claimable balance creation |
| `record_claim(caller, campaign_id, recipient, tx_hash)` | Organizer/Admin | Records claim, auto-completes if all claimed |
| `expire_campaign(organizer, campaign_id)` | Organizer | Transitions `Active` → `Expired` |
| `get_campaign(campaign_id)` | None | Returns full campaign struct |
| `get_recipient(campaign_id, recipient)` | None | Returns recipient registration record |
| `get_balance_id(campaign_id, recipient)` | None | Returns 32-byte balance hash |
| `has_claim_token(campaign_id, claim_token_hash)` | None | Checks if claim token hash is registered |

### Data Model

```rust
Campaign {
 id: u64,
 organizer: Address,
 name: String,
 asset: Address,
 default_amount: i128,
 total_pool: i128,
 deadline: u64,
 status: Draft | Active | Completed | Expired,
 recipient_count: u32,
 claimed_count: u32,
}

RecipientRecord {
 campaign_id: u64,
 recipient: Address,
 amount: i128,
 claim_token_hash: BytesN<32>,
 status: Pending | Funded | Claimed,
 registered_at: u64,
}
```

### Build & Test

```bash
# Build optimised WASM (release profile: opt-level=z, LTO, panic=abort)
bun run contracts:build

# Run all 21 unit tests
bun run contracts:test
```

---

## Stellar Protocol Primitives

![Fee-Bump Architecture](docs/diagrams/fee-bump-architecture.svg)

ReRail relies directly on first-class Stellar protocol primitives:

| Primitive | Operation Type | ReRail Function |
|---|---|---|
| **Claimable Balance** | `createClaimableBalance` / `claimClaimableBalance` | Lock funds per recipient on-chain with time predicates |
| **Fee-Bump Envelope** | `FeeBumpTransaction` | Wrap recipient's transaction so ReRail pays network gas |
| **Account Sponsorship** | `beginSponsoringFutureReserves` / `createAccount` | Sponsor 1.5 XLM reserve requirements for unfunded wallets |

### Claimable Balances & Predicates

```typescript
Operation.createClaimableBalance({
 asset: USDC_ASSET,
 amount: recipientAmount,
 claimants: [
 // Recipient: allowed to claim before campaign deadline
 new Claimant(
 recipientAddress,
 Claimant.predicateBeforeRelativeTime(deadlineSeconds.toString())
 ),
 // Organizer: allowed to reclaim after deadline
 new Claimant(
 organizerAddress,
 Claimant.predicateNot(
 Claimant.predicateBeforeRelativeTime(deadlineSeconds.toString())
 )
 ),
 ],
});
```

**Protocol Mechanics:**
- Funds are transferred from organizer treasury into an on-chain Claimable Balance entry
- The entry stores a unique 32-byte hex ID (`balance_id`)
- Recipient can execute `Operation.claimClaimableBalance({ balanceId })` anytime before the deadline
- **Batching:** up to `MAX_OPS_PER_TX = 100` `createClaimableBalance` operations per Stellar transaction

### Account & Trustline Sponsorship

```typescript
const sponsorOps = [
 Operation.beginSponsoringFutureReserves({
 sponsoredId: recipientWallet,
 source: feePayerPublicKey,
 }),
 Operation.createAccount({
 destination: recipientWallet,
 startingBalance: '0',
 source: feePayerPublicKey,
 }),
 Operation.changeTrust({
 asset: USDC_ASSET,
 source: recipientWallet,
 }),
 Operation.endSponsoringFutureReserves({
 source: recipientWallet,
 }),
];
```

Both the fee-payer and recipient sign this atomic multi-operation transaction, activating the account and trustline with **0 XLM spent by the recipient**.

### Multi-Wallet Integration

ReRail uses `@creit.tech/stellar-wallets-kit` for wallet abstraction:

**Supported Wallets:** Freighter, Albedo, Hana, xBull, Lobstr, Rabet

```typescript
import { StellarWalletsKit, WalletNetwork, FREIGHTER_ID } from '@creit.tech/stellar-wallets-kit'

const kit = new StellarWalletsKit({
 network: WalletNetwork.TESTNET,
 selectedWalletId: FREIGHTER_ID,
})
```

---

## Read-Only DeFi Integrations

All three are **read-only** and degrade silently to `null` when not configured. The UI hides the corresponding cards.

![System Architecture](docs/diagrams/system-architecture.svg)

| Integration | What it provides | Config var |
|---|---|---|
| **Reflector Oracle** | Live USD price for any asset ticker via Soroban simulation. Used for at-a-glance portfolio valuation. 30s cache. | `VITE_REFLECTOR_ORACLE_CONTRACT_ID` |
| **Blend Protocol** | USDC supply APY from a Blend lending pool. Shows projected yield on unclaimed balances. 60s cache. ReRail never deposits. | `VITE_BLEND_USDC_POOL_ID` |
| **SoroSwap** | XLM → USDC swap quote via the SoroSwap aggregator API. Shown in the funding step. Swap execution is not implemented (testnet has no indexed liquidity). | `VITE_SOROSWAP_API_URL` + `VITE_SOROSWAP_API_KEY` |

---

## Frontend Architecture

### Page Routing

```text
/ → HeroPage (Landing)
/login → LoginPage (Google OAuth)
/claim/:id → ClaimPage (Public, lazy-loaded)
/dashboard → DashboardPage (Protected, lazy-loaded)
/campaigns/new → NewPayoutPage (Protected, lazy-loaded)
/campaigns/:id → CampaignDetailPage (Protected, lazy-loaded)
/settings → SettingsPage (Protected, lazy-loaded)
/docs → DocsPage (Public)
```

Heavy pages are lazy-loaded so the initial bundle stays small. Vite automatically code-splits these into separate chunks.

### State Management (Zustand)

| Store | Purpose | Key State |
|---|---|---|
| `auth.store.ts` | Supabase auth + Google OAuth | User session, initialize |
| `campaign.store.ts` | Campaign CRUD + CSV parsing | Campaigns list, current campaign |
| `wallet.store.ts` | WalletKit session + readiness | Connected wallet, network |
| `toast.store.ts` | Toast notifications | Toast queue |

### Design System

**Liquid Glass Class** (defined once in `src/index.css`):

```css
.liquid-glass {
 background: rgba(255,255,255,0.01);
 background-blend-mode: luminosity;
 backdrop-filter: blur(4px);
 -webkit-backdrop-filter: blur(4px);
 border: none;
 box-shadow: inset 0 1px 1px rgba(255,255,255,0.1);
 position: relative;
 overflow: hidden;
}

.liquid-glass::before {
 content: '';
 position: absolute;
 inset: 0;
 border-radius: inherit;
 padding: 1.4px;
 background: linear-gradient(
 180deg,
 rgba(255,255,255,0.45) 0%,
 rgba(255,255,255,0.15) 20%,
 rgba(255,255,255,0) 40%,
 rgba(255,255,255,0) 60%,
 rgba(255,255,255,0.15) 80%,
 rgba(255,255,255,0.45) 100%
 );
 -webkit-mask: linear-gradient(#fff 0 0) content-box,
 linear-gradient(#fff 0 0);
 -webkit-mask-composite: xor;
 mask-composite: exclude;
 pointer-events: none;
}
```

**Color System:**
- Background (authenticated): `#080808`
- Background (public): Looping video + `bg-black/20` overlay
- Accent: `#22c55e` (success states only)
- Primary CTA: `bg-white text-black rounded-full`
- Secondary CTA: `liquid-glass text-white rounded-full`

**Typography:** Geist (Google Fonts, weights 300/400/500/600/700)

---

## Security

![Security Layers](docs/diagrams/security-layers.svg)

### Non-custodial Guarantee

The fee payer keypair can **only pay fees and sponsor reserves**. It cannot move organizer or recipient funds. This is enforced at two levels:

1. **Code level:** The fee payer is only used in `TransactionBuilder.buildFeeBumpTransaction()` — never in `AccountThreshold` or `Payment` operations
2. **Protocol level:** Even if compromised, the fee payer keypair has no signing authority over recipient accounts

### Claim Token Security

Claim tokens are generated as **UUID v4** strings (122 bits of entropy, ~5.3 × 10³⁶ possibilities). Brute-force guessing is cryptographically infeasible. For internal tracking, tokens are stored as SHA-256 hashes — a database leak cannot reconstruct valid claim URLs.

### Atomic Locking

Every fee-spending endpoint acquires a database-level row lock (`begin_claim` / `begin_gasless_op`) before submitting any transaction:

- **Prevents double-claims** — only one request can hold the lock at a time
- **Limits replay** — attempt counter capped at 5 (claims) or 10 (gasless ops)
- **Auto-release** — counter NOT rolled back on failure, so repeated failures exhaust the budget

### Rate Limiting Matrix

| Endpoint | Limit | Scope | Action on Exceed |
|---|---|---|---|
| `GET /api/claim/:token/resolve` | 30 req/min | IP Address | HTTP 429 Too Many Requests |
| `POST /api/claim/:token/execute` | 10 req/min | IP Address + Attempt Cap (5) | HTTP 429 / HTTP 429 Attempt Limit |
| `POST /api/trustline/:token/execute` | 10 req/min | IP Address + Attempt Cap (5) | HTTP 429 Attempt Limit |
| `POST /api/account/:token/sponsor` | 10 req/min | IP Address + Attempt Cap (5) | HTTP 429 Attempt Limit |

---

## Deployment

### Vercel Configuration

```json
{
 "functions": {
 "api/**/*.ts": {
 "maxDuration": 15
 }
 },
 "rewrites": [
 { "source": "/(.*)", "destination": "/index.html" }
 ],
 "headers": [
 {
 "source": "/api/(.*)",
 "headers": [
 { "key": "Access-Control-Allow-Origin", "value": "*" },
 { "key": "Access-Control-Allow-Methods", "value": "GET, POST, OPTIONS" },
 { "key": "Access-Control-Allow-Headers", "value": "Content-Type, Authorization" }
 ]
 }
 ]
}
```

### Environment Variables

#### Client-side (VITE_ prefix, bundled into browser)

| Variable | Required | Default | Description |
|---|---|---|---|
| `VITE_SUPABASE_URL` | Yes | — | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Yes | — | Supabase public anon key |
| `VITE_NETWORK` | No | `TESTNET` | `TESTNET` or `PUBLIC` |
| `VITE_HORIZON_URL` | No | `https://horizon-testnet.stellar.org` | Horizon endpoint |
| `VITE_SOROBAN_RPC_URL` | No | `https://soroban-testnet.stellar.org` | Soroban RPC endpoint |
| `VITE_NETWORK_PASSPHRASE` | No | `Test SDF Network ; September 2015` | Network passphrase |
| `VITE_USDC_ISSUER` | No | `GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5` | USDC issuer (Circle testnet) |
| `VITE_USDC_ASSET_CODE` | No | `USDC` | Asset code |
| `VITE_CLAIM_LINK_BASE_URL` | No | `window.location.origin` | Base URL for generated claim links |
| `VITE_EXPLORER_TX_BASE_URL` | No | `https://stellar.expert/explorer/testnet/tx` | Explorer link prefix |
| `VITE_RERAIL_REGISTRY_CONTRACT_ID` | No | — | Soroban registry contract ID |
| `VITE_REFLECTOR_ORACLE_CONTRACT_ID` | No | — | Reflector oracle contract for live USD prices |
| `VITE_BLEND_USDC_POOL_ID` | No | — | Blend pool ID for USDC supply APY |
| `VITE_SOROSWAP_API_URL` | No | `https://api.soroswap.finance` | SoroSwap aggregator API |
| `VITE_SOROSWAP_API_KEY` | No | — | SoroSwap API key for quoting |

#### Server-side (Vercel environment variables, never bundled)

| Variable | Required | Description |
|---|---|---|
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_SERVICE_ROLE_KEY` | Yes | Supabase service role secret (bypasses RLS) |
| `FEE_PAYER_SECRET` | Yes | Stellar secret key for the gasless fee sponsor |
| `STELLAR_HORIZON_URL` | No | Horizon endpoint (defaults to testnet) |
| `STELLAR_SOROBAN_RPC_URL` | No | Soroban RPC endpoint (defaults to testnet) |
| `STELLAR_NETWORK_PASSPHRASE` | No | Network passphrase (defaults to testnet) |
| `STELLAR_USDC_ISSUER` | No | USDC issuer (defaults to Circle testnet) |
| `STELLAR_USDC_CODE` | No | Asset code (defaults to `USDC`) |
| `RERAIL_REGISTRY_CONTRACT_ID` | No | Registry contract ID for server-side bookkeeping |
| `REGISTRY_ADMIN_SECRET` | No | Stellar secret for the registry admin keypair |

---

## CI/CD

GitHub Actions runs on every push and PR to `main` (`.github/workflows/ci.yml`):

1. **Lint** — `bun run lint` (oxlint)
2. **Build** — `bun run build` (TypeScript + Vite)
3. **Typecheck API** — `bun run typecheck:api` (serverless functions against `tsconfig.api.json`)

Contract tests (`cargo test`) are included in the local `verify` script but not in CI (no Rust toolchain in the runner by default).

**Local verification:**
```bash
bun run verify # lint + build + typecheck:api + contracts:test
```

---

## Local Development

### Prerequisites

- **Bun** 1.2+ (or Node.js 20+)
- **Rust** toolchain with `wasm32-unknown-unknown` target (for contract builds)
- **Stellar CLI** (`stellar`) for contract deployment
- **Freighter** browser extension

### Setup

```bash
git clone https://github.com/sukrit-89/CUSS.git rerail
cd rerail
bun install
cp .env.example .env.local
```

Edit `.env.local` with your Supabase project URL and anon key at minimum.

### Run

```bash
bun run dev
```

Open `http://localhost:5173`. The Vite dev server proxies nothing — serverless functions only run in Vercel or with `vercel dev`.

---

## Testnet USDC

### Official testnet USDC issuer

```typescript
import { Asset } from '@stellar/stellar-sdk'

export const TESTNET_USDC = new Asset(
 'USDC',
 'GBBD47IF6LWK7P7MDEVSCWR7DPUWV3NY3DTQEVFL4NAT4AQH3ZLLFLA5'
)
```

This is the de facto standard — 23,000+ trustlines, 1.5M+ transactions on testnet. Used by Stellar Docs, Trustless Work, and the broader ecosystem.

### Getting testnet USDC (for testing)

**Option 1 — Circle faucet (easiest):**
Go to Circle's USDC testnet faucet → select "Stellar" → paste wallet address → receive instantly.

**Option 2 — Path payment (what SoroSwap does internally):**
XLM (native) → USDC via Stellar testnet DEX path payment. SoroSwap wraps this.

**Mainnet migration = swap four env vars. Zero code changes.**

---

## Key Management & Secrets

| Key | Location | Scope | Permissions |
|---|---|---|---|
| Organizer Private Key | Browser Wallet (Freighter) | Client | Signs campaign creation & funding TXs |
| Recipient Private Key | Browser Wallet (Freighter) | Client | Signs claim inner TXs |
| Fee Payer Secret (`FEE_PAYER_SECRET`) | Vercel Environment Variable | Server-side API only | Signs outer Fee-Bump envelopes |
| Supabase Anon Key (`VITE_SUPABASE_ANON_KEY`) | Client Bundle | Public | RLS-restricted public database access |
| Supabase Service Role Key (`SUPABASE_SERVICE_ROLE_KEY`) | Vercel Environment Variable | Server-side API only | Atomic attempt checks & RPC invocation |
| Registry Admin Secret (`REGISTRY_ADMIN_SECRET`) | Vercel Environment Variable | Server-side API only | Records balance creation and claims on-chain |

---

## Roadmap

### Phase 1: Foundation (Complete)
- [x] Vite + React + TS + Tailwind scaffold
- [x] Liquid Glass design system
- [x] Stellar Wallets Kit integration
- [x] Supabase schema + RLS + Google OAuth
- [x] Soroban contract (`rerail_registry`)
- [x] Horizon API service wrapper
- [x] SoroSwap SDK — fetch quote

### Phase 2: Organizer Flow (Complete)
- [x] Landing page
- [x] Auth page (Google OAuth, video background)
- [x] Dashboard page (stats row + campaign grid)
- [x] Campaign creation wizard (4 steps)
- [x] Balance sync — POST `/api/campaign/sync`

### Phase 3: Recipient Claim Flow (Complete)
- [x] Claim page routing + pre-state checks
- [x] State 1 — no Freighter → inline install guide
- [x] State 2 — no account → account creation guide
- [x] State 3 — no trustline → fee-bumped changeTrust
- [x] State 4 + success screen — tx hash + Stellar Explorer link
- [x] Mobile detection + fallback screen

### Phase 4: DeFi Layer + Polish (Complete)
- [x] Reflector Oracle integration — live prices
- [x] Campaign detail page (header + stats + filter row + recipient table)
- [x] Blend APY read-only display
- [x] Export CSV (recipient report)

### Next Phase

1. **Multi-Asset Support** — Extend beyond USDC to support any Stellar asset (EURC, yXLM, custom tokens)
2. **Mobile-Optimised Claim Experience** — Touch-optimised layouts, deeper Freighter mobile integration
3. **Real-Time Claim Notifications** — Supabase Realtime subscriptions on the `recipients` table
4. **Mainnet Deployment & Auditing** — Security audit of `rerail_registry` contract, production fee payer funding
5. **SoroSwap Swap Execution** — One-click XLM → USDC conversion in campaign funding step
6. **Batch Reclaim for Expired Campaigns** — Reclaim all unclaimed balances in one transaction after deadline

---

## License

MIT. See [LICENSE](./LICENSE).

---

<div align="center">
Built on Stellar.
</div>
