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

### Agent Tokens (Creation Retired)

**Agent token creation is retired.** metaplex.com no longer creates agent tokens, and the Genesis API now refuses `agent` on launch create with a `400`. Do not launch a new agent token. Don't pass `--agentAsset`/`--agentSetToken` to `mplx genesis launch create`. An agent that already has a token keeps it, and `mplx agents fetch <ASSET>` still shows it as `agentToken`.

#### Set Agent Token (Link Only)

Links an existing Genesis token to a registered agent on chain. Run it only when the user asks to link a token to an agent. Never suggest it. The link is permanent. Each agent has one token, and nothing clears or changes it.

Requires CLI v0.5.3 or later (check `mplx --version`). Older versions cannot set the token. With an asset-signer wallet active, they fail with `Transaction did not pass signature verification`.

Before step 1, confirm `<ASSET>` and `<GENESIS_ACCOUNT>` with the user, because the link cannot be undone. If the user does not confirm, stop and run none of the steps. Also note which wallet is active now, so step 3 can switch back to it. `mplx config wallets list` marks the active wallet.

1. Make the agent's asset-signer wallet active. The asset owner's keypair must already be a saved wallet. `<AGENT_WALLET>` is a wallet name that belongs to this agent only. If that wallet already exists, skip `add` and run only `set`.

   ```bash
   mplx config wallets add <AGENT_WALLET> --asset <ASSET>
   mplx config wallets set <AGENT_WALLET>
   ```

2. Link the token. `<GENESIS_ACCOUNT>` must be a `GenesisAccountV2` in `Mint` funding mode.

   ```bash
   mplx agents set-agent-token <ASSET> <GENESIS_ACCOUNT>
   ```

3. Switch back to the wallet that was active before step 1, which is normally the owner's. Once step 1 has run, always run step 3, even if step 2 failed or did not run. Run it as its own command. Do not chain it after step 2 with `&&`, because a failed link skips the rest of the chain. While the asset-signer wallet is active, every command acts as the agent's PDA.

   ```bash
   mplx config wallets set <PREVIOUS_WALLET>
   ```

4. Verify the link. `agentToken` must equal the token's mint. If it is `null`, the link did not land, even if step 2 printed success. Tell the user.

   ```bash
   mplx agents fetch <ASSET> --json
   ```

If the command fails with `Error deserializing account` and the logs mention `insufficient lamports`, or the logs mention `Failed to reallocate account data`, the agent has an older V1 identity. Switch back first (step 3), then stop. Do not retry, and do not fund the agent wallet. Tell the user that this agent cannot be linked until the program is fixed.

With an asset-signer wallet active, errors print under the MPL Core error with the same code, such as `Incorrect asset hash` or `Incorrect account`, so read the `Program log:` lines in the error output for the real message.

| Error | Cause | Action |
|-------|-------|--------|
| `Only the Asset Signer can set the agent token` | A normal wallet is active | Do step 1, then retry |
| `Incorrect asset hash` | The agent already has a token. CLI v0.5.x prints the on-chain `AgentTokenAlreadySet` this way | Switch back first (step 3), then stop. The link cannot change |
| `Transaction did not pass signature verification` | The CLI is older than v0.5.3 | Update the CLI |
| `Error deserializing account` with `insufficient lamports` in the logs, or `Failed to reallocate account data` in the logs | The agent has an older V1 identity (40 bytes), which the program cannot upgrade today | Switch back first (step 3), then stop. Do not retry or fund the agent wallet. Tell the user this agent cannot be linked until the program is fixed |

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
- CLI set agent token: https://metaplex.com/docs/dev-tools/cli/agents/set-agent-token
- Execute / asset signing: https://metaplex.com/docs/smart-contracts/core/execute-asset-signing
