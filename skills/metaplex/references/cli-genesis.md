# Genesis CLI Reference

Commands for creating and managing token launches (TGEs) via the `mplx` CLI.

> **Prerequisites**: CLI must be configured (RPC, keypair, funded wallet). If not yet verified this session, see `./cli-initial-setup.md`.
> **Concepts**: For lifecycle, fees, condition objects, and end behaviors, see `./concepts.md` Genesis section.

---

## Lifecycle

**Low-level** (manual on-chain setup):

```text
create → bucket add-* → finalize → deposit → transition → graduation → claim → revoke
```

**Launch API** (recommended — handles everything in one command):

```text
Launchpool:     launch create  →  deposit window (48h)  →  Raydium graduation  →  claim
Bonding Curve:  launch create  →  swap (buy/sell)  →  sell-out  →  auto-graduation to Raydium CPMM
```

---

## Commands

### Launch API (Recommended)

Two launch types: **launchpool** (default, fully configurable, 48h deposit) and **bonding-curve** (instant bonding curve).

```bash
# Launchpool (all-in-one, default)
mplx genesis launch create --name <NAME> --symbol <SYMBOL> \
  --image <IRYS_URL> --tokenAllocation <AMOUNT> --depositStartTime <ISO_DATE_OR_UNIX_TS> \
  --raiseGoal <WHOLE_UNITS> --raydiumLiquidityBps <BPS> --fundsRecipient <ADDR>

# Bonding curve launch (instant, no deposit window)
mplx genesis launch create --launchType bonding-curve --name <NAME> --symbol <SYMBOL> \
  --image <IRYS_URL>

# Bonding curve with creator fee and first buy
mplx genesis launch create --launchType bonding-curve --name <NAME> --symbol <SYMBOL> \
  --image <IRYS_URL> --creatorFeeWallet <ADDR> --firstBuyAmount <SOL_AMOUNT>

# Register an existing genesis account on the platform
mplx genesis launch register <GENESIS_ACCOUNT> --launchConfig <PATH_TO_JSON>
```

### Low-Level Commands

```bash
# Create Genesis account
mplx genesis create --name <NAME> --symbol <SYMBOL> --totalSupply <AMOUNT>
mplx genesis create --name <NAME> --symbol <SYMBOL> --totalSupply <AMOUNT> --uri <URI> --decimals <N>

# Fetch
mplx genesis fetch <GENESIS>

# Add buckets (before finalize). Launch pool and presale need --endBehavior totalling 10000.
mplx genesis bucket add-unlocked <GENESIS> --recipient <ADDR> --claimStart <UNIX_TS>
mplx genesis bucket add-launch-pool <GENESIS> --allocation <AMOUNT> \
  --depositStart <UNIX_TS> --depositEnd <UNIX_TS> --claimStart <UNIX_TS> --claimEnd <UNIX_TS> \
  --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000"
mplx genesis bucket add-presale <GENESIS> --allocation <AMOUNT> --quoteCap <AMOUNT> \
  --depositStart <UNIX_TS> --depositEnd <UNIX_TS> --claimStart <UNIX_TS> --bucketIndex <N> \
  --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000"
mplx genesis bucket fetch <GENESIS> --bucketIndex <N> --type <TYPE>

# Fix the behaviors of an existing launch pool or presale bucket (before finalize; replaces all of them)
mplx genesis bucket set-behaviors <GENESIS> --bucket <BUCKET_ADDR> --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000"

# Finalize (irreversible)
mplx genesis finalize <GENESIS>

# Launch pool operations
mplx genesis deposit <GENESIS> --amount <AMOUNT>
mplx genesis withdraw <GENESIS> --amount <AMOUNT>
mplx genesis transition <GENESIS> --bucketIndex <N>
mplx genesis claim <GENESIS>

# Presale operations
mplx genesis presale deposit <GENESIS> --amount <AMOUNT>
mplx genesis presale claim <GENESIS>

# Unlocked bucket
mplx genesis claim-unlocked <GENESIS>

# Revoke authorities (irreversible)
mplx genesis revoke <GENESIS> --revokeMint
mplx genesis revoke <GENESIS> --revokeFreeze
mplx genesis revoke <GENESIS> --revokeMint --revokeFreeze
```

---

## Command Details

### `mplx genesis launch create`

All-in-one command: creates the token, sets up the genesis account with a launch pool, optionally adds locked (vesting) allocations, signs and sends transactions, then registers the launch on the Metaplex platform. Returns a public launch page link.

**Launch types:**
- **`launchpool`** (default): Total supply 1B, 48-hour deposit period, fully configurable allocations. Requires `--tokenAllocation`, `--raiseGoal`, `--raydiumLiquidityBps`, `--fundsRecipient`.
- **`bonding-curve`**: Instant bonding curve (constant product AMM). No deposit window — trading starts immediately. Optional creator fees and first buy. Only needs `--name`, `--symbol`, `--image`.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--launchType` | - | No | `launchpool` | `launchpool` or `bonding-curve` |
| `--name` | `-n` | Yes | - | Token name (1-32 characters) |
| `--symbol` | `-s` | Yes | - | Token symbol (1-10 characters) |
| `--image` | - | Yes | - | Token image URL (must be `https://gateway.irys.xyz/...`) |
| `--depositStartTime` | - | Launchpool only | - | ISO date string or unix timestamp. 48h deposit window. Not used for bonding-curve. |
| `--tokenAllocation` | - | Launchpool only | - | Launch pool token allocation (portion of 1B total supply) |
| `--raiseGoal` | - | Launchpool only | - | Minimum quote tokens to raise, in **whole units** (e.g., `200` = 200 SOL) |
| `--raydiumLiquidityBps` | - | Launchpool only | - | Basis points for Raydium LP (2000-10000, i.e., 20%-100%) |
| `--fundsRecipient` | - | Launchpool only | - | Wallet receiving the unlocked portion of raised funds |
| `--creatorFeeWallet` | - | No (bonding-curve only) | Launching wallet | Wallet to receive creator fees from swaps |
| `--firstBuyAmount` | - | No (bonding-curve only) | - | SOL amount for fee-free initial purchase at launch |
| `--agentAsset` | - | No | - | **Retired — don't use.** Launches on behalf of an agent. Agent-token launches are no longer offered. |
| `--agentSetToken` | - | No | `false` | **Retired — don't use.** Links the launched token to the agent. |
| `--description` | - | No | - | Token description (max 250 characters) |
| `--website` | - | No | - | Project website URL |
| `--twitter` | - | No | - | Project Twitter URL |
| `--telegram` | - | No | - | Project Telegram URL |
| `--creatorWallet` | - | No | - | Override the launch owner wallet for registration (public key) |
| `--twitterVerificationToken` | - | No | - | Twitter verification token for verified badge on the launch page |
| `--lockedAllocations` | - | No (launchpool only) | - | Path to JSON file with locked allocation configs (Streamflow vesting) |
| `--quoteMint` | - | No | `SOL` | `SOL`, `USDC`, or a mint address |
| `--network` | - | No | auto-detected | `solana-mainnet` or `solana-devnet` |
| `--apiUrl` | - | No | `https://api.metaplex.com` | Genesis API base URL |

**Output**: Genesis account address, mint address, launch ID, launch link, token ID, transaction signatures.

**Locked Allocations JSON** (`--lockedAllocations` file format):
```json
[
  {
    "name": "Team",
    "recipient": "<ADDRESS>",
    "tokenAmount": 100000000,
    "vestingStartTime": "2026-04-05T00:00:00Z",
    "vestingDuration": { "value": 1, "unit": "YEAR" },
    "unlockSchedule": "MONTH",
    "cliff": {
      "duration": { "value": 3, "unit": "MONTH" },
      "unlockAmount": 10000000
    }
  }
]
```

TimeUnit values: `SECOND`, `MINUTE`, `HOUR`, `DAY`, `WEEK`, `TWO_WEEKS`, `MONTH`, `QUARTER`, `YEAR`.

### `mplx genesis launch register <GENESIS_ACCOUNT>`

Registers an existing genesis account (created via low-level commands or SDK) with the Metaplex platform to get a public launch page.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--launchConfig` | - | Yes | - | Path to JSON file with launch configuration |
| `--creatorWallet` | - | No | - | Override the launch owner wallet for registration (public key) |
| `--twitterVerificationToken` | - | No | - | Twitter verification token for verified badge on the launch page |
| `--network` | - | No | auto-detected | `solana-mainnet` or `solana-devnet` |
| `--apiUrl` | - | No | `https://api.metaplex.com` | Genesis API base URL |

**Launch Config JSON** — launchpool example (`--launchConfig` file format):
```json
{
  "wallet": "<ADDRESS>",
  "token": {
    "name": "My Token",
    "symbol": "MTK",
    "image": "https://gateway.irys.xyz/...",
    "description": "Optional description",
    "externalLinks": {
      "website": "https://...",
      "twitter": "https://...",
      "telegram": "https://..."
    }
  },
  "launchType": "launchpool",
  "launch": {
    "launchpool": {
      "tokenAllocation": 500000000,
      "depositStartTime": "<FUTURE_ISO_DATE>",
      "raiseGoal": 200,
      "raydiumLiquidityBps": 5000,
      "fundsRecipient": "<ADDRESS>"
    },
    "lockedAllocations": []
  },
  "network": "solana-mainnet",
  "quoteMint": "SOL"
}
```

**Launch Config JSON** — bonding curve example:

```json
{
  "wallet": "<ADDRESS>",
  "token": {
    "name": "My Token",
    "symbol": "MTK",
    "image": "https://gateway.irys.xyz/..."
  },
  "launchType": "bondingCurve",
  "launch": {
    "creatorFeeWallet": "<FEE_WALLET_ADDRESS>",
    "firstBuyAmount": 0.1
  },
  "network": "solana-mainnet",
  "quoteMint": "SOL"
}
```

**Output**: Launch ID, launch link, token ID, mint address.

---

### `mplx genesis create`

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--name` | `-n` | Yes | - | Token name |
| `--symbol` | `-s` | Yes | - | Token symbol (e.g., MTK) |
| `--totalSupply` | - | Yes | - | Total supply in base units |
| `--uri` | `-u` | No | `""` | Metadata JSON URI |
| `--decimals` | `-d` | No | `9` | Token decimals |
| `--quoteMint` | - | No | Wrapped SOL | Quote token mint address |
| `--fundingMode` | - | No | `new-mint` | `new-mint` or `transfer` (use existing mint) |
| `--baseMint` | - | No | - | Existing mint address (required when `fundingMode=transfer`) |
| `--genesisIndex` | - | No | `0` | Index for multiple launches on same mint |

All amounts are in **base units**. With 9 decimals: 1M tokens = `1000000000000000`.

### `mplx genesis bucket add-launch-pool <GENESIS>`

Pro-rata allocation: users deposit SOL, receive tokens proportionally. Internally sends up to 3 transactions: (1) base bucket creation, (2) optional extensions, (3) end behaviors.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--allocation` | `-a` | Yes | - | Token allocation for this bucket (base units) |
| `--depositStart` | - | Yes | - | Unix timestamp (seconds) |
| `--depositEnd` | - | Yes | - | Unix timestamp (seconds) |
| `--claimStart` | - | Yes | - | Unix timestamp (seconds) |
| `--claimEnd` | - | Yes | - | Unix timestamp (seconds) |
| `--bucketIndex` | `-b` | No | `0` | Bucket index |
| `--endBehavior` | - | Yes | - | Where raised quote tokens go: `<bucketAddress>:<percentageBps>` (repeatable, 10000 = 100%, each value 1–10000). **Must total exactly 10000** |
| `--minimumDeposit` | - | No | - | Min deposit per transaction (base units) |
| `--depositLimit` | - | No | - | Max deposit per user (base units) |
| `--minimumQuoteTokenThreshold` | - | No | - | Min total deposits for bucket to succeed (quote token base units). **Requires `--failureReallocation`** |
| `--failureReallocation` | - | With threshold | - | Where base tokens go if the raise fails: `<bucketAddress>:<percentageBps>` (repeatable, each value 1–10000). **Must total exactly 10000**. Required with `--minimumQuoteTokenThreshold` |
| `--depositPenalty` | - | No | - | JSON: `{"slopeBps":0,"interceptBps":200,"maxBps":200,"startTime":0,"endTime":0}` |
| `--withdrawPenalty` | - | No | - | Same JSON format as depositPenalty |
| `--bonusSchedule` | - | No | - | Same JSON format as depositPenalty |
| `--claimSchedule` | - | No | - | JSON: `{"startTime":0,"endTime":0,"period":0,"cliffTime":0,"cliffAmountBps":0}` |
| `--allowlist` | - | No | - | JSON: `{"merkleTreeHeight":10,"merkleRoot":"<hex>","endTime":0,"quoteCap":0}` |

### `mplx genesis bucket add-presale <GENESIS>`

Fixed-price allocation: price = quoteCap / allocation.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--allocation` | `-a` | Yes | - | Token allocation (base units) |
| `--quoteCap` | - | Yes | - | Total quote tokens accepted (determines price) |
| `--depositStart` | - | Yes | - | Unix timestamp |
| `--depositEnd` | - | Yes | - | Unix timestamp |
| `--claimStart` | - | Yes | - | Unix timestamp |
| `--bucketIndex` | `-b` | Yes | - | Bucket index |
| `--endBehavior` | - | Yes | - | Where raised quote tokens go: `<bucketAddress>:<percentageBps>` (repeatable, 10000 = 100%, each value 1–10000). **Must total exactly 10000** |
| `--claimEnd` | - | No | Year 2100 | Unix timestamp |
| `--minimumDeposit` | - | No | - | Min deposit per transaction |
| `--depositLimit` | - | No | - | Max deposit per user |

### `mplx genesis bucket set-behaviors <GENESIS>`

Sets the behaviors of an existing launch pool or presale bucket, before `finalize` only. Use it when `add-launch-pool` / `add-presale` created the bucket but failed to set its behaviors, or when they are wrong. It **replaces all** behaviors on the bucket, so pass the full set.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--bucket` | - | Yes | - | Address of the launch pool or presale bucket (not its index) |
| `--endBehavior` | - | Yes | - | Same format and rules as `add-launch-pool`. **Must total exactly 10000** |
| `--failureReallocation` | - | If the bucket has a threshold | - | Same format and rules as `add-launch-pool`. **Must total exactly 10000** |

### `mplx genesis bucket add-unlocked <GENESIS>`

Treasury/team allocation. No deposits — tokens go directly to recipient.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--recipient` | - | Yes | - | Address that can claim tokens |
| `--claimStart` | - | Yes | - | Unix timestamp |
| `--allocation` | `-a` | No | `0` | Token allocation (base units) |
| `--bucketIndex` | `-b` | No | `0` | Bucket index |
| `--claimEnd` | - | No | Year 2100 | Unix timestamp |

### `mplx genesis swap <GENESIS>`

Swap on a Genesis bonding curve. Buy tokens with quote tokens (e.g. SOL) or sell tokens back. The bonding curve uses a constant-product formula for pricing. Auto-wraps SOL to WSOL when buying with native SOL.

Use `--info` to display curve status and price quotes without executing a swap. Combine `--info` with `--buyAmount` or `--sellAmount` to get a quote without swapping.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--buyAmount` | - | One of buy/sell required (unless `--info`) | - | Amount of quote tokens to spend (e.g. lamports for SOL) |
| `--sellAmount` | - | One of buy/sell required (unless `--info`) | - | Amount of base tokens to sell |
| `--slippage` | - | No | `200` (2%) | Slippage tolerance in basis points |
| `--bucketIndex` | `-b` | No | `0` | Index of the bonding curve bucket |
| `--info` | - | No | `false` | Display curve status and price quotes without executing a swap |

**Examples:**
```bash
# View curve info (price, reserves, fill %, swappable)
mplx genesis swap <GENESIS> --info

# Get a buy quote (no swap executed)
mplx genesis swap <GENESIS> --info --buyAmount 100000000

# Get a sell quote (no swap executed)
mplx genesis swap <GENESIS> --info --sellAmount 1000000000

# Buy tokens (0.05 SOL, auto-wraps SOL to WSOL)
mplx genesis swap <GENESIS> --buyAmount 50000000

# Buy with 1% slippage
mplx genesis swap <GENESIS> --buyAmount 50000000 --slippage 100

# Sell tokens
mplx genesis swap <GENESIS> --sellAmount 500000000000
```

**Output (swap)**: Genesis account, bucket, direction, amount in, expected out, min out (with slippage), fee, creator fee, transaction signature.

**Output (info)**: Tokens per quote unit, quote per token, reserves, fill %, first buy pending, swappable, sold out. When combined with `--buyAmount` or `--sellAmount`, also shows the quote details (amount out, fees, min out).

### `mplx genesis bucket fetch <GENESIS>`

Auto-detects the bucket type by trying all known types at the given index. Use `--type` to specify explicitly.

| Flag | Short | Required | Default | Description |
|------|-------|----------|---------|-------------|
| `--bucketIndex` | `-b` | No | `0` | Bucket index |
| `--type` | `-t` | No | auto-detect | `launch-pool`, `presale`, `unlocked`, or `bonding-curve` |

### Other Commands

All take `<GENESIS>` as positional argument:

| Command | Key Flags | Description |
|---------|-----------|-------------|
| `swap` | `--buyAmount` or `--sellAmount`, `--slippage`, `--info` | Buy/sell on bonding curve, or view curve info/quotes |
| `deposit` | `--amount` (required), `--bucketIndex` | Deposit into launch pool |
| `withdraw` | `--amount` (required), `--bucketIndex` | Withdraw from launch pool |
| `transition` | `--bucketIndex` (required) | Execute end behaviors after deposit period |
| `claim` | `--bucketIndex`, `--recipient` | Claim from launch pool |
| `claim-unlocked` | `--bucketIndex`, `--recipient` | Claim from unlocked bucket |
| `presale deposit` | `--amount` (required), `--bucketIndex` | Deposit into presale |
| `presale claim` | `--bucketIndex`, `--recipient` | Claim from presale |
| `revoke` | `--revokeMint`, `--revokeFreeze` | Revoke authorities (at least one required) |

---

## Workflows

### Launch via API (Recommended)

```bash
# Bonding curve launch — instant trading, no deposit window
mplx genesis launch create --launchType bonding-curve \
  --name "My Token" \
  --symbol "MTK" \
  --image "https://gateway.irys.xyz/abc123"

# Bonding curve with creator fee wallet and first buy
mplx genesis launch create --launchType bonding-curve \
  --name "My Token" \
  --symbol "MTK" \
  --image "https://gateway.irys.xyz/abc123" \
  --creatorFeeWallet <FEE_WALLET> \
  --firstBuyAmount 0.1

# Launchpool — configurable allocations, 48-hour deposit window
mplx genesis launch create \
  --name "My Token" \
  --symbol "MTK" \
  --image "https://gateway.irys.xyz/abc123" \
  --tokenAllocation 500000000 \
  --depositStartTime "<FUTURE_ISO_DATE>" \
  --raiseGoal 200 \
  --raydiumLiquidityBps 5000 \
  --fundsRecipient <WALLET_ADDRESS>

# Launchpool with optional metadata
mplx genesis launch create \
  --name "My Token" \
  --symbol "MTK" \
  --image "https://gateway.irys.xyz/abc123" \
  --tokenAllocation 500000000 \
  --depositStartTime "<FUTURE_ISO_DATE>" \
  --raiseGoal 200 \
  --raydiumLiquidityBps 5000 \
  --fundsRecipient <WALLET_ADDRESS> \
  --description "A revolutionary token" \
  --website "https://mytoken.com" \
  --twitter "https://twitter.com/mytoken" \
  --telegram "https://t.me/mytoken"

# Launchpool with team vesting (locked allocations)
mplx genesis launch create \
  --name "My Token" \
  --symbol "MTK" \
  --image "https://gateway.irys.xyz/abc123" \
  --tokenAllocation 500000000 \
  --depositStartTime "<FUTURE_ISO_DATE>" \
  --raiseGoal 200 \
  --raydiumLiquidityBps 5000 \
  --fundsRecipient <WALLET_ADDRESS> \
  --lockedAllocations allocations.json

# Register an existing genesis account
mplx genesis launch register <GENESIS_ACCOUNT> --launchConfig launch.json
```

### Bonding Curve Swap

After a bonding curve launch is live, use `genesis swap` to trade or inspect the curve.

```bash
# Check curve status before trading
mplx genesis swap <GENESIS> --info

# Get a buy quote for 0.1 SOL without swapping
mplx genesis swap <GENESIS> --info --buyAmount 100000000

# Get a sell quote for 1000 tokens (9 decimals) without swapping
mplx genesis swap <GENESIS> --info --sellAmount 1000000000000

# Buy tokens with 0.05 SOL (auto-wraps SOL to WSOL)
mplx genesis swap <GENESIS> --buyAmount 50000000

# Buy with tighter slippage (1%)
mplx genesis swap <GENESIS> --buyAmount 50000000 --slippage 100

# Sell tokens back for SOL
mplx genesis swap <GENESIS> --sellAmount 500000000000
```

> **`--info` alone** shows price, reserves, fill %, and whether the curve is swappable.
> **`--info` + `--buyAmount`** adds a buy quote: tokens out, fees, min out at current slippage.
> **`--info` + `--sellAmount`** adds a sell quote: SOL out, fees, min out at current slippage.
> Without `--info`, `--buyAmount` or `--sellAmount` executes the swap on-chain.
> Amounts are in **base units**: 1 SOL = 1000000000 lamports, token amounts depend on decimals (default 9).

### Launch Pool (Fair Launch — Low-Level)

```bash
# 1. Create Genesis account
mplx genesis create --name "My Token" --symbol "MTK" --totalSupply 1000000000000000

# 2. Add unlocked bucket as end-behavior destination (allocation for remaining supply)
mplx genesis bucket add-unlocked <GENESIS> \
  --recipient <TEAM_WALLET> --claimStart <CLAIM_START_TS> --allocation 200000000000000

# 3. Add launch pool bucket with endBehavior (required for finalize)
#    Note: DEPOSIT_END_TS < CLAIM_START_TS < CLAIM_END_TS (strict ordering required)
mplx genesis bucket add-launch-pool <GENESIS> \
  --allocation 800000000000000 --bucketIndex 1 \
  --depositStart <DEPOSIT_START_TS> --depositEnd <DEPOSIT_END_TS> \
  --claimStart <CLAIM_START_TS> --claimEnd <CLAIM_END_TS> \
  --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000"

#    Or, instead of step 3's command, with a minimum raise of 200 SOL (200000000000 lamports).
#    If deposits stay below it, depositors get refunds and the tokens go to the unlocked bucket.
mplx genesis bucket add-launch-pool <GENESIS> \
  --allocation 800000000000000 --bucketIndex 1 \
  --depositStart <DEPOSIT_START_TS> --depositEnd <DEPOSIT_END_TS> \
  --claimStart <CLAIM_START_TS> --claimEnd <CLAIM_END_TS> \
  --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000" \
  --minimumQuoteTokenThreshold 200000000000 \
  --failureReallocation "<UNLOCKED_BUCKET_ADDR>:10000"

# 4. Finalize (irreversible — requires 100% supply allocated)
mplx genesis finalize <GENESIS>

# 5. Users deposit
mplx genesis deposit <GENESIS> --amount 10000000000 --bucketIndex 1  # 10 SOL

# 6. Users claim tokens (after claim period starts)
mplx genesis claim <GENESIS> --bucketIndex 1

# 7. (Optional) Revoke authorities
mplx genesis revoke <GENESIS> --revokeMint --revokeFreeze
```

### Presale

```bash
mplx genesis create --name "My Token" --symbol "MTK" --totalSupply 1000000000000000

# Unlocked bucket: remaining supply (finalize requires 100%) and presale proceeds destination
mplx genesis bucket add-unlocked <GENESIS> \
  --recipient <TEAM_WALLET> --allocation 600000000000000 --claimStart <TS> --bucketIndex 1

# Presale bucket (partial supply) with endBehavior routing 100% of proceeds (required)
mplx genesis bucket add-presale <GENESIS> \
  --allocation 400000000000000 --quoteCap 1000000000000 \
  --depositStart <TS> --depositEnd <TS> --claimStart <TS> --bucketIndex 0 \
  --endBehavior "<UNLOCKED_BUCKET_ADDR>:10000"

mplx genesis finalize <GENESIS>
mplx genesis presale deposit <GENESIS> --amount 5000000000
mplx genesis presale claim <GENESIS>
```

### Treasury Only

```bash
mplx genesis create --name "My Token" --symbol "MTK" --totalSupply 1000000000000000
mplx genesis bucket add-unlocked <GENESIS> \
  --recipient <WALLET> --allocation 1000000000000000 --claimStart <TS>
mplx genesis finalize <GENESIS>
mplx genesis claim-unlocked <GENESIS>
```

---

## Important Notes

- Default protocol fees are **per bucket type**, not a single rate. From the `@metaplex-foundation/genesis` defaults:

  | Bucket | Deposit | Withdraw | Claim |
  |---|---|---|---|
  | LaunchPool | 0 | 0 | 0 |
  | BondingCurve | 200 bps | 200 bps | — |
  | Presale | 200 bps | 200 bps | 0 |
  | Vault | 200 bps | 200 bps | — |
  | Unlocked | — | — | 500 bps |

  Note that **launchpool — the default launch type — has no deposit or withdraw fee**.
  For current live rates, see: https://metaplex.com/docs/protocol-fees
- Launch API `--raiseGoal` is in **whole units** (e.g., `200` = 200 SOL), NOT base units.
- Low-level commands use **base units** (1 SOL = 1000000000) and **Unix seconds** (not milliseconds).
- Cannot add buckets after `finalize`. `finalize` and `revoke` are **irreversible**.
- **`finalize` requires 100% supply allocation** — add unlocked buckets for any remainder.
- **`claimStart` must be strictly after `depositEnd`** — setting them equal causes an error.
- **`--endBehavior` is required on both `add-launch-pool` and `add-presale`**, and its percentages must total exactly 10000. The CLI rejects the command before sending a transaction otherwise. `finalize` refuses a launch pool or presale whose quote routing doesn't total 10000 (`IncompleteQuoteRouting`, 277).
- **`--minimumQuoteTokenThreshold` requires `--failureReallocation <bucketAddress>:<bps>`** totalling exactly 10000 (base tokens of a failed raise go there). Without it `finalize` fails with `MissingFailureReallocationBehavior` (278) or `IncompleteFailureReallocation` (280).
- **Behavior destinations must be buckets of the same Genesis account**: an unlocked (or Raydium) bucket for `--endBehavior`, an unlocked bucket for `--failureReallocation`. The CLI checks this before sending a transaction. A destination that doesn't exist yet only gives a warning, but it must exist before `finalize`. Add the unlocked bucket first and use the `Bucket Address` it prints.
- **Fixing behaviors**: `finalize` prints a readable hint for errors 269 (`InvalidBehaviorDestination`) and 277–280, and the Genesis account stays unfinalized. A bucket with no behaviors at all fails with `LaunchPoolMissingGraduationBehavior` (182) or `PresaleMissingGraduationBehavior` (246) instead, without a hint. Fix the bucket with `genesis bucket set-behaviors`, then finalize again. The exception is 279 (`MissingCancelReallocationBehavior`, claim schedule buckets), which needs the SDK's `setClaimScheduleBucketV2Behaviors`.
- **Bucket created, but a later step failed**: don't add the bucket again. If setting behaviors failed, run the `set-behaviors` command the CLI prints. If a launch pool's optional settings failed (threshold, deposit limit and so on), the CLI can't add them to an existing bucket, and finalizing locks the launch without them.
- **Printed retry commands** repeat the `--config`, `--keypair`, `--payer` and `--rpc` flags you passed. An RPC URL that may hold an API key is printed as `<YOUR_RPC_URL>`. Replace that, and any other `<...>` placeholder, with the real value before running the command.
- `mplx genesis create --wizard` is interactive. When not registering on the platform it adds buckets, then a **Route Sale Proceeds** step sends 100% of each sale bucket's proceeds (and, with a threshold, its failed-raise base tokens) to an unlocked bucket you pick. It refuses "Done" while there is a launch pool or presale but no unlocked bucket. If routing a bucket fails, it prints a `set-behaviors` command and skips finalize. The `bucket` commands have no `--wizard` mode — all flags must be provided explicitly.
- **Bonding curve** launches have no deposit window — trading starts immediately after creation. Graduation to Raydium CPMM fires automatically when all tokens are sold.
- **Agent-token launches are retired** — don't pass `--agentAsset` or `--agentSetToken`. metaplex.com no longer offers them, and the Genesis API now refuses `agent` on launch create with a `400`. Existing agent tokens keep working.
- **`--firstBuyAmount`** is fee-free (no protocol or creator fee) and is executed as part of the launch transaction. Only applies to bonding curve launches.

## For more info

Consult these Metaplex docs when you need deeper detail than this reference provides:

- Genesis overview: https://metaplex.com/docs/smart-contracts/genesis
- Getting started: https://metaplex.com/docs/smart-contracts/genesis/getting-started
- Launch pool: https://metaplex.com/docs/smart-contracts/genesis/launch-pool
- Bonding curve: https://metaplex.com/docs/smart-contracts/genesis/bonding-curve
- Bonding curve launch: https://metaplex.com/docs/smart-contracts/genesis/bonding-curve-launch
- Bonding curve swaps: https://metaplex.com/docs/smart-contracts/genesis/bonding-curve-swaps
- Presale: https://metaplex.com/docs/smart-contracts/genesis/presale
- Creator fees: https://metaplex.com/docs/smart-contracts/genesis/creator-fees
- CLI Genesis: https://metaplex.com/docs/dev-tools/cli/genesis
- CLI launch: https://metaplex.com/docs/dev-tools/cli/genesis/launch
- CLI bonding curve: https://metaplex.com/docs/dev-tools/cli/genesis/bonding-curve
- CLI launch pool: https://metaplex.com/docs/dev-tools/cli/genesis/launch-pool
- Protocol fees: https://metaplex.com/docs/protocol-fees
