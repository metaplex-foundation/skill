# Agent Registry CLI Reference

Commands for registering agent identities and delegating execution via the `mplx` CLI.

> **Prerequisites**: CLI must be configured (RPC, keypair, funded wallet). If not yet verified this session, see `./cli-initial-setup.md`.

---

## Commands

### Register Agent Identity

Creates a Core asset and registers an on-chain agent identity. By default uses the Metaplex Agent API (single transaction, no Irys upload needed). Use `--use-ix` to send the `registerIdentityV1` instruction directly instead.

```bash
# API (default) — creates asset + registers identity in one transaction
mplx agents register --name "My Agent" --description "An autonomous agent" \
  --image "./avatar.png"

# API with services and trust models
mplx agents register --name "My Agent" --description "An autonomous agent" \
  --image "./avatar.png" \
  --services '[{"name":"MCP","endpoint":"https://example.com/mcp"}]' \
  --supported-trust '["reputation","crypto-economic"]'

# Direct IX — existing asset with local registration document
mplx agents register <ASSET> --use-ix --from-file "./agent-doc.json"

# Direct IX — existing asset with inline flags
mplx agents register <ASSET> --use-ix --name "My Agent" \
  --description "An autonomous agent" --image "./avatar.png"

# Direct IX — new asset with inline flags
mplx agents register --new --use-ix --name "My Agent" \
  --description "An autonomous agent" --image "./avatar.png"

# Direct IX — interactive wizard
mplx agents register --new --wizard
```

| Flag | Description |
|------|-------------|
| `--use-ix` | Send the `registerIdentityV1` instruction directly instead of using the API |
| `--new` | Create a new Core asset (only needed with `--use-ix`) |
| `--owner` | Owner public key for the new asset (defaults to signer, only with `--new`) |
| `--collection` | Collection address the asset belongs to |
| `--wizard` | Interactive wizard to build the registration document (implies `--use-ix`) |
| `--from-file <path>` | Path to a local agent registration JSON file to upload (implies `--use-ix`) |
| `--name` | Agent name |
| `--description` | Agent description |
| `--image` | Agent image file path (uploaded) or existing URI |
| `--active` | Set agent as active (default: true) |
| `--services` | Service endpoints as JSON array (e.g. `'[{"name":"MCP","endpoint":"https://..."}]'`) |
| `--supported-trust` | Trust models as JSON array (e.g. `'["reputation","tee-attestation"]'`) |
| `--save-document` | Save the generated document JSON to a local file |

> `--wizard`, `--from-file`, and `--name` are mutually exclusive — use one approach to provide the registration document.
> Passing an asset address or `--from-file`/`--wizard` automatically implies `--use-ix`.
> The API path detects the network from your configured RPC endpoint.

### Fetch Agent Identity

Reads the on-chain agent identity PDA and displays registration info, lifecycle hooks, and the agent's wallet.

```bash
mplx agents fetch <ASSET>
```

Returns: `registered`, `asset`, `owner`, `identityPda`, `wallet` (Asset Signer PDA), `registrationUri`, `lifecycleChecks`.

### Register Executive Profile

Creates a one-time on-chain executive profile for the current wallet. Required before any delegation.

```bash
mplx agents executive register
```

> Each wallet can only have one executive profile. Calling this again will fail.

### Delegate Execution

Links a registered agent to an executive profile, allowing the executive to sign transactions on behalf of the agent.

```bash
mplx agents executive delegate <ASSET> --executive <EXECUTIVE_WALLET>
```

| Flag | Description |
|------|-------------|
| `--executive` | The executive's wallet address (profile PDA derived automatically) |

> Only the asset owner can delegate. The agent must be registered and the executive must have a profile.

### Revoke Execution

Removes an existing execution delegation. Either the asset owner or the executive can revoke. Rent from the closed delegation record is refunded.

```bash
# Executive revoking their own delegation (--executive defaults to signer)
mplx agents executive revoke <ASSET>

# Asset owner revoking a specific executive's delegation
mplx agents executive revoke <ASSET> --executive <EXECUTIVE_WALLET>
```

| Flag | Description |
|------|-------------|
| `--executive` | The executive's wallet address (defaults to the current signer) |
| `--destination` | Wallet to receive refunded rent (defaults to the current signer) |

### Agent Tokens (Retired)

**Agent tokens are retired.** metaplex.com no longer creates them, and the Genesis API now refuses `agent` on launch create with a `400`. Do not launch a new agent token, and don't pass `--agentAsset`/`--agentSetToken` to `mplx genesis launch create`. `mplx agents set-agent-token <ASSET> <GENESIS_ACCOUNT>` still links a token to an agent on chain, with an asset-signer wallet active (see `./cli-config.md`). The link is permanent and one per agent, so don't suggest it and run it only when the user asks. An agent that already has a token keeps it, and `mplx agents fetch <ASSET>` still shows it.

---

## Typical Workflows

### Register a New Agent (Quick)

```bash
# One command via the API — creates asset + registers identity
mplx agents register --name "My Agent" \
  --description "An autonomous trading agent on Solana" \
  --image "./avatar.png"
```

### Register + Delegate Execution

```bash
# 1. Register agent
mplx agents register --name "My Agent" \
  --description "An autonomous agent" --image "./avatar.png"
# Note the asset address from output

# 2. Register executive profile (one-time, on the executive's machine)
mplx agents executive register

# 3. Delegate execution (on the owner's machine)
mplx agents executive delegate <ASSET> --executive <EXECUTIVE_WALLET>
```

### Verify an Agent

```bash
mplx agents fetch <ASSET>
```

---

## Agent Registration Document

When using `--use-ix`, the `--name`/`--from-file`/`--wizard` flags produce an [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) JSON document uploaded to Arweave. The API path handles metadata storage on metaplex.com automatically. See `./sdk-agent.md` for the full field reference.

Service types: `web`, `A2A`, `MCP`, `OASF`, `DID`, `email`, or custom.
Trust models: `reputation`, `crypto-economic`, `tee-attestation`.

## For more info

Consult these Metaplex docs when you need deeper detail than this reference provides:

- Agents overview: https://metaplex.com/docs/agents
- What is an agent: https://metaplex.com/docs/agents/what-is-an-agent
- Register an agent: https://metaplex.com/docs/agents/register-agent
- Mint agent: https://metaplex.com/docs/agents/mint-agent
- Read agent data: https://metaplex.com/docs/agents/read-agent-data
- Run an agent: https://metaplex.com/docs/agents/run-an-agent
- CLI agents: https://metaplex.com/docs/dev-tools/cli/agents
- CLI register: https://metaplex.com/docs/dev-tools/cli/agents/register
- CLI executive (delegate/revoke): https://metaplex.com/docs/dev-tools/cli/agents/executive
- Execute / asset signing: https://metaplex.com/docs/smart-contracts/core/execute-asset-signing
